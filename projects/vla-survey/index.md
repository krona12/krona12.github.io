---
layout: project
title: Embodied AI Large Models Survey
subtitle: A Comprehensive Review and Future Perspectives on Embodied AI Large Models
kicker: Second author · Published in Radio Engineering
---

**A robot has time to reason about what to pick up. How much time does it have to correct a slipping grasp?** The gap between those two decisions motivates our survey of vision-language-action (VLA) models.

[Read the published article on CNKI](https://kns.cnki.net/kcms2/article/abstract?v=29HrapzBqeUlFxl9LlVj7D0SoAvmS7hMnaJplobHmGpQQvmEHBhEeGXZl0j80EwmWOfkEXLpmzpaI5N5x_-aB8i43U0wA_rPHVD5n2vd3A7VV09ywFI18zGbJnM2aO7glbPblNmPWVRubxjTY859mKsCjl3a3c2O-il4Ryr-VSg=&uniplatform=NZKPT)

## Two questions for any VLA model

I helped develop a taxonomy that separates two design choices. **How does the model represent motion?** And **where does the system divide reasoning from control?** A model’s answer to the first question leaves the second open.

<figure class="project-figure">
  <a href="{{ '/assets/projects/vla-survey/architectures.png' | relative_url }}"><img src="{{ '/assets/projects/vla-survey/architectures.png' | relative_url }}" alt="Figure 5 compares autoregressive action tokens, continuous diffusion and a two-system VLA architecture" loading="lazy"></a>
  <figcaption>Figure 5 from the survey. On the left, compare the two action decoders. On the right, follow the handoff from semantic reasoning to control. Open the figure for detail.</figcaption>
</figure>

**Motion generation.** Discrete tokens let an autoregressive model predict actions in sequence. Diffusion and flow matching generate continuous trajectories. I compared the implications for precision, smoothness and inference latency.

**Planning and control.** OpenVLA places perception and action prediction in one end-to-end model. Helix separates slower semantic reasoning from a fast control policy. A grasp correction can then run at a different rate from a change of plan.

## What does a benchmark actually test?

We reviewed **six simulation platforms and eight datasets and benchmarks**. A useful comparison begins by asking what the robot can observe, how far a task extends and what counts as success. Those choices shape what a reported score tells us about generalization.
