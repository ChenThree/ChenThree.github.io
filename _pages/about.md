---
permalink: /
layout: splash
title: "Siang Chen"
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
        Department of Electronic Engineering, Tsinghua University, where I was advised by Prof. Guijin Wang.
        I received my B.Eng. degree from the same department in 2021.
      </p>

      <p>
        My research centers on <strong>robot manipulation</strong> and <strong>embodied AI</strong>, with a focus on
        efficient and generalizable 6-DoF grasping in complex scenes. My dissertation,
        <em>Efficient Robotic Grasping Methods for Complex Scenes</em>, builds a unified pipeline from perception
        to decision making: 2D heatmaps for efficient static grasping, a 3D normalized local region representation
        that generalizes across cameras, grippers and platforms, and a 4D spatio-temporal grasp field for
        closed-loop dynamic grasping.
      </p>

      <p>
        I will join <strong>Tencent</strong> to work on world models, reinforcement learning and game agents.
        Feel free to reach out for collaboration.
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
        <span class="home-news__date">2025.12</span>
        <span class="home-news__text"><strong>Rainbow Delay Compensation</strong> is accepted to <strong>NeurIPS 2025</strong>.</span>
      </li>
      <li>
        <span class="home-news__date">2025.09</span>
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
        Moving global scene understanding into image space with grasp localization heatmaps, so that
        computation concentrates on a few high-response regions. 5.9 ms per frame on an RTX 3090, and
        deployable on edge platforms.
      </p>

      <article class="home-pub">
        <div class="home-pub__media">
          <img src="{{ base_path }}/images/real-clear.jpg" alt="Real-robot clutter clearing sequence">
        </div>
        <div class="home-pub__body">
          <span class="home-pub__venue">RA-L 2023</span>
          <h4 class="home-pub__title">Efficient Heatmap-Guided 6-DoF Grasp Detection in Cluttered Scenes</h4>
          <p class="home-pub__authors"><strong>Siang Chen</strong>, Wei Tang, Pengwei Xie, Wenming Yang, Guijin Wang</p>
          <p class="home-pub__note">5.9 ms per frame on an RTX 3090; 94.1% grasp success and 100% scene completion in real-robot clutter clearing.</p>
          <div class="home-pub__links">
            <a href="https://ieeexplore.ieee.org/abstract/document/10168242">Paper</a>
            <a href="https://github.com/THU-VCLab/HGGD">Code</a>
            <a href="https://www.youtube.com/watch?v=V8gG1eHbrsU">Video</a>
          </div>
        </div>
      </article>

      <article class="home-pub">
        <div class="home-pub__media">
          <img src="{{ base_path }}/images/hggd.jpg" alt="E3GNet hierarchical heatmap framework">
        </div>
        <div class="home-pub__body">
          <span class="home-pub__venue">ISCAS 2025</span>
          <h4 class="home-pub__title">Efficient End-to-End 6-DoF Grasp Detection Framework for Edge Devices with Hierarchical Heatmaps and Feature Propagation</h4>
          <p class="home-pub__authors">Kaiqin Yang, Yixiang Dai, Guijin Wang, <strong>Siang Chen</strong></p>
          <p class="home-pub__note">Corresponding author. Real-time 6-DoF grasp detection on edge devices.</p>
          <div class="home-pub__links">
            <a href="https://arxiv.org/abs/2410.22980">Paper</a>
          </div>
        </div>
      </article>

      <article class="home-pub">
        <div class="home-pub__media">
          <img src="{{ base_path }}/images/cross-camera.jpg" alt="Cross-camera grasp detection comparison">
        </div>
        <div class="home-pub__body">
          <span class="home-pub__venue">IROS 2025</span>
          <h4 class="home-pub__title">Region-Centric 6-DoF Grasp Detection: A Data-Efficient Solution for Cluttered Scenes</h4>
          <p class="home-pub__authors"><strong>Siang Chen</strong>, Wei Tang, Pengwei Xie, Dingchang Hu, Wenming Yang, Guijin Wang</p>
          <p class="home-pub__note">Remains accurate when trained on a fraction of the data, and transfers across cameras without fine-tuning.</p>
          <div class="home-pub__links">
            <a href="https://www.youtube.com/watch?v=M17wfPsagN8">Video</a>
          </div>
        </div>
      </article>
    </div>

    <div class="home-topic">
      <div class="home-topic__head">
        <span class="home-topic__index">02</span>
        <h3 class="home-topic__name">Generalizable Grasp Representation</h3>
      </div>
      <p class="home-topic__desc">
        A normalized grasp space built on the physical gripper scale decouples local observations from camera
        intrinsics and gripper dimensions at the representation level, so one set of weights transfers across
        cameras, grippers and robot platforms without fine-tuning.
      </p>

      <article class="home-pub">
        <div class="home-pub__media">
          <img src="{{ base_path }}/images/rngnet.jpg" alt="Normalized grasp space">
        </div>
        <div class="home-pub__body">
          <span class="home-pub__venue">CoRL 2024</span>
          <h4 class="home-pub__title">Region-aware Grasp Framework with Normalized Grasp Space for Efficient 6-DoF Grasping</h4>
          <p class="home-pub__authors"><strong>Siang Chen</strong>, Pengwei Xie, Wei Tang, Dingchang Hu, Yixiang Dai, Guijin Wang</p>
          <p class="home-pub__note">Best scene-level accuracy on GraspNet-1Billion under both cameras, at about 50 FPS.</p>
          <div class="home-pub__links">
            <a href="https://arxiv.org/abs/2406.01767">Paper</a>
            <a href="https://github.com/THU-VCLab/RegionNormalizedGrasp">Code</a>
            <a href="https://www.youtube.com/watch?v=RyozevPocX4">Video</a>
          </div>
        </div>
      </article>

      <article class="home-pub">
        <div class="home-pub__media">
          <img src="{{ base_path }}/images/target-oriented.jpg" alt="Target-oriented grasping comparison">
        </div>
        <div class="home-pub__body">
          <span class="home-pub__venue">Pattern Recognition 2026</span>
          <h4 class="home-pub__title">Rethinking 6-DoF Grasp Detection: A Flexible Framework for High-Quality Grasping</h4>
          <p class="home-pub__authors">Pengwei Xie, <strong>Siang Chen</strong>, Wei Tang, Kaiqin Yang, Guijin Wang</p>
          <p class="home-pub__note">Co-first author, project leader.</p>
          <div class="home-pub__links">
            <a href="https://www.sciencedirect.com/science/article/pii/S0031320325007484">Paper</a>
            <a href="https://github.com/THU-VCLab/FlexLoG">Code</a>
            <a href="https://www.youtube.com/watch?v=9g1K2-C8koc">Video</a>
          </div>
        </div>
      </article>

      <article class="home-pub">
        <div class="home-pub__body">
          <span class="home-pub__venue">ECCVW 2024</span>
          <h4 class="home-pub__title">Target-Oriented Object Grasping via Multimodal Human Guidance</h4>
          <p class="home-pub__authors">Pengwei Xie, <strong>Siang Chen</strong>, Dingchang Hu, Yixiang Dai, Kaiqin Yang, Guijin Wang</p>
          <p class="home-pub__note">Project leader.</p>
          <div class="home-pub__links">
            <a href="https://arxiv.org/abs/2408.11138">Paper</a>
          </div>
        </div>
      </article>
    </div>

    <div class="home-topic">
      <div class="home-topic__head">
        <span class="home-topic__index">03</span>
        <h3 class="home-topic__name">Dynamic Grasping and Closed-Loop Policy</h3>
      </div>
      <p class="home-topic__desc">
        Extending executable grasp candidates to the temporal dimension: a flexible grasp probe with
        rotation-equivariant encoding for pose robustness, and a 4D spatio-temporal grasp tube that associates
        candidates across frames for stable closed-loop decisions.
      </p>

      <article class="home-pub">
        <div class="home-pub__media">
          <img src="{{ base_path }}/images/real-dynamic.jpg" alt="Real-robot dynamic grasping">
        </div>
        <div class="home-pub__body">
          <span class="home-pub__venue">RA-L 2025</span>
          <h4 class="home-pub__title">GAP-RL: Grasps as Points for RL Towards Dynamic Object Grasping</h4>
          <p class="home-pub__authors">Pengwei Xie, <strong>Siang Chen</strong>, Qianrun Chen, Wei Tang, Dingchang Hu, Yixiang Dai, Rui Chen, Guijin Wang</p>
          <p class="home-pub__note">Co-first author, project leader.</p>
          <div class="home-pub__links">
            <a href="http://arxiv.org/abs/2410.03509">Paper</a>
            <a href="https://github.com/THU-VCLab/GAP-RL">Code</a>
          </div>
        </div>
      </article>

      <article class="home-pub">
        <div class="home-pub__body">
          <span class="home-pub__venue">RA-L 2023</span>
          <h4 class="home-pub__title">Part-Guided 3D RL for Sim2Real Articulated Object Manipulation</h4>
          <p class="home-pub__authors">Pengwei Xie, Rui Chen, <strong>Siang Chen</strong>, Yuzhe Qin, Fanbo Xiang, Tianyu Sun, Jing Xu, Guijin Wang, Hao Su</p>
          <p class="home-pub__note">Co-first author.</p>
          <div class="home-pub__links">
            <a href="https://ieeexplore.ieee.org/abstract/document/10242361">Paper</a>
            <a href="https://github.com/THU-VCLab/Part-Guided-3D-RL-for-Sim2Real-Articulated-Object-Manipulation">Code</a>
            <a href="https://www.youtube.com/watch?v=b8KvOjlGNJs">Video</a>
          </div>
        </div>
      </article>
    </div>

    <div class="home-topic">
      <div class="home-topic__head">
        <span class="home-topic__index">04</span>
        <h3 class="home-topic__name">Language-Guided and Multi-View Grasping</h3>
      </div>
      <p class="home-topic__desc">
        Active perception and language conditioning for heavily cluttered scenes, and depth-free grasping from
        sparse RGB observations.
      </p>

      <article class="home-pub">
        <div class="home-pub__body">
          <span class="home-pub__venue">RA-L 2025</span>
          <h4 class="home-pub__title">Active-Perceptive Language-Oriented Grasp Policy for Heavily Cluttered Scenes</h4>
          <p class="home-pub__authors">Yixiang Dai, <strong>Siang Chen</strong>, Kaiqin Yang, Dingchang Hu, Pengwei Xie, Guosheng Li, Yuan Shen, Guijin Wang</p>
          <p class="home-pub__note">Co-first author, project leader.</p>
          <div class="home-pub__links">
            <a href="https://doi.org/10.1109/LRA.2025.3604750">Paper</a>
            <a href="https://www.youtube.com/watch?v=r4whdh9Q_5w">Video</a>
          </div>
        </div>
      </article>

      <article class="home-pub">
        <div class="home-pub__body">
          <span class="home-pub__venue">ISCAS 2026</span>
          <h4 class="home-pub__title">Visual Geometric 6-DoF Grasping: A Multi-View Framework with Sparse RGB Observations</h4>
          <p class="home-pub__authors">Yixiang Dai, Kaiqin Yang, Haoran Zhu, Ruiyang Li, Yongjiang Zhao, Xiaobing Feng, Huimin Ma, <strong>Siang Chen</strong>, Guijin Wang</p>
          <p class="home-pub__note">Corresponding author.</p>
          <div class="home-pub__links">
            <a href="https://doi.org/10.1109/ISCAS66217.2026.11562096">Paper</a>
          </div>
        </div>
      </article>

      <article class="home-pub">
        <div class="home-pub__body">
          <span class="home-pub__venue">arXiv 2026</span>
          <h4 class="home-pub__title">MG-Grasp: Metric-Scale Geometric 6-DoF Grasping Framework with Sparse RGB Observations</h4>
          <p class="home-pub__authors">Kangxu Wang, <strong>Siang Chen</strong>, Chenxing Jiang, Shaojie Shen, Yixiang Dai, Guijin Wang</p>
          <p class="home-pub__note">Depth-free 6-DoF grasping from sparse RGB; state-of-the-art among RGB-based methods.</p>
          <div class="home-pub__links">
            <a href="https://arxiv.org/abs/2603.16270">Paper</a>
          </div>
        </div>
      </article>

      <article class="home-pub">
        <div class="home-pub__body">
          <span class="home-pub__venue">IROS 2026</span>
          <h4 class="home-pub__title">OSR-Grasp: One-shot 3D Grasp Pose Estimation via Reordering for Robotic Manipulation</h4>
          <p class="home-pub__authors">Dingchang Hu, <strong>Siang Chen</strong>, Yixiang Dai, Huazhong Yang, Guijin Wang</p>
          <p class="home-pub__note">Task-oriented grasp transfer to novel objects from a single annotated example.</p>
          <div class="home-pub__links">
            <a href="https://doi.org/10.1109/IROS61738.2026.11777297">Paper</a>
          </div>
        </div>
      </article>
    </div>

    <div class="home-topic">
      <div class="home-topic__head">
        <span class="home-topic__index">05</span>
        <h3 class="home-topic__name">Reinforcement Learning and 3D Perception</h3>
      </div>
      <p class="home-topic__desc">
        Multi-agent reinforcement learning under delayed observations, together with 3D scene understanding
        and SLAM work that supports the manipulation pipeline.
      </p>

      <article class="home-pub">
        <div class="home-pub__body">
          <span class="home-pub__venue">NeurIPS 2025</span>
          <h4 class="home-pub__title">Rainbow Delay Compensation: A Multi-Agent Reinforcement Learning Framework for Mitigating Observation Delays</h4>
          <p class="home-pub__authors">Songchen Fu, <strong>Siang Chen</strong>, Shaojing Zhao, Letian Bai, Hong Liang, Ta Li, Yonghong Yan</p>
          <p class="home-pub__note">Co-first author.</p>
          <div class="home-pub__links">
            <a href="https://arxiv.org/abs/2505.03586">Paper</a>
          </div>
        </div>
      </article>

      <article class="home-pub">
        <div class="home-pub__body">
          <span class="home-pub__venue">RA-L 2026</span>
          <h4 class="home-pub__title">WaterSplat-SLAM: Photorealistic Monocular SLAM in Underwater Environment</h4>
          <p class="home-pub__authors">Kangxu Wang, Shaofeng Zou, Chenxing Jiang, Yixiang Dai, <strong>Siang Chen</strong>, Shaojie Shen, Guijin Wang</p>
          <p class="home-pub__note">Monocular underwater SLAM with robust tracking and photorealistic dense mapping.</p>
          <div class="home-pub__links">
            <a href="https://arxiv.org/abs/2604.04642">Paper</a>
          </div>
        </div>
      </article>

      <article class="home-pub">
        <div class="home-pub__body">
          <span class="home-pub__venue">TCSVT 2024</span>
          <h4 class="home-pub__title">Query-Guided Support Prototypes for Few-Shot 3D Indoor Segmentation</h4>
          <p class="home-pub__authors">Dingchang Hu, <strong>Siang Chen</strong>, Huazhong Yang, Guijin Wang</p>
          <p class="home-pub__note">Few-shot 3D indoor segmentation guided by support prototypes.</p>
          <div class="home-pub__links">
            <a href="https://ieeexplore.ieee.org/abstract/document/10295521">Paper</a>
          </div>
        </div>
      </article>

      <article class="home-pub">
        <div class="home-pub__body">
          <span class="home-pub__venue">RA-L 2025</span>
          <h4 class="home-pub__title">Variation-Robust Few-Shot 3D Affordance Segmentation for Robotic Manipulation</h4>
          <p class="home-pub__authors">Dingchang Hu, Tianyu Sun, Pengwei Xie, <strong>Siang Chen</strong>, Huazhong Yang, Guijin Wang</p>
          <p class="home-pub__note">Few-shot 3D affordance segmentation robust to shape variation.</p>
          <div class="home-pub__links">
            <a href="https://ieeexplore.ieee.org/abstract/document/10819648">Paper</a>
          </div>
        </div>
      </article>
    </div>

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
        <span class="home-timeline__period">Upcoming</span>
        <span class="home-timeline__main">
          <span class="home-timeline__org">Tencent</span><br>
          <span class="home-timeline__role">Research on world models, reinforcement learning and game agents</span>
        </span>
      </li>
      <li class="home-timeline__item">
        <span class="home-timeline__period">2023 – Present</span>
        <span class="home-timeline__main">
          <span class="home-timeline__org">Shanghai AI Laboratory</span><br>
          <span class="home-timeline__role">Research Intern · Robot manipulation and planning</span>
        </span>
      </li>
      <li class="home-timeline__item">
        <span class="home-timeline__period">2020 – 2021</span>
        <span class="home-timeline__main">
          <span class="home-timeline__org">SenseTime</span><br>
          <span class="home-timeline__role">Research Intern · Automated iterative framework for deep learning</span>
        </span>
      </li>
    </ul>
  </section>

  <section class="home-section">
    <h2 class="home-section__title">Services</h2>
    <p>Reviewer for IEEE T-MECH, IEEE TCSVT, IEEE RA-L, IEEE RAS, ICRA, IROS, AAAI, SMCA and Neurocomputing.</p>
  </section>

</div>
