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

👋Hi there! I am currently a first-year PhD student advised by [Prof. Dr. Heng Fan](https://hengfan2010.github.io/) and co-advised by [Prof. Dr. Yunhe Feng](https://yunhefeng.me/) in the [Department of Computer Science and Engineering](https://engineering.unt.edu/cse/) at the [University of North Texas](https://www.unt.edu/index.html) (UNT), Denton, TX. 

Prior to this, I was a member of [IDKE](http://faculty.neu.edu.cn/zhangfu/zh_CN/more/133536/jsjjgd/) Lab and received my master's degree from [Northeastern University (CN)](https://www.neu.edu.cn/) in 2025, under the supervision of [Prof. Dr. Jingwei Cheng](https://scholar.google.com/citations?user=GrE0Q8gAAAAJ&hl=en), [Prof. Dr. Fu Zhang](https://scholar.google.com/citations?user=nYnHOqoAAAAJ), and [Prof. Dr. Qiang Tong](http://faculty.neu.edu.cn/tongq/zh_CN/index.htm). My three years there were filled with systematic research training and wonderful memories, which became one of the key reasons I aspired to become a researcher.

<!-- Multimodal Learning, Spatial Intelligence, Robotics, AI4Medicine, Knowledge Graph

Multimodal Understanding and Reasoning in Complex Visual Scenarios, Large Vision-Language Models (LVLMs), data-driven strategies, Representation Learning, Semantic Modeling, retrieval and ranking

Active Visual Understanding and Utilization, Robust Visual Information Filtering, Efficient Multimodal Learning and Reasoning -->

<!-- My research interests lie in **Multimodal Understanding and Reasoning in Complex Visual Scenarios**. I am dedicated to enhancing the fundamental capabilities of **Large Vision-Language Models (LVLMs)** through data-driven strategies, enabling them to actively perceive and comprehend multimodal information in open-world environments, while supporting robust knowledge integration, reasoning, and decision-making. I am particularly passionate about **Representation Learning** and **Semantic Modeling** across natural and structured data, including images, language, and knowledge. My goal is to advance LVLMs toward more general, reliable, and reasoning-intensive multimodal intelligence. Therefore, I focus on two complementary research directions in retrieval and ranking:

(1) **Multimodal In-Context Learning** @ Multimodal Learning

(2) **Multimodal Entity Alignment** @ Multimodal Knowledge Graphs

Across these, I am particularly interested in the following research problems:

(1) Active Visual Understanding and Utilization

(2) Robust Visual Information Filtering

(3) Efficient Multimodal Learning and Reasoning

Building upon this, I aim to extend my research to real-world applications in **Medicine** and **Robotics**, fostering trustworthy medical AI and embodied AI that enable more natural, reliable, and human-centered human–computer interaction. -->



<!-- My research interest includes neural machine translation and computer vision. I have published more than 100 papers at the top international AI conferences with total google scholar citations 260000+ (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=C6zKhQwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->

<span style="font-weight:bold; color: #9900cc;">
		If you are interested in my field of work, any form of collaboration and communication is welcome. Please feel free to contact me!
</span>


# 🔥 News
- *Jun. 2026*: &nbsp;🎉🎉 One paper is accepted at MICCAI 2026!
- *Jun. 2026*: &nbsp;🚀🚀 Starting my PhD Journey.	
- *Sep. 2025*: &nbsp;⚙️⚙️ My academic homepage has been launched. 

# 📝 Publications (<sup>†</sup>Equal contribution, <sup>*</sup>Corresponding author)
{: #publications }

<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2016</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Deep Residual Learning for Image Recognition](https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf)

**Kaiming He**, Xiangyu Zhang, Shaoqing Ren, Jian Sun

[**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
</div>
</div>

- [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020** -->

## Multimodal Retrieval & Ranking
---
**Knowing When to Trust Images: Reliability-Aware Multi-modal Entity Alignment**  
**Chenxiao Li**, Yunhe Feng, Dongfang Liu, Dong Nie, Yan Huang, and Heng Fan<sup>\*</sup>  
🎓 In: ***arXiv*** | 📄 [Paper](https://arxiv.org/pdf/2609.23267)

**Breaking the Noise Barrier: LLM-Guided Semantic Filtering and Enhancement for Multi-modal Entity Alignment**  
Chenglong Lu<sup>†</sup>, **Chenxiao Li**<sup>†</sup>, Jingwei Cheng<sup>\*</sup>, Yongquan Ji, Guoqing Chen, and Fu Zhang  
🎓 In: ***EMNLP 2025 Main*** | 📄 [Paper](https://aclanthology.org/2025.emnlp-main.1684.pdf)

**Probing Relative Interaction and Dynamic Calibration in Multi-modal Entity Alignment**  
**Chenxiao Li**, Jingwei Cheng<sup>\*</sup>, Qiang Tong, Fu Zhang, and Cairui Wang  
🎓 In:***ACL 2025 Main*** | 📄 [Paper](https://aclanthology.org/2025.acl-long.1384.pdf)

**Exploring the Impacts of Feature Fusion Strategy in Multi-modal Entity Alignment**  
**Chenxiao Li**, Jingwei Cheng<sup>\*</sup>, Qiang Tong, and Fu Zhang  
🎓 In: ***COLING 2025*** | 📄 [Paper](https://aclanthology.org/2025.coling-main.522.pdf)

## Visual Tracking
---
**LoopTrack: A Simple Baseline for Parameter-Efficient Transformer Tracking**  
Liang Peng<sup>†</sup>, **Chenxiao Li**<sup>†</sup>,Libo Zhang, Xingping Dong<sup>\*</sup>, and Heng Fan<sup>\*</sup>  
🎓 In: ***arXiv*** | 📄 [Paper](https://arxiv.org/pdf/2609.33306v1)

## Medical Imaging AI
---
**PCRP: Progressive Coarse-to-Fine Refinement for Pathology Grounding**  
Liang Peng<sup>†</sup>, **Chenxiao Li**<sup>†</sup>,Shaohua Dong, Bohan Tan, Zhipeng Zhang, and Xingping Dong<sup>\*</sup>  
🎓 In: ***MICCAI 2026*** | 📄 [Paper](https://papers.miccai.org/miccai-2026/paper/4084_paper.pdf)

# 🤓 Academic Services
{: #academic-services }

**Reviewer for:** NAACL 2027, ICLR 2027, IAB @ NeurIPS 2026 Workshop, EMNLP 2026

# 🏅 Selected Awards
{: #selected-awards }

- Outstanding Graduate of Liaoning Province, Department of Education of Liaoning Province, 2022, 2025
- First-Class Academic Scholarship (Ranked 1st), NEU, 2022, 2023, 2024
- National Scholarship (Graduate), Ministry of Education, 2024
- Class Leader of the Outstanding Graduate Class, NEU, 2023, 2024
- Outstanding Graduate Student, NEU, 2023, 2024
- Huawei Scholarship, Huawei Technologies Co., Ltd, 2023
- Future Technology-Taihu Scholarship, NEU & Wuxi Science and Technology Bureau, 2023

# 🎨 Misc
{: #misc }

Beyond my academic pursuits, I find joy in running🏃, playing badminton🏸, exploring new places🏞️ and experimenting in the kitchen🍳.

##### Links: [LeetCode](https://leetcode.cn/) | [Carl](https://programmercarl.com/) | [Overleaf](https://overleaf.com/) | [OpenReview](https://openreview.net/) | [CCFDDL](https://ccfddl.top/) | [CSRankings](https://csrankings.org/#/index?all&us) | [Gmail](https://mail.google.com/) | [Outlook](https://outlook.cloud.microsoft/) | [myUNT](https://my.unt.edu/) | [UNT System](https://myhr.unt.edu/) | [CANVAS](https://unt.instructure.com/)
