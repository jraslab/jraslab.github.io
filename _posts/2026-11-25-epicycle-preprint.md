---
title: "Preprint on EpiCycle (3D segmentation of stratified epithelial tissues) now posted!"
categories:
#  - Post Formats
tags:
#  - Post Formats
#  - readability
#  - standard
---
Our manuscript from first-author Elgene Quitevis and colleagues describing a new image analysis tool is now posted on [bioRxiv](https://doi.org/10.64898/2026.11.20.767655).

Recent advances in deep learning-based methods have revolutionized scientists' abilities to accurately segment cellular morphologies. However, although these methods work well for simple epithelial sheets, many cells and organs contain more complex architectures for which segmentation remains challenging. In our preprint, we address 3D segmentation of a specific complex organ architecture---the stratified epithelium---that is found in glandular and mucosal organs and skin. We present an iterative segmentation framework called EpiCycle that builds on two existing tools (Cellpose and u-Segment3D) to explicitly incorporate expert (i.e., human) annotation. Our method does not rely on existing ground-truth data, but rather progressively generates high-quality segmentations in a step-wise manner.

We demonstrate that our framework can:
1. Enable the training of domain-specialized models that outperform current "out-of-the-box" segmentation methods.
2. Scale to tissue-level reconstructions of an example stratified epithelium (the adult zebrafish epidermis).
3. Translate to novel stratified epithelia (mouse salivary gland and human skin) with little user intervention.
4. Generate biologically interpretable morphometric data (using human fetal skin as a proof-of-principle).
Importantly, we provide a user-friendly GUI that functions in the popular image analysis tool napari (install EpiCycle from [GitHub](https://github.com/eL-Gene/EpiCycle)).

Congratulations to all the co-authors!

![Quitevis et al. 2026](/assets/images/Quitevis_etal_Fig6.png){: .align-center}

Here is an example of the interactive interface:

<video controls width="640" preload="metadata">
  <source src="/assets/videos/EpiCycle_step3_inspect_v11.mp4" type="video/mp4">
  Your browser does not support the MP4 video tag.
</video>


