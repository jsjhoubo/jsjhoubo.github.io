---
layout: page
title: "CarRacing PPO — Driving Demonstration"
permalink: /carracing-demo/
---

### Run29 · Iteration 27

<video controls playsinline preload="metadata" style="width:100%;max-width:760px;display:block;margin:1rem auto;" aria-label="CarRacing PPO driving demonstration on three selected tracks">
  <source src="{{ '/technotesPdf/CarRacing_Run29_demo.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support embedded MP4 playback.
</video>

[Download MP4](/technotesPdf/CarRacing_Run29_demo.mp4) · 64.56 seconds · 50 FPS

This is a **selected driving demonstration**, not the full evaluation benchmark. The video shows three tracks replayed with the same Run29 iteration-27 checkpoint, using deterministic Beta-mean actions.

| Track seed | Actual replay reward |
|---:|---:|
| 101 | 890.10 |
| 202 | 878.26 |
| 505 | 834.37 |

Seeds 303 and 404 are not included in this edited demonstration. Cross-machine replay scores differed from the original training logs; the report discusses the numerical sensitivity experiment in Section 8.4. The video is not intended as an unbiased estimate of generalization performance.

### Research reports

- [English report](/technotesPdf/CarRacing_PPO_Research_en.pdf)
- [中文版研究报告](/technotesPdf/CarRacing_PPO_Research_zh.pdf)
