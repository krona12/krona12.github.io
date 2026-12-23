---
layout: project
title: PhysArtGen
subtitle: Interactive and Physically Controllable Articulated 3D Assets Generation
kicker: Second author · Under review at CVPR 2027
---

**Generate a cabinet with three drawers.** The test comes when the robot pulls a handle. Each drawer must fit its opening, travel along the right axis and stop at the right limit.

PhysArtGen turns a text instruction into an **interactive, articulated 3D asset** with controllable dimensions at real-world scale. Watch how a generated object becomes a task a robot can practice in simulation.

<figure class="project-figure">
  <video class="project-video" controls playsinline preload="none" aria-label="Object generation, joint assembly and robot interaction · 2 min 16 s" poster="{{ '/assets/projects/physartgen/demo-poster.jpg' | relative_url }}">
    <source src="{{ '/assets/projects/physartgen/demo-web.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/projects/physartgen/demo-web.mp4' | relative_url }}">Open the video</a>
  </video>
  <figcaption>Object generation, joint assembly and robot interaction · 2 min 16 s</figcaption>
</figure>

[Original high-resolution video]({{ '/assets/projects/physartgen/demo.mp4' | relative_url }})

## From plausible geometry to plausible motion

I helped design the **Physics Adapter** to preserve relative scale and placement across independently generated parts. I also designed an **Actor–Critic–Verifier** framework that uses multi-view renderings to refine the assembly and joint parameters in URDF.

<figure class="project-figure">
  <a href="{{ '/assets/projects/physartgen/framework.png' | relative_url }}"><img src="{{ '/assets/projects/physartgen/framework.png' | relative_url }}" alt="Generating parts and assembling them into interactive articulated assets" loading="lazy"></a>
  <figcaption>A text description becomes a set of parts, then a model with joint types, axes and motion limits.</figcaption>
</figure>

In our ablation, the multimodal model’s joint score rose from **50.5%** for a single generation to **60.4%** after one correction and **66.5%** with iterative verification. This measures the quality of predicted joints across three test cases, averaged over five runs.

## From simulation to hardware

I helped build **PhysArtSet**, covering 1,088 objects and 2,856 parts across 29 categories. The team trained PPO policies in robosuite with generated assets and transferred them to Franka and xArm robots **without fine-tuning**. The real-world tasks included opening drawers and a refrigerator.
