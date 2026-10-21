---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---
<span class='anchor' id='about-me'></span>
# About Me

I am currently a Research Assistant at [The Hong Kong University of Science and Technology (Guangzhou)](https://www.hkust-gz.edu.cn/) (HKUST(GZ)), working with **[Prof. Kaishun Wu](https://kaishun-wu.github.io/)** since July 2026. I received my M.S. (2026) in Computer Technology from [Shenzhen University](https://www.szu.edu.cn/), supervised by **[Prof. Haodi Zhang](https://hdzhangust.github.io/)**, and my B.S. (2023) in Information and Computational Science from [Guangdong University of Technology](https://www.gdut.edu.cn/).

My research lies at the intersection of **AI for Science and intelligent decision-making**, with applications in agriculture and climate. I combine physical modeling, domain knowledge, and reinforcement learning to study how AI can understand environmental processes and support decisions under practical constraints. My recent work includes neural operators for meteorological downscaling and learning-based optimization for agricultural mitigation and livestock planning.

### Research Interests

- **Physics-Informed Environment Modeling** — Combining physical laws and neural operators to model environmental processes across spatial scales.
- **Knowledge-Integrated Spatial Decision-Making** — Integrating domain knowledge and reinforcement learning for spatial planning under resource and environmental constraints.
- **Knowledge-Aware Scientific Agents** — Connecting environmental models, scientific knowledge, and agent reasoning to support long-term planning.

My long-term goal is to build **reliable scientific agents that turn an understanding of the physical world into informed action**, helping address challenges in sustainable agriculture and climate adaptation.

<span class='anchor' id='news'></span>
# 🔥 News

- *2026.7*: I joined HKUST(GZ) as a Research Assistant, supervised by [Prof. Kaishun Wu](https://kaishun-wu.github.io/).
- *2026.4.28*: MSPNO was accepted by IJCAI 2026. It learns high-resolution meteorological fields with spherical, multi-scale, and physics-informed neural operators.

<span class='anchor' id='education'></span>
# 📖 Education

- <span style="font-size: 0.92em;">**2023 - 2026** | **M.S. in Computer Technology**</span>  
  **Shenzhen University**, Shenzhen, China  
  Supervised by **[Prof. Haodi Zhang](https://hdzhangust.github.io/)**.  
  Research on physics-informed operator learning and knowledge-enhanced decision optimization.
- <span style="font-size: 0.92em;">**2019 - 2023** | **B.S. in Information and Computational Science**</span>  
  **Guangdong University of Technology**, Guangzhou, China  
  Recommended for Admission.

<span class='anchor' id='research'></span>
# 💻 Research

<div class="paper-box">
  <div class="paper-box-image"><img src="{{ '/images/research/mspno-method.jpg' | relative_url }}" alt="MSPNO method thumbnail"></div>
  <div class="paper-box-text">
    <strong><a href="https://www.ijcai.org/proceedings/2026/0734.pdf">MSPNO: Spherical Physics-informed Neural Operator for Meteorological Downscaling</a></strong><br>
    A spherical, multi-scale, and physics-informed operator learning framework for high-resolution climate field modeling. The project combines spherical Laplacian decomposition, localized spherical integral operators, and physics-informed constraints to improve geometric continuity and physical consistency.
  </div>
</div>

<div class="paper-box">
  <div class="paper-box-image"><img src="{{ '/images/research/pto-method.jpg' | relative_url }}" alt="PTO method thumbnail"></div>
  <div class="paper-box-text">
    <strong>PTO: Precise Technology Optimization for Agricultural Mitigation</strong><br>
    A county-level technology portfolio optimization pipeline covering 2,901 counties, 105 mitigation technologies, 18 carbon and nitrogen indicators, 4,538 publications, and 22,635 observations. PTO combines expert-guided initialization and curriculum learning to reduce emissions, cost, and implementation complexity.
  </div>
</div>

<div class="paper-box">
  <div class="paper-box-image"><img src="{{ '/images/research/livestock-drl-method.jpg' | relative_url }}" alt="Livestock spatial planning thumbnail"></div>
  <div class="paper-box-text">
    <strong>Knowledge-Enhanced DRL for Livestock Spatial Planning</strong><br>
    A constrained actor-critic planning framework for livestock redistribution under agronomic, environmental, and social constraints. The framework uses PPO, action masking, hierarchical migration/intervention stages, and DRL+LP optimization. Scenario results report 63% nitrogen surplus reduction, 48% ammonia-emission-intensity reduction, and 71% pollution-exposure reduction.
  </div>
</div>

<span class='anchor' id='publications'></span>
# 📝 Selected Publications

<article class="publication-card">
  <div class="publication-meta">
    <span class="publication-venue">IJCAI</span>
    <span class="publication-status">Published · 2026</span>
  </div>
  <h3 class="publication-title">Spherical Physics-informed Neural Operator with Multi-scale Coupling for Meteorological Downscaling</h3>
  <p class="publication-authors"><strong>Yiqiang Ye<sup>*</sup></strong>, Yichi Wang<sup>*</sup>, Jiawei Wen, Jiahui Jiang, Zhaoyu Zhong, Jiangjian Yu, Chunxia Xiao, Haodi Zhang.</p>
  <a class="publication-link" href="https://www.ijcai.org/proceedings/2026/0734.pdf" aria-label="PDF of Spherical Physics-informed Neural Operator with Multi-scale Coupling for Meteorological Downscaling">[PDF]</a>
</article>

<!--
- <span style="font-size: 0.92em;">**Keeping China’s agriculture within environmental boundaries through precision mitigation with minimal technology and cost**</span>  
  <span style="font-size: 0.869em;">Lu Zhang<sup>*</sup>, Yanye Zhang<sup>*</sup>, <strong>Yiqiang Ye<sup>*</sup></strong>, Xiangwen Fan, Haotian Liu, Junjie Liu, Qishun Zhou, Xuan Wang, Haodi Zhang, Zhaohai Bai, Lin Ma.</span>  
  <span style="font-size: 0.87em; color: #c00000;"><strong>Under Review, Nature Communications</strong></span>. Co-first author.
-->

<!-- - <span style="font-size: 0.92em;">**Deep reinforcement learning unlocks sustainable livestock reallocation to cut nitrogen pollution by 70%**</span>  
  <span style="font-size: 0.869em;">Xiangwen Fan<sup>*</sup>, Haodi Zhang<sup>*</sup>, Jianghao Wang<sup>*</sup>, Zhaohai Bai<sup>*</sup>, <strong>Yiqiang Ye</strong>, Kaixin Zhu, Wilfried Winiwarter, Xin Zhang, Jiafa Luo, Maryna Strokal, Gang Wang, Bojin Liu, Chenyu Liu, Yanye Zhang, Yanyu Wang, Lu Zhang, Lin Ma.</span>  
  <span style="font-size: 0.87em; color: #c00000;"><strong>Under Review, Nature Sustainability</strong></span>. First student author.  
  <a href="https://github.com/ResearchGroupHdZhang/Livestocks-Agent"><img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ResearchGroupHdZhang/Livestocks-Agent?style=flat-square&logo=github&logoColor=black&labelColor=white&color=white&label=Stars&cacheSeconds=10" style="border: 1px solid #ccc; border-radius: 4px;"></a> -->

<!--
- <span style="font-size: 0.92em;">**LF-DET: A Synthetic-to-Real Transfer Learning Framework for Lens Flare Detection**</span>  
  <span style="font-size: 0.869em;">Chen-Bin Feng, <strong>Yiqiang Ye</strong>, Yiguo Jiang, Hau-Sing So, Mengzhu Wang, Chi Man Vong.</span>  
  <span style="font-size: 0.87em; color: #c00000;"><strong>Under Review, IJCAI, CCF-A</strong></span>.

- <span style="font-size: 0.92em;">**UNO: Universal Neural Operator for Complex Climate Systems with Spatiotemporal Self-Supervised Learning**</span>  
  <span style="font-size: 0.869em;">Jiahui Jiang<sup>*</sup>, Yichi Wang<sup>*</sup>, Jiawei Wen, <strong>Yiqiang Ye</strong>, Zhaohai Bai, Lin Ma, Xuan Wang, Haodi Zhang.</span>  
  <span style="font-size: 0.87em; color: #c00000;"><strong>Under Review, IJCAI, CCF-A</strong></span>.
-->

<article class="publication-card">
  <div class="publication-meta">
    <span class="publication-venue">SMC-IoT</span>
    <span class="publication-status">Published · 2023</span>
  </div>
  <h3 class="publication-title">Interpretable Pulmonary Disease Diagnosis with Graph Neural Network and Counterfactual Explanations</h3>
  <p class="publication-authors">Jiahong Li, Yiyuan Chen, Yichi Wang, <strong>Yiqiang Ye</strong>, Min Sun, Hao Ren, Weibin Cheng, Haodi Zhang.</p>
</article>

<!--
- <span style="font-size: 0.92em;">**Restructuring China-Brazil agricultural trade to resolve nitrogen pollution and water safety**</span>  
  <span style="font-size: 0.869em;">Gang Wang, Xiangwen Fan, Xun Wei, Jialu Xu, Xi Chen, Ling Liu, <strong>Yiqiang Ye</strong>, Lin Ma, Zhaohai Bai.</span>  
  <span style="font-size: 0.87em; color: #c00000;"><strong>Under Review, Agricultural Systems, CAS Tier 1</strong></span>.
-->

<span class='anchor' id='honors-awards'></span>
# 🏆 Honors & Awards

- **2024–2025**: Outstanding Student Scholarship, Second Prize, Shenzhen University.
- **2023**: Grand Prize Student Scholarship, Shenzhen University.
- **2019–2023**: Outstanding Student Scholarship, Third Prize, Guangdong University of Technology.

<span class='anchor' id='contact'></span>
# 📬 Contact

I am open to research discussions on AI4Science, physics-informed operator learning, constrained reinforcement learning, and knowledge-aware scientific agents.

- Email: [yaniszz085@gmail.com](mailto:yaniszz085@gmail.com)
- CV: [Yiqiang-Ye-CV-EN.pdf]({{ '/files/Yiqiang-Ye-CV-EN.pdf' | relative_url }})

<hr style="margin-top: 3em;">

<div id="footer" style="text-align: center; font-size: 0.9em; color: #666;">
  © 2026 Yiqiang Ye
</div>
