---
layout: project
title: E3-Nav
subtitle: Three-Stage Progressive Grounding for Multi-Granularity Open-Vocabulary Navigation
kicker: First author · Under review at npj Computer Vision
---

**Which brown armchair?** The white blanket and red pillow help. The leather couch beside it settles the question. Yet a robot can identify the right chair and still finish behind it, with the upholstery hidden from view.

I developed E3-Nav, a **training-free framework for progressive grounding**. The same instruction guides three decisions as the agent moves through an unfamiliar home. Each decision calls for different evidence.

<figure class="project-figure">
  <a href="{{ '/assets/projects/lander-nav/e3-overview.png' | relative_url }}"><img src="{{ '/assets/projects/lander-nav/e3-overview.png' | relative_url }}" alt="An apartment map with a brown chair, nearby landmarks and candidate paths" loading="lazy"></a>
  <figcaption>Three decisions in one episode: which frontier to explore, which chair to select and where to stop.</figcaption>
</figure>

## One route, two views

Watch the same five-goal episode from two perspectives. The textured map shows the context that distinguishes similar objects. The top-down map makes the cost of a detour and the choice of a stopping point visible.

<figure class="project-figure">
  <video class="project-video" controls playsinline preload="none" aria-label="Camera view and textured map · 2 min 02 s" poster="{{ '/assets/projects/lander-nav/rgb-poster.jpg' | relative_url }}">
    <source src="{{ '/assets/projects/lander-nav/navi_process_fresh_rgbmap.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/projects/lander-nav/navi_process_fresh_rgbmap.mp4' | relative_url }}">Open the video</a>
  </video>
  <figcaption>Camera view and textured map · 2 min 02 s</figcaption>
</figure>

<figure class="project-figure">
  <video class="project-video" controls playsinline preload="none" aria-label="Camera view and top-down navigable space · 2 min 02 s" poster="{{ '/assets/projects/lander-nav/top-poster.jpg' | relative_url }}">
    <source src="{{ '/assets/projects/lander-nav/navi_process_fresh_topdown.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/projects/lander-nav/navi_process_fresh_topdown.mp4' | relative_url }}">Open the video</a>
  </video>
  <figcaption>Camera view and top-down navigable space · 2 min 02 s</figcaption>
</figure>

## From a landmark to a viewpoint

A landmark can guide exploration before the target appears. Once several chairs come into view, I separate the target from its landmarks while retaining the full instruction. **Multi-query spatial voting** pools retrieval evidence with Noisy-OR across neighboring objects. The most coherent group narrows the search to a region, then the landmarks help rank individual chairs.

The final decision is geometric. E3-Nav searches for a viewpoint the robot can reach with a clear line of sight to the selected instance.

<figure class="project-figure">
  <a href="{{ '/assets/projects/lander-nav/e3-framework.png' | relative_url }}"><img src="{{ '/assets/projects/lander-nav/e3-framework.png' | relative_url }}" alt="E3-Nav frontier ranking, spatial voting and stopping-point search" loading="lazy"></a>
  <figcaption>The three stages use observations and object memory to select a route, a target and a viewpoint.</figcaption>
</figure>

## How much does the last decision matter?

On instance-level goals in LangMap’s detailed multi-goal setting, success rose from **27.8% to 37.5%** over MTU3D. Success weighted by path length (SPL) rose from **14.3% to 19.6%**. Enabling viewpoint selection alone brought success to 35.2%, a gain of **7.4 percentage points**.

<figure class="project-figure">
  <a href="{{ '/assets/projects/lander-nav/e3-results.png' | relative_url }}"><img src="{{ '/assets/projects/lander-nav/e3-results.png' | relative_url }}" alt="Trajectory comparisons for a wall mirror and an owl picture" loading="lazy"></a>
  <figcaption>Compare the final views of the bathroom mirror and the owl picture. Purple traces E3-Nav and red traces MTU3D.</figcaption>
</figure>
