---
title: "ChannelMixer: A Pretrainable Tokenizer for Scalable Multi-Channel Vision Transformers"
date: 2026-12-01
summary: "Why Vision Transformers struggle with microscopy and satellite images, and how our NeurIPS 2026 paper keeps them fast by mixing channels inside each patch."
series: ["Papers", "Machine Learning", "Computer Vision", "NeurIPS"]
weight: 1
aliases: ["/blog/ChannelMixer/"]
tags: ["Papers", "NeurIPS", "Machine Learning", "Deep Learning", "Vision Transformers", "Microscopy", "Remote Sensing"]
author: ["Lucas Miranda"]
cover:
  image: /channelmixer/channelmixer_thumb.webp
  alt: "ChannelMixer overview"
  hiddenInSingle: true
---

![ChannelMixer explained as a comic](/channelmixer/channelmixer_comic.webp "ChannelMixer explained as a comic")

*ChannelMixer in three rows: why microscopy needs many channels, why that is a problem for Vision Transformers, and how ChannelMixer keeps one token per patch.*

Imagine Minerva, who has a peculiar form of colour blindness: she perceives only one colour. In a natural image, the red, green and blue channels that our retinas process are strongly correlated, so outside she can still recognise the trees around her house and the clouds in the sky. Working as a cell biologist, her situation would be very different. In fluorescence microscopy, each channel shows a distinct structure, such as the nucleus, the membrane or the cytosol, and the channels are often weakly correlated. Viewed on its own, each channel shows only part of the cell.

Vision Transformers (ViTs) face the same problem as Minerva when an image is not RGB. This post is about our NeurIPS 2026 paper, [*ChannelMixer: A Pretrainable Tokenizer for Scalable Multi-Channel Vision Transformers*](https://openreview.net/pdf?id=Wrq9Wj3xln), joint work with Lukas Miklautz (shared first authorship), Nikola Bulat, Armin Lambacher, Dexiong Chen and Karsten Borgwardt. The paper appears at NeurIPS 2026 in Sydney.

### Beyond RGB

A microscopy or satellite image can have any number of channels, and in each dataset a channel means something different: a stain, an illumination pattern or a sensor. We worked with six such datasets, from 3 to 29 channels.

![The six datasets used in the paper](/channelmixer/en/CM_1_datasets.png "The six datasets used in the paper")

**Figure 1.** One example per dataset, one tile per channel (cells in viridis, the satellite image in inferno). The numbers on the right of each row count the channels not shown. Images: CHAMMI (CC BY 4.0), PBMC (Severin et al., CC BY-SA 4.0), BSCCM (CC0), So2Sat LCZ42 (CC BY 4.0).

### Tokenizing variable channels

A ViT cuts an image with *K* channels into *N* patches of *S* × *S* pixels, and a tokenizer turns them into tokens of width *D* for the transformer. The standard ViT tokenizer applies one linear map to all *K* × *S*² pixels of a patch, so the number of channels is fixed when the model is built. Current channel-adaptive ViTs, from [ChannelViT](https://arxiv.org/abs/2309.16108) to [ChA-MAEViT](https://arxiv.org/abs/2503.19331), instead *roll out* the channels: one linear map shared by all channels turns every channel of every patch into its own token, and an embedding of the channel identity is added to it. The model then handles any number of channels, but it has to attend over *KN* tokens. ChannelMixer keeps one token per patch. A shallow transformer mixes the *K* channels of each patch into a single channel mixing token (CMT), whose output **t**ᵢ = CMᵩ(**X**ᵢ) becomes the patch token.

![Standard and rolled-out tokenization](/channelmixer/en/CM_2_tokenization.gif "Standard and rolled-out tokenization")

**Figure 2.** How a standard (top) and a rolled-out (middle) tokenizer turn the same three-channel cell into tokens, running side by side. The standard tokenizer makes one token per patch; the rolled-out tokenizer makes one token per channel and patch. The bottom row compares the resulting sequence lengths. Cell image: HPA, from CHAMMI (CC BY 4.0).

### Rolled-out tokenizers do not scale

Self-attention is quadratic in sequence length. Since a rolled-out tokenizer makes the sequence *K* times longer, its attention cost grows with (*KN*)². A 224 × 224 image with 29 channels and 16 × 16 patches already gives 5,684 tokens, against 196 for a standard ViT. At 100 channels, a rolled-out ViT-Small needs 3,965.6 GFLOPs for one forward pass, while ChannelMixer needs 58.9, 67 times fewer. The gap in measured training time follows the same trend.

![GFLOPs and training runtime](/channelmixer/en/CM_3_scaling.png "GFLOPs and training runtime")

**Figure 3.** GFLOPs per forward pass (left) and training runtime per image (right) for a ViT-Small with each tokenizer, from 1 to 100 channels (log scale).

Try it yourself: pick a number of channels and an image size, and compare how long a sequence each tokenizer hands to the ViT.

{{< scaling-calculator lang="en" >}}

**Figure 4.** Interactive. Tokens and attention pairs follow from the patch size (16 × 16) and the number of channels *K*; GFLOPs at 224 × 224 are the measured values from Figure 3, fitted between the measured channel counts; for larger images they are extrapolated, scaling the cost per token with the number of patches and the attention cost with its square.

### ChannelMixer mixes channels inside each patch

For each spatial patch *i*, every channel is first embedded on its own by a shared linear layer. A channel mixing token is prepended to these *K* channel tokens, and a shallow transformer runs over the resulting sequence of length *K* + 1, much like the CLS token in a ViT. After a few layers of attention, the output CMT becomes the only token for that patch. Since the positional embedding is then added as usual, the ViT that follows sees *N* tokens, exactly as it would for an RGB image, and needs no changes. Channel mixing happens locally, over short sequences, so the attention cost drops from O((*KN*)²) to O(*NK*² + *N*²).

![ChannelMixer overview](/channelmixer/en/CM_4_overview.gif "ChannelMixer overview")

**Figure 5.** Each channel of a patch gets the same shared patch embedding. The channel mixing token attends to them and becomes the only token of the patch, *t*ᵢ. The grid of CMTs is then passed to a standard ViT.

### The tokenizer is pretrainable and can be reused across datasets

The ChannelMixer encoder uses no channel-specific embeddings, so it never needs to know which channel is which. As a result, it can be trained on datasets with different channel sets at the same time. We pretrain it as a small autoencoder: the CMT of each patch is copied once per channel, a channel positional embedding (CPE) is added to each copy, and a shallow decoder reconstructs every channel. To make the encoder robust to missing channels, we randomly drop up to half of the input channels in each sample, while the decoder still has to reconstruct all of them. After pretraining, we discard the decoder and keep the encoder as the tokenizer, either frozen or fine-tuned with the rest of the model. Fine-tuning the pretrained tokenizer improves on training from scratch by 4.6 F1 points on in-distribution CHAMMI and by 5.2 on So2Sat, for which we pretrained a separate tokenizer.

![ChannelMixer pretraining](/channelmixer/en/CM_5_pretraining.png "ChannelMixer pretraining")

**Figure 6.** One pretraining step. **(A)** Shared patch embedding. **(B)** CMT encoder. **(C)** Copy the CMT *K* times. **(D)** Add channel positional embeddings (CPE). **(E)** Reconstruct every channel.

Since each patch passes through a single token, the reconstructions show how much of each channel the CMT keeps. Drag the slider over an unseen HPA test cell to compare the original channel with its reconstruction.

{{< recon-viewer lang="en" >}}

**Figure 7.** Interactive. Each patch is reconstructed from its CMT alone, without spatial information. The pretrained autoencoder recovers the coarse layout of every channel; fine-tuning on HPA with the reconstruction loss as a regulariser keeps much finer detail. Images: HPA test cells, from the paper.

### Matching or beating costlier channel-adaptive methods

We compared CM-ViT (the ChannelMixer tokenizer plus a ViT-Small) with three channel-adaptive methods (ChannelViT, DiChaViT and ChA-MAEViT) and with a standard and a rolled-out tokenizer, always with a ViT-Small backbone. CM-ViT was first or second on all seven in-distribution tasks, and had the best mean over the seven CHAMMI out-of-distribution tasks, 2.5 points ahead of the next method.

**Table 1.** Main results on a selection of tasks (the full table is in the paper). F1-macro (%), mean of 3 seeds, ViT-Small. **Bold**: best; *italic*: second best. CHAMMI OOD is the mean over 7 out-of-distribution tasks.

| Method | PBMC | BSCCM 10 cls | So2Sat | CHAMMI OOD |
|---|---:|---:|---:|---:|
| Standard-ViT | 95.92 | 50.92 | 47.36 | 49.10 |
| Rolled-Out-ViT | 96.82 | 47.77 | 50.68 | 53.46 |
| ChannelViT | 96.47 | 47.86 | 50.06 | 53.47 |
| DiChaViT | 95.65 | *52.91* | 48.81 | *55.80* |
| ChA-MAEViT | **97.40** | 48.79 | *55.82* | 54.46 |
| **CM-ViT (ours)** | *96.88* | **53.38** | **58.52** | **58.29** |

The shorter sequence also helps in self-supervised training. DINOv2 trains more stably with large batches, and on 29-channel BSCCM the rolled-out tokenizer only fits 16 images per GPU, at which point its training diverged. ChannelMixer fits the full batch, trains stably, and its linear-probing F1 on the 10-class task is 51.26 against 48.61 for the standard tokenizer.

### Robust to missing channels

We also removed channels at test time. On the 5-channel PBMC dataset we removed every possible subset of channels, and on the 29-channel BSCCM dataset random subsets of increasing size. ChannelMixer degrades more slowly than the standard tokenizer in both. While the advantage on PBMC (where all channels are essential) is slight, CM still reaches 37.72 F1 against 3.62 for the standard tokenizer with 25 of the 29 BSCCM channels removed.

![Robustness to missing channels](/channelmixer/en/CM_6_robustness.png "Robustness to missing channels")

**Figure 8.** F1-macro as channels are removed at test time. **Left:** PBMC (5 channels), every subset of *k* channels removed; grey lines pair both models on the same subset (paired *t*-test, \* *p* < 0.05, \*\*\* *p* < 0.001). **Right:** BSCCM (29 channels), random channels removed.

### Limitations and next steps

Since ChannelMixer collapses *K* channels into one token per patch, two channels in distant patches can only interact through the ViT, after mixing. If a task depends on fine-grained exchange between specific channels far apart in the image, explicit cross-channel attention could do better, at a much higher cost. We did not see this happen with up to 29 channels, so it remains open for images with many more channels. Dense prediction tasks, such as segmentation, may also need more than one token per patch. On the other hand, the tokenizer is channel-agnostic, which means it could be pretrained on much larger and more varied imaging collections, or applied to other multimodal data.

The code is on [GitHub](https://github.com/BorgwardtLab/ChannelMixer). If you are at NeurIPS in Sydney, come by our poster.
