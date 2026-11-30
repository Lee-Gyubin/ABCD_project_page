<div align="center">

# ABCD: Adaptive Inference-Time Scaling via Cyclic Diffusion Search

[![Project Page](https://img.shields.io/badge/Project-Page-2563eb)](https://lee-gyubin.github.io/ABCD_project_page/)
[![arXiv](https://img.shields.io/badge/arXiv-2505.14036-b31b1b)](https://arxiv.org/abs/2505.14036)
[![Paper](https://img.shields.io/badge/Paper-PDF-555555)](https://arxiv.org/pdf/2505.14036.pdf)
[![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-6f42c1)](https://lee-gyubin.github.io/ABCD_project_page/)

[Gyubin Lee](https://lee-gyubin.github.io)<sup>\*,1</sup>,
[Truong Nhat Nguyen Bao](https://mlml.kaist.ac.kr/219d50e9-3ef1-8073-b19b-c1e68e8cf905)<sup>\*,1</sup>,
[Jaesik Yoon](https://jaesikyoon.com/)<sup>1,4</sup>,
[Dongwoo Lee](https://www.linkedin.com/in/dongwoo-%E2%80%8Dlee-7a5731225/?originalSubdomain=kr)<sup>1</sup>,
[Minsu Kim](https://minsuukim.github.io/)<sup>1,2</sup>,
[Yoshua Bengio](https://yoshuabengio.org/)<sup>2</sup>,
[Sungjin Ahn](https://mlml.kaist.ac.kr/sungjinahn)<sup>1,3</sup>

<sup>1</sup>KAIST &nbsp; <sup>2</sup>Mila &nbsp; <sup>3</sup>NYU &nbsp; <sup>4</sup>SAP
<br>
<sup>\*</sup>Equal contribution

**NeurIPS 2025**

</div>

<p align="center">
  <img src="static/images/ABCD_main_fig.png" alt="ABCD overview" width="100%">
</p>

This repository contains the source of the ABCD project page:
**[lee-gyubin.github.io/ABCD_project_page](https://lee-gyubin.github.io/ABCD_project_page/)**

## Abstract

Diffusion models have demonstrated strong generative capabilities across domains ranging from image synthesis to complex reasoning tasks. However, most inference-time scaling methods rely on fixed denoising schedules, limiting their ability to allocate computation based on instance difficulty or task-specific demands adaptively. We introduce the challenge of adaptive inference-time scaling—dynamically adjusting computational effort during inference—and propose Adaptive Bi-directional Cyclic Diffusion (ABCD), a flexible, search-based inference framework. ABCD refines outputs through bi-directional diffusion cycles while adaptively controlling exploration depth and termination. It comprises three components: Cyclic Diffusion Search, Automatic Exploration-Exploitation Balancing, and Adaptive Thinking Time. Experiments show that ABCD improves performance across diverse tasks while maintaining computational efficiency.

## Method

ABCD treats diffusion inference as a search that cycles back and forth along the diffusion timeline. Each cycle runs three components:

1. **Cyclic Diffusion Search (CDS).** Denoise N particles from t = T to t = 0 with accelerated DDIM, keep the top-K by reward, copy each J times, and noise the copies back to a go-back timestep for the next cycle.
2. **Automatic Exploration-Exploitation Balancing (AEEB).** Instead of one fixed go-back timestep, the copies are spread over a *temperature pool* of several timesteps, so shallow and deep exploration run in parallel. Temperatures that do not help are dropped by the next top-K selection.
3. **Adaptive Thinking Time (ATT).** The search stops once all top-K particles have come from the lowest temperature for κ consecutive cycles, a sign that global exploration is no longer needed. Easy instances stop early; hard ones get more cycles.

<details>
<summary>Pseudo-code</summary>
<p align="center">
  <img src="static/images/ABCD_Pseudo.png" alt="ABCD pseudo-code" width="80%">
</p>
</details>

## Results

ABCD is compared against base diffusion, Best-of-N (BoN), Sequential Monte Carlo (SMC), Beam Search (BS), and Search over Path (SoP).

| Task | Highlight |
| --- | --- |
| Mixture of Gaussians (toy) | 100% success rate on both datasets |
| Sudoku | 100% accuracy on the harder test sets (SoP: 95.5%) |
| Pixel Maze (OOD, sizes 11–15) | Near-perfect success, reached significantly faster than all baselines |
| OGBench Point Maze | Only method with perfect performance on both Large and Giant mazes |
| QM9 3D molecular structure | Molecular stability of ~0.99 (SoP: 0.94) |
| Text-to-Image | Matches the compressibility SoP reaches at 272 s in under a quarter of the time |

<p align="center">
  <img src="static/images/ABCD_full_results.png" alt="ABCD results across tasks" width="100%">
</p>

See the [project page](https://lee-gyubin.github.io/ABCD_project_page/) and the [paper](https://arxiv.org/abs/2505.14036) for ablations and full details.

## Citation

```bibtex
@misc{lee2025adaptiveinferencetimescalingcyclic,
      title={Adaptive Inference-Time Scaling via Cyclic Diffusion Search},
      author={Gyubin Lee and Truong Nhat Nguyen Bao and Jaesik Yoon and Dongwoo Lee and Minsu Kim and Yoshua Bengio and Sungjin Ahn},
      year={2025},
      eprint={2505.14036},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/2505.14036},
}
```

## About this repository

The page is a static site served by GitHub Pages from the `master` branch.

```
index.html        # page content
static/css/       # styles (Bulma + custom)
static/js/        # scripts
static/images/    # figures
```

To preview locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Acknowledgments

This page was built using the [Academic Project Page Template](https://github.com/eliahuhorwitz/Academic-project-page-template), which was adopted from the [Nerfies](https://nerfies.github.io/) project page.

## License

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This website is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
