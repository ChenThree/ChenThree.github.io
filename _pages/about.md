---
permalink: /
layout: splash
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

{% include base_path %}

<div class="home">

  <section class="home-intro">
    <div class="home-intro__body">
      <h1 class="home-intro__name">Siang Chen <span style="font-weight:400;color:#6b7280;">陈斯昂</span></h1>
      <p class="home-intro__tagline">Robot Manipulation · Embodied AI · 3D Scene Understanding</p>

      <p>
        I am a Ph.D. graduate of the <a href="http://image.ee.tsinghua.edu.cn/">Visual Computing Laboratory</a>,
        Department of Electronic Engineering, Tsinghua University, advised by Prof. Guijin Wang.
        My research focuses on robot manipulation, embodied AI and 3D scene understanding. I am currently
        an algorithm intern at <strong>Tencent</strong>, working on world models, reinforcement learning
        and game agents.
      </p>

      <div class="home-intro__links">
        <a class="home-link" href="mailto:{{ site.author.email }}"><i class="fas fa-envelope"></i>Email</a>
        <a class="home-link" href="{{ site.author.googlescholar }}"><i class="ai ai-google-scholar"></i>Google Scholar</a>
        <a class="home-link" href="{{ site.author.orcid }}"><i class="ai ai-orcid"></i>ORCID</a>
        <a class="home-link" href="https://github.com/{{ site.author.github }}"><i class="fab fa-github"></i>GitHub</a>
        <a class="home-link" href="{{ base_path }}/cv/"><i class="fas fa-file-lines"></i>CV</a>
      </div>
    </div>

    <div class="home-intro__avatar">
      <img src="{{ base_path }}/images/{{ site.author.avatar }}" alt="{{ site.author.name }}">
    </div>
  </section>

  <section class="home-section">
    <h2 class="home-section__title">News</h2>
    <ul class="home-news">
      <li>
        <span class="home-news__date">2026.11</span>
        <span class="home-news__text">Defended my Ph.D. dissertation, <em>Efficient Robotic Grasping Methods for Complex Scenes</em>.</span>
      </li>
      <li>
        <span class="home-news__date">2026.09</span>
        <span class="home-news__text"><strong>OSR-Grasp</strong> is accepted to <strong>IROS 2026</strong>.</span>
      </li>
      <li>
        <span class="home-news__date">2026.05</span>
        <span class="home-news__text"><strong>VG-Grasp</strong> is accepted to <strong>ISCAS 2026</strong>.</span>
      </li>
      <li>
        <span class="home-news__date">2026.03</span>
        <span class="home-news__text"><strong>MG-Grasp</strong> is released on arXiv.</span>
      </li>
      <li>
        <span class="home-news__date">2026.02</span>
        <span class="home-news__text"><strong>WaterSplat-SLAM</strong> is accepted to <strong>IEEE RA-L</strong>.</span>
      </li>
      <li>
        <span class="home-news__date">2025.09</span>
        <span class="home-news__text"><strong>Rainbow Delay Compensation</strong> is accepted to <strong>NeurIPS 2025</strong>.</span>
      </li>
      <li>
        <span class="home-news__date">2025.08</span>
        <span class="home-news__text"><strong>APeG</strong> is accepted to <strong>IEEE RA-L</strong>.</span>
      </li>
      <li>
        <span class="home-news__date">2025.06</span>
        <span class="home-news__text">Two papers on region-centric grasp detection and visual object navigation are accepted to <strong>IROS 2025</strong>.</span>
      </li>
      <li>
        <span class="home-news__date">2025.01</span>
        <span class="home-news__text"><strong>E3GNet</strong> is accepted to <strong>ISCAS 2025</strong>.</span>
      </li>
      <li>
        <span class="home-news__date">2024.09</span>
        <span class="home-news__text"><strong>RNGNet</strong> is accepted to <strong>CoRL 2024</strong>.</span>
      </li>
    </ul>
  </section>

  <section class="home-section">
    <h2 class="home-section__title">Research</h2>

    <div class="home-topic">
      <div class="home-topic__head">
        <span class="home-topic__index">01</span>
        <h3 class="home-topic__name">Efficient 6-DoF Grasp Detection</h3>
      </div>
      <p class="home-topic__desc">
        Grasp detection for cluttered scenes, from heatmap-guided global-to-local search to edge deployment.
      </p>

      <article class="home-pub">
        <span class="home-pub__venue">RA-L 2023</span>
        <h4 class="home-pub__title">Efficient Heatmap-Guided 6-DoF Grasp Detection in Cluttered Scenes</h4>
        <p class="home-pub__authors"><strong>Siang Chen</strong><sup>*</sup>, Wei Tang<sup>*</sup>, Pengwei Xie, Wenming Yang, Guijin Wang</p>
        <p class="home-pub__note">Heatmap-guided grasp detection that concentrates computation on a few graspable regions.</p>
        <div class="home-pub__links">
          <a href="https://ieeexplore.ieee.org/abstract/document/10168242">Paper</a>
          <a href="https://github.com/THU-VCLab/HGGD">Code</a>
          <a href="https://www.youtube.com/watch?v=V8gG1eHbrsU">Video</a>
        </div>
      </article>

      <article class="home-pub">
        <span class="home-pub__venue">IROS 2025</span>
        <h4 class="home-pub__title">Region-Centric 6-DoF Grasp Detection: A Data-Efficient Solution for Cluttered Scenes</h4>
        <p class="home-pub__authors"><strong>Siang Chen</strong>, Wei Tang, Pengwei Xie, Dingchang Hu, Wenming Yang, Guijin Wang</p>
        <p class="home-pub__note">Region-centric grasp detection that stays data-efficient in cluttered scenes.</p>
        <div class="home-pub__links">
          <a href="https://doi.org/10.1109/IROS60139.2025.11247295">Paper</a>
          <a href="https://www.youtube.com/watch?v=M17wfPsagN8">Video</a>
        </div>
      </article>

      <article class="home-pub">
        <span class="home-pub__venue">ISCAS 2025</span>
        <h4 class="home-pub__title">Efficient End-to-End 6-DoF Grasp Detection Framework for Edge Devices with Hierarchical Heatmaps and Feature Propagation</h4>
        <p class="home-pub__authors">Kaiqin Yang, Yixiang Dai, Guijin Wang, <strong>Siang Chen</strong><sup>&dagger;</sup></p>
        <p class="home-pub__note">An end-to-end 6-DoF grasp detection framework for edge devices.</p>
        <div class="home-pub__links">
          <a href="https://arxiv.org/abs/2410.22980">Paper</a>
        </div>
      </article>
    </div>

    <div class="home-topic">
      <div class="home-topic__head">
        <span class="home-topic__index">02</span>
        <h3 class="home-topic__name">Generalizable Grasp Representation</h3>
      </div>
      <p class="home-topic__desc">
        Grasp representations that transfer across cameras, grippers, tasks and robot platforms.
      </p>

      <article class="home-pub">
        <span class="home-pub__venue">CoRL 2024</span>
        <h4 class="home-pub__title">Region-aware Grasp Framework with Normalized Grasp Space for Efficient 6-DoF Grasping</h4>
        <p class="home-pub__authors"><strong>Siang Chen</strong><sup>*</sup>, Pengwei Xie<sup>*</sup>, Wei Tang, Dingchang Hu, Yixiang Dai, Guijin Wang</p>
        <p class="home-pub__note">A normalized grasp space that generalizes across cameras, grippers and platforms.</p>
        <div class="home-pub__links">
          <a href="https://arxiv.org/abs/2406.01767">Paper</a>
          <a href="https://github.com/THU-VCLab/RegionNormalizedGrasp">Code</a>
          <a href="https://www.youtube.com/watch?v=RyozevPocX4">Video</a>
        </div>
      </article>

      <article class="home-pub">
        <span class="home-pub__venue">Pattern Recognition 2026</span>
        <h4 class="home-pub__title">Rethinking 6-DoF Grasp Detection: A Flexible Framework for High-Quality Grasping</h4>
        <p class="home-pub__authors">Pengwei Xie<sup>*</sup>, <strong>Siang Chen</strong><sup>*</sup>, Wei Tang<sup>*</sup>, Kaiqin Yang, Guijin Wang</p>
        <p class="home-pub__note">A flexible framework for both scene-level and target-oriented grasping.</p>
        <div class="home-pub__links">
          <a href="https://www.sciencedirect.com/science/article/pii/S0031320325007484">Paper</a>
          <a href="https://github.com/THU-VCLab/FlexLoG">Code</a>
          <a href="https://www.youtube.com/watch?v=9g1K2-C8koc">Video</a>
        </div>
      </article>

      <article class="home-pub">
        <span class="home-pub__venue">ISCAS 2026</span>
        <h4 class="home-pub__title">Visual Geometric 6-DoF Grasping: A Multi-View Framework with Sparse RGB Observations</h4>
        <p class="home-pub__authors">Yixiang Dai, Kaiqin Yang, Haoran Zhu, Ruiyang Li, Yongjiang Zhao, Xiaobing Feng, Huimin Ma, <strong>Siang Chen</strong><sup>&dagger;</sup>, Guijin Wang</p>
        <p class="home-pub__note">Depth-free 6-DoF grasping from sparse RGB observations.</p>
        <div class="home-pub__links">
          <a href="https://doi.org/10.1109/ISCAS66217.2026.11562096">Paper</a>
        </div>
      </article>
    </div>

    <div class="home-topic">
      <div class="home-topic__head">
        <span class="home-topic__index">03</span>
        <h3 class="home-topic__name">Policy Learning and Dynamic Grasping</h3>
      </div>
      <p class="home-topic__desc">
        Reinforcement learning for manipulation: from articulated objects and dynamic grasping to language-guided policies.
      </p>

      <article class="home-pub">
        <span class="home-pub__venue">RA-L 2023</span>
        <h4 class="home-pub__title">Part-Guided 3D RL for Sim2Real Articulated Object Manipulation</h4>
        <p class="home-pub__authors">Pengwei Xie<sup>*</sup>, Rui Chen<sup>*</sup>, <strong>Siang Chen</strong><sup>*</sup>, Yuzhe Qin, Fanbo Xiang, Tianyu Sun, Jing Xu, Guijin Wang, Hao Su</p>
        <p class="home-pub__note">Part-guided 3D reinforcement learning for articulated object manipulation.</p>
        <div class="home-pub__links">
          <a href="https://ieeexplore.ieee.org/abstract/document/10242361">Paper</a>
          <a href="https://github.com/THU-VCLab/Part-Guided-3D-RL-for-Sim2Real-Articulated-Object-Manipulation">Code</a>
          <a href="https://www.youtube.com/watch?v=b8KvOjlGNJs">Video</a>
        </div>
      </article>

      <article class="home-pub">
        <span class="home-pub__venue">RA-L 2025</span>
        <h4 class="home-pub__title">GAP-RL: Grasps as Points for RL Towards Dynamic Object Grasping</h4>
        <p class="home-pub__authors">Pengwei Xie<sup>*</sup>, <strong>Siang Chen</strong><sup>*</sup>, Qianrun Chen, Wei Tang, Dingchang Hu, Yixiang Dai, Rui Chen, Guijin Wang</p>
        <p class="home-pub__note">Reinforcement learning over grasp candidates for dynamic object grasping.</p>
        <div class="home-pub__links">
          <a href="https://arxiv.org/abs/2410.03509">Paper</a>
          <a href="https://github.com/THU-VCLab/GAP-RL">Code</a>
        </div>
      </article>

      <article class="home-pub">
        <span class="home-pub__venue">RA-L 2025</span>
        <h4 class="home-pub__title">Active-Perceptive Language-Oriented Grasp Policy for Heavily Cluttered Scenes</h4>
        <p class="home-pub__authors">Yixiang Dai, <strong>Siang Chen</strong><sup>*</sup>, Kaiqin Yang, Dingchang Hu, Pengwei Xie, Guosheng Li, Yuan Shen, Guijin Wang</p>
        <p class="home-pub__note">Language-oriented grasping with active perception in heavily cluttered scenes.</p>
        <div class="home-pub__links">
          <a href="https://doi.org/10.1109/LRA.2025.3604750">Paper</a>
          <a href="https://www.youtube.com/watch?v=r4whdh9Q_5w">Video</a>
        </div>
      </article>

      <article class="home-pub">
        <span class="home-pub__venue">NeurIPS 2025</span>
        <h4 class="home-pub__title">Rainbow Delay Compensation: A Multi-Agent Reinforcement Learning Framework for Mitigating Observation Delays</h4>
        <p class="home-pub__authors">Songchen Fu<sup>*</sup>, <strong>Siang Chen</strong><sup>*</sup>, Shaojing Zhao, Letian Bai, Hong Liang, Ta Li, Yonghong Yan</p>
        <p class="home-pub__note">A multi-agent RL framework for mitigating delayed observations.</p>
        <div class="home-pub__links">
          <a href="https://arxiv.org/abs/2505.03586">Paper</a>
        </div>
      </article>
    </div>

    <p class="home-pub-legend"><sup>*</sup> Equal contribution. <sup>&dagger;</sup> Corresponding author.</p>

    <p class="home-footnote">
      For the full list of publications, see <a href="{{ base_path }}/publications/">Publications</a>
      or <a href="{{ site.author.googlescholar }}">Google Scholar</a>.
    </p>
  </section>

  <section class="home-section">
    <h2 class="home-section__title">Education</h2>
    <ul class="home-timeline">
      <li class="home-timeline__item">
        <span class="home-timeline__period">2021.09 – 2026.11</span>
        <span class="home-timeline__main">
          <span class="home-timeline__org">Tsinghua University</span><br>
          <span class="home-timeline__role">Ph.D. in Information and Communication Engineering · Advisor: Prof. Guijin Wang</span>
        </span>
      </li>
      <li class="home-timeline__item">
        <span class="home-timeline__period">2024 – 2025</span>
        <span class="home-timeline__main">
          <span class="home-timeline__org">National University of Singapore</span><br>
          <span class="home-timeline__role">Visiting Ph.D. Student in Robotics · China Scholarship Council (CSC) visiting program</span>
        </span>
      </li>
      <li class="home-timeline__item">
        <span class="home-timeline__period">2017.09 – 2021.07</span>
        <span class="home-timeline__main">
          <span class="home-timeline__org">Tsinghua University</span><br>
          <span class="home-timeline__role">B.Eng. in Electronic Engineering</span>
        </span>
      </li>
    </ul>
  </section>

  <section class="home-section">
    <h2 class="home-section__title">Experience</h2>
    <ul class="home-timeline">
      <li class="home-timeline__item">
        <span class="home-timeline__period">2026.04 – Present</span>
        <span class="home-timeline__main">
          <span class="home-timeline__org">Tencent</span><br>
          <span class="home-timeline__role">Algorithm Intern · GameAgent research and development</span>
        </span>
      </li>
      <li class="home-timeline__item">
        <span class="home-timeline__period">2025.11 – 2026.03</span>
        <span class="home-timeline__main">
          <span class="home-timeline__org">JD.com</span><br>
          <span class="home-timeline__role">Algorithm Intern · Embodied algorithm and large model development</span>
        </span>
      </li>
      <li class="home-timeline__item">
        <span class="home-timeline__period">2023.03 – 2024.03</span>
        <span class="home-timeline__main">
          <span class="home-timeline__org">Shanghai AI Laboratory</span><br>
          <span class="home-timeline__role">Algorithm Intern · Embodied algorithm development and research</span>
        </span>
      </li>
      <li class="home-timeline__item">
        <span class="home-timeline__period">2020.07 – 2021.02</span>
        <span class="home-timeline__main">
          <span class="home-timeline__org">SenseTime</span><br>
          <span class="home-timeline__role">Algorithm Intern · Deep learning framework development (OpenMMLab)</span>
        </span>
      </li>
    </ul>
  </section>

  <section class="home-section">
    <h2 class="home-section__title">Services</h2>
    <p>Reviewer for IEEE T-MECH, IEEE TCSVT, IEEE RA-L, IEEE RAS, ICRA, IROS, AAAI, SMCA and Neurocomputing.</p>
  </section>

</div>
