<div align="center">

# Latency-aware progressive pruning for real-time FPGA enhancement of extremely low-light RAW images

**Muhammad Bilal · Muhammad Shehzad Hanif · Muhammad Jamal Abdulaal**<br>
King Abdulaziz University, Jeddah

[![Supplementary](https://img.shields.io/badge/Supplementary-PDF%2C%2064%20pages-blue?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](supplementary.pdf)
[![Paper](https://img.shields.io/badge/Paper-J.%20Real--Time%20Image%20Process.%20(manuscript)-555?style=for-the-badge)](#citation)
[![Code](https://img.shields.io/badge/Code-on%20acceptance-orange?style=for-the-badge&logo=github)](#code)

![FPGA](https://img.shields.io/badge/FPGA-bit--exact%20on%20the%20board-2ea44f?style=flat-square)
![Ultra96](https://img.shields.io/badge/Ultra96--V2-30.2%20fps%20%40%20960%C3%97544-2ea44f?style=flat-square)
![XCZU15EG](https://img.shields.io/badge/XCZU15EG-1080p%20%C2%B7%20~32%20fps%20(est.)-yellow?style=flat-square)
![SID](https://img.shields.io/badge/SID%20Sony-28.49%20dB%20%C2%B7%2023.7k%20MAC%2Fpx-informational?style=flat-square)

<img src="assets/hero.jpg" width="100%" alt="Low-light RAW input, output of this work and reference">

<sub>SID Sony test image at ×250: 0.04 s exposure (gained for display), output of the integer model that the FPGA reproduces bit for bit, and the 10 s reference.</sub>

</div>

---

## At a glance

- **The question.** The most accurate RAW low-light networks cost more than 150k multiply-accumulates per pixel and seconds per frame on an embedded GPU. What can such a network give up to run at video rate on an FPGA, and what does each sacrifice cost?
- **The answer.** The See-in-the-Dark (SID) U-Net, pruned against a *measured latency model* instead of the MAC count, in three steps, from the trained network. A thumbnail of the **previous frame** supplies the global context a small network lacks, so the hardware needs no frame buffer.
- **The result.** 23.7k MAC per packed pixel (7.8× less than the U-Net), 26 ms per 12-megapixel frame on an RTX 2080 Ti, and an integer version that runs **bit-exactly** on two FPGA designs.

## Key results

| | |
|---|---|
| SID Sony test, all 598 short exposures, scene means | **28.49 dB** PSNR, 0.802 SSIM (deployed network), 28.34 ± 0.28 dB over three seeds |
| Compute | **23.7k MAC** per packed pixel, 0.42 M parameters |
| RTX 2080 Ti, fp16, 12 MP frame | **26.15 ms** (SID U-Net 57.77 ms, CANS++ 416.03 ms) |
| Jetson Nano, TensorRT fp16, 1080p | **225.5 ms**, 2.4× faster than the U-Net |
| Integer model vs floating point, all 598 exposures | **−0.01 dB** at 960 × 544, **−0.03 dB** at 1080p |
| Ultra96-V2 (XCZU3EG), shared engine, *measured on the board* | **30.2 fps** at 960 × 544, every output value bit-exact, 4.58 W (regulator output rails) |
| XCZU15EG, streaming dataflow, *after place and route* | **289.6 MHz**, about **32.1 fps** at 1080p (estimate from an RTL-calibrated timing model) |

## How it works

<div align="center">
<img src="assets/architecture.png" width="92%" alt="Pruned U-Net with thumbnail branch">
</div>

```mermaid
flowchart LR
    A["RAW frame t<br/>Bayer mosaic"] --> B["Pack 2×2<br/>× exposure ratio"]
    B --> C["Pruned U-Net<br/>23.7k MAC/px · int8 / int10<br/><b>FPGA fabric, line streaming</b>"]
    C --> D["sRGB frame t"]
    E["Thumbnail of frame t−1<br/>16×16 block means"] --> F["Thumbnail branch<br/>about 90 MAC/px<br/><b>ARM processor</b>"]
    F -- "FiLM scale / shift<br/>+ context maps" --> C
```

1. **Latency-aware pruning.** Every channel carries a gate. A sparsity penalty weights each gate by the *modelled time* of its channel, so full-resolution channels are expensive and deep channels are cheap. Channels are removed in three steps (75 % → 55 % → 40 % of the modelled time), with fine-tuning between steps.
2. **Thumbnail branch.** A small dilated network reads a 16 × 16 block-mean thumbnail and modulates the bottleneck and the decoder. Reading the *previous* frame keeps the hardware free of a frame buffer.
3. **Integer arithmetic.** 8-bit weights, 8-bit activations (10-bit at full resolution), 15-bit requantization. The PyTorch integer model, the C++ model, the RTL simulation and the board agree on every output value.

## Why latency and not MAC

<table>
<tr>
<td width="50%"><img src="assets/levels.png" alt="Compute and time per U-Net level"></td>
<td width="50%"><img src="assets/pareto.png" alt="Accuracy against latency"></td>
</tr>
<tr>
<td><sub>A MAC-guided pruner empties the deep levels, which are cheap in time and see the widest context. Guided by latency, the pruner keeps them.</sub></td>
<td><sub>PSNR against RTX 2080 Ti time per 12 MP frame on the SID Sony test set.</sub></td>
</tr>
</table>

- At equal compute and training, latency-guided networks are **about 15 % faster** than MAC-guided ones with no loss of accuracy. A uniformly scaled U-Net is about as fast, so the gain in time holds against MAC-guided pruning.
- Pruning from the trained U-Net is worth **+0.69 dB** over the same widths trained from scratch (three seeds, every seed positive).
- CANS++ pruned to the same compute and trained the same way is **0.77 dB more accurate but 8.7× slower**. Its time lies in layer normalization, attention reshapes and depthwise convolutions, which a MAC count does not see.

## Visual comparison

<img src="assets/visual_comparison.jpg" width="100%" alt="Visual comparison of eight methods">

<sub>Two SID Sony test images at ×300 (top) and ×250 (bottom) with full-resolution crops. Each header gives the RTX 2080 Ti time per 12 MP frame, each image its PSNR. This work is shown as its integer model. The images were chosen so that the gaps of this work to every other network are close to their means over the test set.</sub>

## Hardware

| | XCZU15EG (ALINX AXU15EGB) | XCZU3EG (Ultra96-V2) |
|---|---|---|
| Architecture | one dataflow stage per layer, all activations on chip | one shared 8 × 8 engine, feature maps in DDR |
| Input | 1920 × 1088 Bayer | 960 × 544 Bayer |
| DSP / BRAM / URAM | 2509 (71 %) / 361 (49 %) / 111 (99 %) | 320 (89 %) / 132.5 (61 %) / – |
| Clock | 289.6 MHz | 250 MHz |
| Frame rate | about 32.1 fps (estimate) | 30.2 fps, 29.9 fps in the full loop with display |
| Evidence | out-of-context place and route, RTL co-simulation | measured on the board, output bit-exact |

<details>
<summary><b>What the results do not show</b></summary>

- The 1080p design is evaluated after out-of-context place and route, with a vectorless power estimate. The board measurement uses a different architecture at a quarter of the resolution.
- Frames on the board come from memory, not a camera. Power is the sum of the regulator output rails, not the 12 V input.
- LLPackNet is faster on the GPUs, level with this work on the 1080p crop and better at ×300 with 0.033 s exposures.
- The pruning comparison rests on one seed per network. The previous-frame thumbnail was tested on bursts of still images, not on real video.

</details>

## Supplementary material

[**supplementary.pdf**](supplementary.pdf) (64 pages) gives every result that does not fit the paper: per-scene and per-ratio results, every training technique tried, pruned widths, per-operation profiles, latency on every device, the FPGA designs and budgets, visual comparisons and a survey of prior hardware designs.

## Code

Code, trained networks and hardware sources (PyTorch, C++ / Vitis HLS, PYNQ notebook) will be released in this folder on acceptance of the paper.

## Citation

```bibtex
@article{bilal_jrtip_lowlight,
  title   = {Latency-aware progressive pruning for real-time {FPGA} enhancement of extremely low-light {RAW} images},
  author  = {Bilal, Muhammad and Hanif, Muhammad Shehzad and Abdulaal, Muhammad Jamal},
  journal = {Journal of Real-Time Image Processing},
  note    = {Manuscript, citation updated on publication}
}
```
