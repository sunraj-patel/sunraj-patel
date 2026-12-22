<p align="center">
  <a href="https://sunraj-patel.github.io"><img src="assets/header.svg" alt="Sunraj Patel: scientific ML, materials, ML systems" width="100%"></a>
</p>

<p align="center">
  <a href="https://sunraj-patel.github.io"><img src="https://img.shields.io/badge/Website-sunraj--patel.github.io-9a4a2c?style=flat-square&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="mailto:sunrajp23@iitk.ac.in"><img src="https://img.shields.io/badge/Email-sunrajp23%40iitk.ac.in-3d5446?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/sunraj-patel-b55a80196/"><img src="https://img.shields.io/badge/LinkedIn-Sunraj_Patel-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://doi.org/10.1088/1402-4896/aeb580"><img src="https://img.shields.io/badge/Physica_Scripta-2026-252929?style=flat-square&logo=doi&logoColor=white" alt="Physica Scripta 2026"></a>
</p>

### Hi, I'm Sunraj

I'm a final-year B.Tech student in Materials Science and Engineering at **IIT Kanpur**, with a minor in Machine Learning. I work on models that carry enough scientific structure to stay reliable outside their training data, and on the systems that run them.

- **Research:** physics-informed neural networks, DFT, GNN screening checked against first principles, and leakage-aware evaluation.
- **Open source:** three pull requests to **PyTorch** across AOTAutograd, the MPS backend and the Inductor compiler, one of them merged.
- **Systems:** an LLM inference engine for Apple Silicon (paged KV cache, continuous batching, int4/int8), and a low-latency C++20 Nasdaq ITCH feed handler and order book (zero-copy, lock-free, about 165M messages/s).

### Featured work

| Project | Result |
| :-- | :-- |
| [**Physics-informed NN for crack-tip stresses**](https://doi.org/10.1088/1402-4896/aeb580) · *Physica Scripta* 2026 | Near-tip stress R² **0.90** vs 0.19 for a plain network |
| [**LLM inference engine on Apple Silicon**](https://sunraj-patel.github.io/work/engine.html) · MLX + C++, AI-assisted build | 4-bit decode **220** tok/s (1 request) and **823** (8) on an M3 Pro; llama.cpp 196 / 485, mlx_lm 326 / 1494 |
| [**PyTorch: MPS, Inductor, AOTAutograd**](https://github.com/pytorch/pytorch/pulls?q=is%3Apr+author%3Asunraj-patel) · 1 merged, 2 open | Fixes for silently wrong gradients and codegen bugs, with regression tests; the AOTAutograd fix is merged |
| [**Nasdaq ITCH feed handler + order book**](https://sunraj-patel.github.io/work/engine.html) · C++20 | **~165M** msgs/s zero-copy parse; full 268.7M-message day, 0 invariant violations |
| [**GNN screening, checked against DFT**](https://github.com/sunraj-patel/GNN-Guided-High-Throughput-Screening) · in preparation | Bulk modulus within 10% of DFT for **14 / 15** candidates |
| [**Leakage-aware perovskite ML**](https://github.com/sunraj-patel/ugp-psc) | Test R² drops **0.63 → 0.42** once whole publications are held out |
| [**Diffusion screening of ABX₃ perovskites**](https://arxiv.org/abs/2611.00766) · preprint | Bandgap-targeted composition generation |

### Toolbox

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/C%2B%2B20-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++20"> <img src="https://img.shields.io/badge/Metal-222222?style=for-the-badge&logo=apple&logoColor=white" alt="Metal"> <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge" alt="SQL"><br>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit--learn"> <img src="https://img.shields.io/badge/XGBoost-2E7D32?style=for-the-badge&logo=xgboost&logoColor=white" alt="XGBoost"> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph"><br>
  <img src="https://img.shields.io/badge/Quantum%20ESPRESSO-3d5446?style=for-the-badge" alt="Quantum ESPRESSO"> <img src="https://img.shields.io/badge/ALIGNN%20%C2%B7%20MACE-9a4a2c?style=for-the-badge" alt="ALIGNN · MACE"> <img src="https://img.shields.io/badge/Abaqus-005386?style=for-the-badge" alt="Abaqus"><br>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS"> <img src="https://img.shields.io/badge/Linux-222222?style=for-the-badge&logo=linux&logoColor=white" alt="Linux"> <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
</p>

### Contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sunraj-patel/sunraj-patel/output/github-snake-dark.svg">
    <img src="https://raw.githubusercontent.com/sunraj-patel/sunraj-patel/output/github-snake.svg" alt="Contribution graph eaten by a snake" width="100%">
  </picture>
</p>

<p align="center"><sub>Resumes, publications and project details: <a href="https://sunraj-patel.github.io">sunraj-patel.github.io</a></sub></p>
