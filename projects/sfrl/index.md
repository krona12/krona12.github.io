---
layout: project
title: SFRL
subtitle: See First, Reason Later for Hierarchical Open-Vocabulary Object Navigation with Reinterpretable Scene Memory
kicker: First author · Under review at CVPR 2027
---

**Find the sink beside the bathtub.** Two sinks come into view. By the time the robot sees the bathtub, one sink has disappeared from the frame. Can the agent recover the correct target without walking back?

I developed SFRL to treat localization as **sequential inference across views**. Its memory keeps objects, regions and scenes linked to their original observations, so a new clue can change the interpretation of an earlier one.

<figure class="project-figure">
  <a href="{{ '/assets/projects/sfrl/sfrl-teaser.png' | relative_url }}"><img src="{{ '/assets/projects/sfrl/sfrl-teaser.png' | relative_url }}" alt="The agent switches to sink B after locating the bathtub" loading="lazy"></a>
  <figcaption>The bathtub appears after sink B has left the field of view. Linking the two observations changes the preferred target.</figcaption>
</figure>

<details class="case-note">
  <summary>Why does the decision shift to sink B?</summary>
  <p>The new view locates the bathtub relative to a region the agent has already mapped. That region links back to sink B and its earlier image. The agent can now test the missing spatial relation even though the sink is out of view.</p>
</details>

## Which memories deserve a second look?

I used a factor graph to propagate evidence across competing interpretations. **Value of information** directs a limited visual reasoning budget toward the earlier images most likely to resolve the ambiguity. The updated scene hypotheses constrain how the agent reads memory through a KL projection.

<figure class="project-figure">
  <a href="{{ '/assets/projects/sfrl/sfrl-framework.png' | relative_url }}"><img src="{{ '/assets/projects/sfrl/sfrl-framework.png' | relative_url }}" alt="Hierarchical scene memory, retrospective reasoning and context-guided attention" loading="lazy"></a>
  <figcaption>Only a selected subset of stored views returns to the vision-language model for detailed inspection.</figcaption>
</figure>

## From retrieval to navigation

With the same instructions and RGB-D observations, the mean reciprocal rank of the relevant reference object rose from **0.36 to 0.57** across more than 2,000 LangMap samples.

In a separate single-goal comparison using Qwen2.5-VL-7B for both methods, SFRL reached **34.9% success** against 21.2% for 3D-Mem, a gain of **13.7 percentage points**. SPL rose from 8.7% to 17.5%.
