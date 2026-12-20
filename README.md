# L2G-Map
<p align="center">

  <h1 align="center">L2G-Map: Local-to-Global Mapping via Hierarchical Diffusion Refinement and Elliptical Bayesian Fusion</h1>
  <p align="center">
    <a href="https://www.researchgate.net/profile/Siyu-Li-45"><strong>Siyu Li</strong></a>
    ·
    <strong>Xinying Hong</strong>
    ·
    <strong>Fei Teng</strong>
    ·
    <strong>Kang Zeng</strong>
    ·
    <strong>Hao Shi</strong>
    ·
    <a href="https://aee.zust.edu.cn/info/1101/3809.htm"><strong>Beiping Hou</strong></a>
    ·
    <a href="http://robotics.hnu.edu.cn/info/1176/2960.htm"><strong>Zhiyong Li†</strong></a>
    ·
    <a href="https://yangkailun.com"><strong>Kailun Yang†</strong></a>
</p>

<!-- <p align="center">
    <a href="https://pytorch.org/get-started/locally/"><img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-ee4c2c?logo=pytorch&logoColor=white"></a>
    <br>
    <a href="https://arxiv.org/pdf/2607.21281">
      <img src='https://img.shields.io/badge/Paper-green?style=for-the-badge&logo=adobeacrobatreader&logoWidth=20&logoColor=white&labelColor=66cc00&color=94DD15' alt='Paper PDF'>
    </a>
</p> -->

## Motivation
<div align=center>
<img src="https://github.com/lynn-yu/L2G-Map/blob/main/intro.png" width="400" height="500"  >
</div>

## Framework
<div align=center>
<img src="https://github.com/lynn-yu/L2G-Map/blob/main/framework.png" >
</div>

### Abstract
Offline high-definition maps provide essential geometric and topological priors for autonomous driving systems. Pure-vision solutions have become the predominant paradigm for large-scale HD mapping due to their cost-effectiveness and scalability. However, local-to-global mapping under visual conditions confronts two fundamental challenges: single-shot local observations are susceptible to viewpoint variation and environmental interference, leading to geometric deviations, while multi-source local information exhibits heterogeneous confidence, rendering globally consistent aggregation difficult. To address these, this paper proposes L2G-Map, a framework comprising hierarchical prior diffusion refinement and elliptical space Bayesian fusion. The former jointly embeds temporal context and centerline priors to guide structure completion and topology recovery during denoising, alleviating the information incompleteness inherent in pure-vision settings. The latter incorporates an adaptive weighting strategy driven by elliptical distance propagation, enabling probabilistically optimal aggregation of multi-source information under the Bayesian posterior update paradigm. Extensive experiments on nuScenes and Argoverse benchmark datasets verify the effectiveness of L2G-Map. The proposed refinement component yields consistent local map accuracy improvements across different datasets. Under sensor-degraded conditions, a 3.27% mIoU gain is achieved. Furthermore, the adaptive fusion component significantly enhances the accuracy of global maps. The fused global map can be flexibly embedded into different online map models, yielding an 18.26% mIoU improvement in semantic map construction and a 20.00% enhancement in vectorized map construction, demonstrating the overall advantages of the proposed closed-loop pipeline

### Update
2026.12 Init repository.

### 🤝 Publication:
Please consider referencing this paper if you use the ```code``` from our work.
Thanks a lot :)

```
article{li2025l2g-map,
  title={L2G-Map: Local-to-Global Mapping via Hierarchical Diffusion Refinement and Elliptical Bayesian Fusion},
  author={Li, Siyu and Hong, Xinying and Teng, Fei and Zeng, Kang and Shi, Hao and Hou, Beiping and Li, Zhiyong and Yang, Kailun},
  journal={arXiv preprint arXiv:2503.02578},
  year={2025}
}
```
