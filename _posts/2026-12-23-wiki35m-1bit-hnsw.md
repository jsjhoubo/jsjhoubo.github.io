---
layout: post
title: "Making 1-bit HNSW Fast, Then Making It Accurate"
permalink: /wiki35m-1bit-hnsw/
---

[Download the English PDF](/technotesPdf/wiki35m-1bit-hnsw-en.pdf)

*An engineering retrospective on indexing 35 million Wiki35M embeddings.*

The first successful end-to-end request took about **30 seconds**. After fixing vector residency, reducing graph fan-out, and changing how HNSW tracks visited nodes, the raw 1-bit service reached **2,501.72 QPS at 4.16 ms P95** on one CPU Pod. But it still missed nearly a third of the true top ten in the full-corpus benchmark.

The first learned encoder looked excellent in offline evaluation and then failed on the official queries. It took several rounds of checking the evaluation, expanding the teacher set, and comparing architectures before an **input RMSNorm → plain MLP → sign** encoder brought full-corpus, reranked **Recall@10 from 69.69% to 90.69%** on all 5,000 official queries.

| Result | What was actually measured |
|---|---|
| **2,501.72 QPS · 4.16 ms P95** | Raw 1-bit, one CPU Pod, 17.5M documents, local HTTP, eight concurrent requests, four search workers |
| **69.69% → 90.69% Recall@10** | Raw vs. learned 1-bit, two CPU Pods, all 35M documents, 5,000 official queries, the same candidate budget and FP32 rerank |

These are **two different measurements**. We did not benchmark the learned encoder end to end at 2,501.72 QPS.

## 1. What we were building

The working dataset was **35,000,000 vectors at 768 dimensions**, split across two nodes for the final test. Each request used two stages:

1. Encode the query into 768 bits. Search a Faiss Binary HNSW graph on each node using Hamming distance, then merge their candidates.
2. Fetch the original FP32 vectors for those candidates and rerank them by **inner product with the original query**.

Raw 1-bit encoding is just the sign of each component, packed into 96 bytes. A 768-dimensional FP32 vector is 3,072 bytes. That is a **32× reduction in vector payload**, not in total service RAM. One half of the original corpus still occupies **50.07 GiB**, and each large binary graph file is roughly **6 GiB**, including its graph structure and binary payload. On a Pod capped at 64 decimal GB (about 59.6 GiB), this leaves little headroom for the process and temporary buffers.

Three knobs matter, and they do different things:

| Knob | What it controls |
|---|---|
| `M` | Graph connectivity at build time |
| `efConstruction` | Search breadth when inserting nodes during construction |
| `efSearch` | Search breadth at query time; changing it does not shrink an existing index |
| Return count | How many results each graph hands to the merger; final runs used 160 per graph and retained 300 globally |

That split between approximate candidate generation and exact reranking was important. Speed problems could be in either stage. Quality problems could persist even with perfect reranking if a true neighbor never made it into the candidate set.

## 2. A ready index can still produce a 30-second query

The first deployment served 32 smaller graphs, 16 on each Pod. Both health checks said ready. The actual benchmark timed out during warmup.

To separate a broken endpoint from a slow search, we sent the same real query to each machine and waited for the full body. Both returned HTTP 200, but took **31.04 s** and **32.23 s**. The original vectors were memory-mapped from shared storage. That was the mistake: **memory-mapped is not the same as resident in RAM**. The index could be ready while reranking still triggered random remote reads for cold FP32 pages.

We moved those reads out of the request path. Each CPU Pod loaded its 17.5M original vectors at startup and reported `raw=ram` and `raw_bytes=53760000000` before serving. The trade-off was a slower startup and a tighter memory budget. We also tried a hybrid RAM/shared-storage arrangement for a larger 4-bit index. It brought back multi-second tail latency, and we stopped the full run rather than drawing a quality conclusion from an incomplete test.

With RAM-resident reranking, the 32-graph baseline finished all 5,000 official queries: **65.72 QPS, 355.28 ms P95, and 63.86% reranked Recall@10**. That measurement included the remote client and both shards. It was a usable baseline, not yet a good service.

## 3. Why fanning out across 16 cores did not fix throughput

Testing on CPU loopback stripped out the remote network. The original local service did **101.42 QPS, 200.95 ms P95** at concurrency 16. It still had to search 16 small graphs for each query.

Dividing those graphs into four groups and scheduling them on 16 shared workers raised throughput to **112.12 QPS** and lowered P95 to **175.01 ms**. But the profiles showed that a request's slowest group could spend about **31–59 ms waiting**. More groups per request meant more tasks competing in the same queue. The work did not disappear; it was merely redistributed.

Another issue appeared in a strictly serial test. The old HTTP path managed roughly **16.5 QPS**. With `TCP_NODELAY`, early checkpoints were around **64–66 QPS**, with some slowdown later in the run. In an isolated keep-alive test with no index search, splitting tiny headers and bodies across writes yielded roughly **44.0 ms P50**; enabling `TCP_NODELAY` brought that down to about **0.18 ms**. That isolated reproduction explained why the serial test could improve so much without any change to HNSW. At concurrency 16, the service still measured **107.75 QPS and 177.30 ms P95**. The transport fix helped one operating point, not every bottleneck.

We then measured one 1.09M-vector shard directly. With one thread, one query at a time, and ten results returned, average CPU time was **1.358 ms at efSearch=200** versus **3.328 ms at efSearch=500**. Yet the old Python-led service at ef=200 still reached only **123.29 QPS, 161.65 ms P95**. Improving the search inside each graph did not remove repeated graph traversals, task queueing, or response overhead.

## 4. One large graph per machine, then a better visited table

A pure C++ in-process 16-graph benchmark reached **261.40 QPS** at ef=200. That was evidence that the request path mattered, but not a clean Python-versus-C++ comparison: in-process and HTTP tests do not time the same work.

The bigger structural change was to **build one 17.5M-node graph per machine** instead of searching 16 independent graphs on that machine. This replaced 16 graph walks with one and let the graph connect neighbors across the old shard boundaries. It changed the candidate set as well as serving cost, so it needed a new recall test.

| Single large graph, local HTTP | Concurrency | QPS | P95 |
|---|---:|---:|---:|
| Earlier service, ef=500 | 1 | 100.14 | 14.12 ms |
| Earlier service, ef=500 | 16 | 421.36 | 55.46 ms |
| Earlier service, ef=500 | 64 | 466.69 | 213.56 ms |
| C++ service, ef=200 | 1 | 375.64 | 3.02 ms |
| C++ service, ef=200 | 16 | 1,615.19 | 16.55 ms |
| C++ service, ef=200 | 96 | 1,686.40 | 105.64 ms |

These are successive experiments, not a one-variable ablation. They do show a clear trade-off: pushing concurrency far beyond the throughput knee can do little for QPS and a lot of damage to P95.

### A data structure change that actually mattered

HNSW uses a visited table so the same graph node is not considered repeatedly when reached through different edges. In this graph the node IDs are dense integers. Instead of maintaining a per-query hash set, each worker can index a byte array directly by node ID:

```text
begin_query:
    advance worker_epoch; clear marks if the epoch wraps

first_visit(id):
    if marks[id] == worker_epoch: return false
    marks[id] = worker_epoch
    return true
```

Four workers use four permanent arrays, about **70 MB / 66.76 MiB** in total. They are private working buffers, not stack allocations, and need no visited-table lock. Reusing hash buckets, by contrast, keeps the bucket array but does not eliminate allocation and release of the per-entry nodes. The cost of occasional epoch wraparound was included in timing.

| HNSW-only tested mode, four workers | Pass 1 QPS / P95 | Pass 2 QPS / P95 |
|---|---:|---:|
| Fresh hash set per query | 1,599.15 / 2.97 ms | 1,222.77 / 3.90 ms |
| Reused hash buckets | 1,628.31 / 3.01 ms | 1,546.39 / 3.03 ms |
| Dense per-worker epoch array | **2,200.20 / 2.06 ms** | **2,296.98 / 2.22 ms** |

The second pass reversed mode order. All 5,000 queries matched the stock reference in these tests. A separate HNSW-only thread sweep also found that four threads delivered **1,581.59 QPS, 3.21 ms P95**, while 16 threads delivered **1,594.14 QPS, 16.05 ms P95**. It pointed away from “just add threads,” though it did not isolate cache, memory bandwidth, and scheduling effects.

In the actual C++ HTTP service, with in-RAM FP32 reranking, the dense visited table reached the best local results:

| Raw 1-bit C++ service, four workers | Concurrency | QPS | P95 |
|---|---:|---:|---:|
| Half 1 | 8 | **2,501.72** | **4.16 ms** |
| Half 1 | 16 | 2,386.68 | 9.45 ms |
| Half 0 | 8 | 2,049.40 | 4.86 ms |
| Half 0 | 16 | 2,226.14 | 11.44 ms |

Those numbers describe short loopback tests, not a sustained production SLA. The differences between the two Pods are one reason not to generalize a peak measurement.

## 5. The tunnel test and the raw recall baseline

The remote full-corpus benchmark only returned about **180 QPS** through the two SSH tunnels, even though each CPU could serve thousands of half-corpus requests per second locally. We suspected the aggregator, then tried a C++ client that did not decode JSON or merge results. At concurrency 16, a pair of empty `/health` requests still showed **70.05 ms P50**. A pair of actual `/search` requests showed **75.10 ms P50**. The tests ran at different times; subtracting the two medians would not be valid profiling. But the empty request alone was enough to show that remote response time could not be explained by the aggregator's compute.

Direct access across the two Pod private addresses did not connect in our setup. We used the tunnels for **recall validation**, without treating their performance as representative of a production network. Also, two shards are not two replicas: every global query needs both halves, so the two loopback QPS figures cannot be added.

| Raw index and official 5K set | Candidate rule | Reranked Recall@10 |
|---|---|---:|
| 32 small graphs, ef=500 | 32 × 10, then keep 300 | 63.86% |
| Two half-corpus graphs, ef=200 | **2 × 160, then keep 300** | **69.694%** |
| Two half-corpus graphs, ef=200 | 2 × 200, keep 400 | 71.73% |

The **69.694%** row is the baseline for the final comparison. The 71.73% row is useful for understanding budget sensitivity, but not a like-for-like baseline for a 300-candidate learned run.

## 6. A bad solution revealed the right scale problem

Before training a neural encoder, we tried 1-bit codes with per-dimension fitted thresholds. On several tests the DP1 variant had **zero top-10 coverage among its first 300 results** for unscaled queries. Multiplying the same queries by 17 raised coverage to **75.67%** on a 30-query diagnostic sample; the scaled variant was roughly **75.50%** on the 5K run. The number 17 came from a known neighbor's norm (14.06) divided by a query's norm (0.806). That made the test informative, **not deployable**. The neighbor is the answer we are trying to find.

Why could this happen? For any positive scalar, scaling a query multiplies every FP32 inner product by the same amount and preserves ordering in exact arithmetic. But a threshold bit such as `1[x_j >= t_j]` behaves differently when `t_j != 0`. A query value of 0.3 and a relevant document value of 5 are both positive; a threshold at 2 places them on opposite sides. Scaling the query can flip that bit without changing the FP32 ranking. Zero-threshold raw sign does not have that particular issue.

### The indexes we built but did not take forward

This was not a failed build. The early experiments used **32 physical shards of 1,093,750 vectors each**. We built raw B1, DP1, uniform U2/U4, and nonuniform DP4. A later set of indices, NB1/NU2/NU4, added per-vector max-absolute normalization. That is positive rescaling, not an orthogonal rotation; for nonzero inputs it does not change zero-threshold sign bits.

| Build variant | Encoding and search distance | What actually failed or remained untested |
|---|---|---|
| DP1, 1-bit | Fit a minimum-squared-error split per dimension; Faiss Hamming over packed bits | Unscaled queries produced zero candidate coverage in the observed run. The multiplier diagnosed a scale mismatch; it was not a deployable fix. |
| U2 / NU2, 2-bit | Four uniform buckets per dimension; packed bucket-ID L1. NU2 adds max-abs normalization. | NU2 reranked Recall@10 was **63.73%**, vs. **63.90%** for NB1 and **63.86%** for raw B1 under the 32-graph setup. There was no measured gain here. This was not DP2. |
| U4 / NU4, 4-bit | Sixteen uniform buckets per dimension; NU4 adds max-abs normalization. | NU4 was stopped before the official full run completed. Hybrid FP32 retrieval showed roughly **4-second** warm/steady request latencies and around **1 QPS** in the later intervals. No final recall is reported. |
| DP4, 4-bit | Fit up to 16 nonuniform buckets per dimension with dynamic programming; use packed bucket-ID L1. | Index artifacts were built and checked. We do not have a comparable official full-run recall result, so there is no supported claim that DP4 lost on quality. |

**What the DP4 build proved:** the sampled per-shard fitting, batched packing, and AVX2 graph builder worked end to end. One shard's two-thread graph-construction log reported **322.99 seconds, 3,386 rows/s, and 16/16 self-hits**. A different shard reported around **38 seconds** for fitting and **32 seconds** for reading and packing. Do not add these into a single observed build time: they came from different shards. Self-hits confirm an index can find the sampled indexed vectors themselves; they do not establish retrieval quality against FP32 neighbors.

**What it did not prove:** minimum reconstruction error does not imply the best inner-product ranking. For nonuniform bins, a one-step difference in bucket IDs does not represent a fixed distance in the source space. Meanwhile, the code payload rose from **96 bytes (1-bit)** to **192 (2-bit)** and **384 (4-bit)** per vector, before graph memory. The incomplete NU4 run exposed a memory and FP32-fetch problem, not a verdict on 4-bit recall. We kept the 1-bit payload and changed the learning objective instead.

The useful takeaway was narrower than “scale the queries”: **we needed an input transform that uses only the current vector, applies consistently to both sides, and does not depend on a known answer**.

## 7. The offline run that looked like a breakthrough

The first affordable teacher data came from two independent jobs, each using **50K queries and a disjoint 2M-document sample**. For each query we saved the exact FP32 inner-product Top 300 within its assigned subcorpus. The two jobs took about 54 and 61 minutes. A fixed split used 95K queries for training and 5K for validation.

For a given query, we compared the teacher's ordering of a pair with the student's binary-score ordering. The experiments included listwise cross-entropy, hard-label pairwise loss, soft-label pairwise BCE, and a weighted winner-only objective.

| Coverage of teacher Top 10 **within saved Top 300** | Student top 5 | Top 10 | Top 20 | Top 50 |
|---|---:|---:|---:|---:|
| Raw sign | 17.35% | 25.87% | 37.19% | 56.28% |
| Listwise | 14.37% | 22.42% | 33.64% | 54.49% |
| Hard-label pairwise | 28.76% | 43.85% | 59.87% | 79.64% |
| Soft-label pairwise BCE | **30.69%** | **46.76%** | **63.57%** | **82.85%** |
| Weighted winner only | 27.46% | 41.43% | 56.86% | 77.18% |

After the first soft-label epoch, the student covered **93.29%, 97.25%, and 99.05%** of the teacher Top 10 at cutoffs 100, 150, and 200. Now the qualification: **the candidate pool already contained all the teacher top results by construction**. A model can look excellent here while assigning deceptively short Hamming distance to millions of documents outside the pool. Nor did the offline reranking simulate an HNSW traversal.

That distinction was not academic. The first learned model failed to carry its same-source gains over to the official queries.

### What the pairwise loss is actually learning

For the pair (A, B), let the teacher's preferred ordering follow the original FP32 inner-product margin. Squashing that margin into a probability lets an almost-tied pair get a target close to 0.5, while a clear winner gets a stronger target.

```text
teacher_gap   = FP32_IP(q, A) - FP32_IP(q, B)
p             = sigmoid(teacher_gap / teacher_temperature)

binary_sim    = dot(sign_code(q), sign_code(d)) / D
student_logit = (binary_sim(q, A) - binary_sim(q, B)) / student_temperature

loss = -p * log(sigmoid(student_logit))
       -(1-p) * log(1-sigmoid(student_logit))
```

The teacher target is fixed; the student's ordering changes during training. Swapping A and B complements the target and negates the logit, leaving BCE unchanged, so we did not need to store a reversed pair as a second example. A winner-only loss drops the second term. It trailed the full soft-label BCE in this experiment; that is not a general ranking of objectives.

For signed bits, the dot product is `D - 2 * HammingDistance`. That makes the student's forward ranking compatible with the deployed search metric. We use hard sign in the forward computation and a smooth surrogate gradient in backward. We train the encoder, not the HNSW traversal.

At K=2,000 there are **1,999,000 unordered pairs for one query** before ties are filtered. The later training implementation computed the loss and the gradients with respect to candidate scores in blocks rather than retaining a quadratic autograd graph. The data loader was another bottleneck: sampled logs showed roughly **83–90%** of wall time waiting for input. It mattered more to resolve vector IDs from local storage, deduplicate lookups, and prefetch than to assume low instantaneous GPU utilization meant that CUDA was disabled.

## 8. Three sets of queries, two definitions of ground truth

To remove the sampled-subcorpus question, we computed full-corpus FP32 Top 2000 with a GPU: multiply batches of queries by blocks of documents, keep the Top K from each block, then merge the block winners. A point below rank K in its own block cannot be in global Top K unless we are deciding among tied scores at the boundary. The official 5K audit ran with TF32 disabled and took **about 1,625 seconds**.

There were three distinct validation populations:

- **5,048 excluded source queries**. This was a separate diagnostic group, not the held-out split.
- **5,000 held-out queries** drawn from the approximately 480,811 surviving source queries. The source originally had about 485,859 queries. These measure within-source generalization.
- **5,000 official public queries**, used for external evaluation and the final full-corpus test.

On the public set, the exact FP32 scan's Top 10 sets matched the official Top 10 sets for every query. That ruled out a ground-truth disagreement at Top 10; it did not audit all depths of the official answer file.

| Exact FP32 Top-2000 pool; older checkpoint | Binary Recall@10 | Binary Recall@300 | Student Top 300 coverage of teacher Top 10 |
|---|---:|---:|---:|
| Held-out 5K, raw sign | 35.99% | 36.54% | 83.34% |
| Held-out 5K, older pairwise | 51.70% | 52.66% | 96.46% |
| Official 5K, raw sign | 35.56% | 36.58% | 83.16% |
| Official 5K, same older pairwise | **3.16%** | **18.86%** | **33.27%** |

Raw sign stayed fairly stable. The learned encoder did not. That was a stronger signal than any isolated validation number. We also kept **binary ranking within an oracle pool** distinct from **binary HNSW on the full corpus**. The former removes opportunities for outside-pool false positives and bypasses graph traversal altogether.

## 9. Why we changed the input normalization, not just the loss

We removed the residual connection and tested two plain three-linear-layer GELU MLPs on the same split: one with no normalization, and one with LayerNorm at both input and output. Neither solved the public-set problem.

| Official 5K, exact FP32 Top-2000 pool | Binary Recall@10 | Binary Recall@300 | Student Top 300 coverage of teacher Top 10 |
|---|---:|---:|---:|
| Raw sign | 35.56% | 36.58% | 83.16% |
| Plain MLP | 10.25% | 28.97% | 63.45% |
| LayerNorm → MLP → LayerNorm | 0.92% | 13.68% | 14.17% |

What, exactly, does LayerNorm subtract? In this setting, it subtracts **the mean across the 768 components of the individual vector**. It does not subtract the corpus mean or a per-feature estimate from other queries. For example, subtracting the mean from `[1, 3]` gives `[-1, +1]` even before scaling. Putting centering directly before sign can change what the bits mean. That was a plausible reason to avoid output centering, **not a proven explanation of the deterioration**: our LayerNorm variant changed both input and output at the same time.

The successful pipeline was:

```text
normalize(x) = x / sqrt(mean(x squared) + epsilon)
code(x)      = packbits(MLP(normalize(x)) >= 0)
```

RMS normalization divides by a positive root-mean-square scale without subtracting a mean. Ignoring the epsilon term where it is negligible, positive rescaling of the input gives the MLP essentially the same normalized vector. This matters **before** the MLP, where biases and nonlinearities make changes of magnitude matter. A positive rescaling immediately before a sign operation, after the MLP, would not in itself change the sign bits.

Both documents and queries used the **same input RMSNorm and the same trained MLP**. There was no manual query multiplier, no output LayerNorm, and no residual connection. This was a two-stage design decision: let the coarse encoder be less sensitive to magnitude, while keeping magnitude information available to the **original FP32 inner product** in reranking.

The chosen **300K-query checkpoint** gave **48.45% Recall@10**, **49.84% Recall@300**, and **95.29% Top-300 coverage of the teacher Top 10** inside the official FP32 Top-2000 pool. That was an encouraging test, not the headline result. We still had to encode 35M documents, rebuild both graphs, and make the real search find the right neighbors.

## 10. The full-corpus rerun

We rebuilt the two Faiss binary graphs with the same RMSNorm + MLP checkpoint and encoded the official queries with that checkpoint too. Each graph contained 17.5M documents, held a disjoint contiguous global ID range, and occupied approximately 6 GiB on disk. Reload checks passed 16/16 zero-distance probes per half; the serving health checks also verified shard assignment, counts, search configuration, and checkpoint identity. The self-hit probes were sanity checks, not recall evidence.

For this evaluation the CPU Pods served the binary graphs. A GPU Pod sent query batches to both through SSH tunnels, merged their candidates by Hamming distance, and performed the FP32 rerank using local vector files with a shared-storage fallback for missing IDs. We saved the coarse candidates and parallelized the fallback reads when the reranker became I/O-bound, so it could finish without repeating the graph search. This setup verified recall without requiring the same FP32 memory footprint on each CPU, but is not the setup used for the local raw QPS claims.

**Matched evaluation budget:** 5,000 official queries, 35M documents, two half-corpus graphs, `efSearch=200`, 160 candidates per half, 300 globally, original FP32 inner-product reranking.

| Full-corpus metric | Result |
|---|---:|
| Raw 1-bit, reranked Recall@10 | **69.694%** |
| Learned 1-bit, coarse Recall@10 against official Top 10 | 48.012% |
| Learned 1-bit, coarse Top-300 coverage of official Top 10 | 90.692% |
| Learned 1-bit, coarse Recall@300 against exact FP32 Top 300 | 39.357% |
| **Learned 1-bit, reranked Recall@10** | **90.692%** |
| **Absolute improvement in reranked Recall@10** | **+20.998 percentage points** |

The two Top-300 metrics are not the same. **90.69% coverage** means that the first 300 coarse candidates contain that fraction of the true Top 10. **39.36% Recall@300** measures overlap with the entire exact FP32 Top 300. Two-stage retrieval can succeed without reproducing the teacher's full Top 300.

Here the **90.69%** candidate coverage and **90.69%** reranked Recall@10 were both measured. They agreed because the reranker used the same original FP32 metric as ground truth: a true Top 10 result that survives coarse retrieval cannot be outranked by a document outside the true Top 10, barring ties or numerical differences.

## 11. What changed my mind, and what remains open

| Belief during the project | What overturned it |
|---|---|
| “The index is ready, so the request path is ready.” | Cold FP32 vector reads from shared storage took seconds. |
| “Sixteen cores means sixteen-way fan-out should be faster.” | More work queued, and four search threads nearly matched sixteen in HNSW-only throughput with much lower P95. |
| “Switching to C++ gets most of the way there.” | Larger graphs cut repeated searches, and reusing a dense visited table delivered another substantial improvement. |
| “99% in the validation pool should transfer.” | The old model's public-set coverage in a larger oracle pool fell to 33.27%. |
| “Maybe the official answers are wrong.” | Exact full-corpus FP32 Top 10 sets matched all official Top 10 sets. |
| “A query multiplier can fix it.” | Seventeen came from a known neighbor. Shared input normalization was a deployable alternative. |

The project supports two claims: the raw local service passed **2.5K QPS with P95 below 5 ms** at a measured operating point, and the final learned encoder reached **90.69% full-corpus Recall@10** after FP32 reranking. The throughput of the learned path, including live query encoding, fan-out RPC, and reranking, still needs its own measurement. And because successive encoder experiments changed more than one variable, the full improvement should not be attributed to RMSNorm alone without a stronger, multi-seed ablation. The public set was used during iterative diagnosis; the final number is not a never-seen blind-test score.

### References

1. Malkov and Yashunin, [Efficient and Robust Approximate Nearest Neighbor Search Using Hierarchical Navigable Small World Graphs](https://arxiv.org/abs/1603.09320).
2. Faiss project, [Binary Indexes](https://github.com/facebookresearch/faiss/wiki/Binary-Indexes).
3. Zhang and Sennrich, [Root Mean Square Layer Normalization](https://arxiv.org/abs/1910.07467).

*The benchmark values are from this project. The references provide algorithmic background, not external validation of the measured results.*
