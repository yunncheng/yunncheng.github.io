---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am currently a Ph.D. student at the College of Future Information Technology, Fudan University, under the supervision of Professor [Xiaodong Gu](https://scholar.google.no/citations?user=-CsNYlkAAAAJ&hl=zh-CN&oi=ao). I earned my Bachelor's degree from the same institution in 2023.

My current research focuses on large language model (LLM) post-training and recursive self-improvement (RSI). My research also includes vision-language models (VLMs), with an emphasis on transfer learning, few-shot learning, and domain generalization, as well as AI-generated image detection, text-to-image generation, and game agents.

I currently work with the inclusionAI team at Ant Group's AGI Center, where I focus on data RSI and RL for long-horizon coding agents.

# 🔥 News
- *2026.11*: &nbsp;📰 [ReMoT](https://arxiv.org/html/2611.34719v1), our work on AI-generated image detection with a frozen visual backbone, is available on arXiv.
- *2026.08*: &nbsp;📰 [GameWAM](https://arxiv.org/abs/2608.26200v1) is available on arXiv (**arXiv 2026**). The first world-action model for native closed-loop gameplay and GUI control.
- *2026.05*: &nbsp;🎉 [OmniAID](https://arxiv.org/abs/2511.08423) was accepted by **ICML 2026**!
- *2025.12*: &nbsp;🎉 [MMRL++](https://arxiv.org/abs/2505.10088) was accepted by **IJCV 2026**!
- *2025.02*: &nbsp;🎉 [MMRL](https://arxiv.org/abs/2503.08497) was accepted by **CVPR 2025**!
- *2024.03*: &nbsp;🎉 [JoAPR](https://openaccess.thecvf.com/content/CVPR2024/papers/Guo_JoAPR_Cleaning_the_Lens_of_Prompt_Learning_for_Vision-Language_Models_CVPR_2024_paper.pdf) was accepted by **CVPR 2024**!

# 📝 Publications

## Game Agents & World Action Models (WAMs)

<div class='paper-box'><div class='paper-box-image'><div class="paper-box-media"><div class="badge">arXiv 2026</div>
<video class="paper-box-video" width="400" height="225" autoplay muted loop playsinline controls preload="metadata" poster="{{ '/images/paper/GameWAM-poster.jpg' | relative_url }}" aria-label="GameWAM gameplay and native-action control demonstration">
  <source src="{{ '/assets/videos/gamewam-demo.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support embedded video. <a href="https://yunncheng.github.io/GameWAM/">View the GameWAM project page.</a>
</video>
</div></div>
<div class='paper-box-text' markdown="1">

[**GameWAM: A World Action Model for Video Games**](https://arxiv.org/abs/2608.26200v1)

**Yuncheng Guo**, Zhanqiu Zhang, Yiwen Guo, Weijia Li

[【**Project**】](https://yunncheng.github.io/GameWAM/) [【**Paper**】](https://arxiv.org/abs/2608.26200v1) [【**Code**】](https://github.com/yunncheng/GameWAM)

</div>
</div>

## AI-Generated Image Detection

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src="{{ '/images/paper/ReMoT.png' | relative_url }}" alt="ReMoT framework for reading features from aligned RGB and wavelet views" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Reading, Not Adapting: Unlocking Frozen Visual Knowledge for AI-Generated Image Detection**](https://arxiv.org/html/2611.34719v1)

**Yuncheng Guo**, Ying Dong, Xiaodong Gu

[【**Paper**】](https://arxiv.org/abs/2611.34719) [【**Code**】](https://github.com/yunncheng/ReMoT)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='images/paper/OmniAID.png' alt="OmniAID framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**OmniAID: Decoupling Semantic and Artifacts for Universal AI-Generated Image Detection in the Wild**](https://arxiv.org/abs/2511.08423)

**Yuncheng Guo**, Junyan Ye, Chenjue Zhang, Hengrui Kang, Haohuan Fu, Conghui He, Weijia Li

[【**Project**】](https://yunncheng.github.io/OmniAID/) [【**Demo**】](https://huggingface.co/spaces/Yunncheng/OmniAID-Demo) [【**Paper**】](https://arxiv.org/abs/2511.08423) [【**Code**】](https://github.com/yunncheng/OmniAID)

</div>
</div>

## Vision-Language Models (VLMs)

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IJCV 2026</div><img src='images/paper/MMRLpp.png' alt="MMRL++ framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**MMRL++: Parameter-Efficient and Interaction-Aware Representation Learning for Vision-Language Models**](https://arxiv.org/abs/2505.10088)

**Yuncheng Guo**, Xiaodong Gu

[【**Paper**】](https://arxiv.org/abs/2505.10088) [【**Code**】](https://github.com/yunncheng/MMRL)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2025</div><img src='images/paper/MMRL.png' alt="MMRL framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**MMRL: Multi-Modal Representation Learning for Vision-Language Models**](https://arxiv.org/abs/2503.08497)

**Yuncheng Guo**, Xiaodong Gu

[【**Paper**】](https://arxiv.org/abs/2503.08497) [【**Code**】](https://github.com/yunncheng/MMRL)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2024</div><img src='images/paper/JoAPR.png' alt="JoAPR framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**JoAPR: Cleaning the Lens of Prompt Learning for Vision-Language Models**](https://openaccess.thecvf.com/content/CVPR2024/papers/Guo_JoAPR_Cleaning_the_Lens_of_Prompt_Learning_for_Vision-Language_Models_CVPR_2024_paper.pdf)

**Yuncheng Guo**, Xiaodong Gu

[【**Paper**】](https://openaccess.thecvf.com/content/CVPR2024/papers/Guo_JoAPR_Cleaning_the_Lens_of_Prompt_Learning_for_Vision-Language_Models_CVPR_2024_paper.pdf) [【**Code**】](https://github.com/yunncheng/JoAPR)

</div>
</div>

# 💻 Internships
- *2026.11 - present*, **Foundation Model Research Intern**, inclusionAI, AGI Center, Ant Group.
- *2026.03 - 2026.10*, **Research Intern (Qingyun Program)**, Lightspeed Studios, Tencent.
- *2025.07 - 2026.02*, **Multimodal Algorithm Intern**, OpenDataLab, Shanghai AI Lab.
- *2024.03 - 2024.06*, **LLM Application Algorithm Intern**, Feishu, Bytedance.

# 🎖 Honors and Awards
- *2025-2026*, National Scholarship, Fudan University Opple Lighting Scholarship
- *2024-2025*, Fudan University Yang Longhu & Li Shaosi Scholarship, Fudan University Xiaomi Scholarship
- *2023-2024*, Fudan University Chen Xiaoming & He Peixin Scholarship
- *2019-2023*, Shanghai Outstanding Graduate, Fudan University Outstanding Student, National Endeavor Scholarship

# 📖 Educations
- *2023.09 - present*, Ph.D. in Electronic Science and Technology, College of Future Information Technology, Fudan University
- *2019.09 - 2023.06*, B.S. in Electronic Information Science and Technology, School of Information Science and Technology, Fudan University