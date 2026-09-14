---
layout: default
title: Sining Chen
---

<div class="home-page">

  <!-- =========================================================
       HERO
       ========================================================= -->

  <section class="home-hero" aria-labelledby="intro-title">

    <div class="hero-copy">

      <p class="eyebrow">
        Computer Vision &middot; Deep Learning &middot; Earth Observation
      </p>

      <h1 id="intro-title">
        Sining Chen <span class="cn-name">陈思宁</span>
      </h1>

      <p class="hero-lede">
        Monocular geometric understanding, learning with limited and imperfect supervision,
        and large-scale geospatial and 3D urban modeling.
      </p>

      <p>
        I am a researcher at the
        <strong>Technical University of Munich (TUM)</strong>,
        working at the intersection of computer vision, deep learning,
        and Earth observation.
      </p>

      <p>
        I successfully defended my Ph.D. dissertation at TUM under the supervision of
        {% include newtab.html
           url="https://www.asg.ed.tum.de/sipeo/team/zhu/"
           text="Prof. Dr.-Ing. habil. Xiaoxiang Zhu"
        %}.
        Before that, I obtained my master's degree in
        {% include newtab.html
           url="https://www.tum.de/en/studies/degree-programs/detail/espace-earth-oriented-space-science-and-technology-master-of-science-msc"
           text="Earth-Oriented Space Science and Technology"
        %}
        at TUM and my bachelor's degree in
        {% include newtab.html
           url="https://coeadmin.xmu.edu.cn/En/"
           text="Oceanography"
        %}
        at Xiamen University.
      </p>

    </div>


    <figure class="hero-portrait">
      <img
        src="{{ '/assets/profile.png' | relative_url }}"
        alt="Sining Chen"
      />
    </figure>

  </section>



  <!-- =========================================================
       NEWS
       ========================================================= -->

  <section class="home-section" aria-labelledby="news-title">

    <div class="section-header">
      <h2 id="news-title">News</h2>
    </div>

    <ul class="news-list">

      <li>
        <time datetime="2026-09">Sep 2026</time>
        <span>
          Gave a lecture on EO foundation models at the
          {% include newtab.html
             url="https://iadf-school.org/"
             text="GRSS IADF School"
          %}
          in Benevento, Italy.
        </span>
      </li>

      <li>
        <time datetime="2026-06">Jun 2026</time>
        <span>
          Successfully defended my
          {% include newtab.html
             url="https://www.asg.ed.tum.de/sipeo/news/article/sining-chen-defended-his-doctoral-dissertation/"
             text="Ph.D. dissertation"
          %}
          at the Technical University of Munich.
        </span>
      </li>

      <li>
        <time datetime="2026-04">Apr 2026</time>
        <span>
          {% capture weak_title %}
            <em>
              Enhancing Monocular Building Height Estimation via Weak Supervision From Imperfect Labels
            </em>
          {% endcapture %}
          {% include newtab.html
             url="https://ieeexplore.ieee.org/document/11498687"
             text=weak_title
          %}
          was published in IEEE JSTARS.
        </span>
      </li>

    </ul>

  </section>



  <!-- =========================================================
       SELECTED RESEARCH PROJECTS
       ========================================================= -->

  <section class="home-section" aria-labelledby="work-title">

    <div class="section-header">
      <h2 id="work-title">Selected Research Projects</h2>
    </div>


    <div class="work-grid">


      <!-- GlobalBuildingAtlas -->

      <article class="work-card">

        <p class="card-kicker">
          Large-scale deployment
        </p>

        <h3>GlobalBuildingAtlas</h3>

        <p class="card-subtitle">
          Scaling building-height estimation from research benchmarks
          to global urban mapping.
        </p>

        <p>
          GlobalBuildingAtlas is an open global dataset providing building footprints,
          heights, and LoD1 3D models for billions of individual buildings worldwide.
        </p>

        <ul>
          <li>
            Contributed monocular building-height estimation and large-scale inference
            on global PlanetScope imagery.
          </li>

          <li>
            Supported the generation and evaluation of a 3 m global building-height
            product and LoD1 models for 2.68 billion buildings.
          </li>
        </ul>

        <div class="tag-list" aria-label="Topics">
          <span>Large-scale inference</span>
          <span>Geospatial AI</span>
        </div>

        <p class="card-links">

          {% include newtab.html
             url="https://essd.copernicus.org/articles/17/6647/2025/essd-17-6647-2025.html"
             text="Paper"
          %}

          {% include newtab.html
             url="https://github.com/zhu-xlab/GlobalBuildingAtlas"
             text="Code & Dataset"
          %}

          {% include newtab.html
             url="https://tubvsig-so2sat-vm1.srv.mwn.de/"
             text="Webviewer"
          %}

          {% include newtab.html
             url="https://www.nature.com/articles/d41586-025-04036-x"
             text="Coverage by Nature"
          %}

        </p>

      </article>



      <!-- Weak Supervision -->

      <article class="work-card">

        <p class="card-kicker">
          Learning with imperfect supervision
        </p>

        <h3>
          Weakly Supervised Building Height Estimation
        </h3>

        <p class="card-subtitle">
          Learning robust height-estimation models from incomplete, noisy,
          and out-of-domain labels.
        </p>

        <p>
          This work reduces the dependence of monocular height-estimation models
          on expensive high-quality 3D annotations by exploiting imperfect
          supervision from heterogeneous data sources.
        </p>

        <ul>
          <li>
            Developed an ensemble-based weak-supervision framework that can be
            combined with different monocular height-estimation networks.
          </li>

          <li>
            Addressed label noise, geographic domain shifts, and long-tailed
            height distributions through robust training objectives.
          </li>
        </ul>

        <div class="tag-list" aria-label="Topics">
          <span>Weak supervision</span>
          <span>Domain generalization</span>
        </div>

        <p class="card-links">

          {% include newtab.html
             url="https://ieeexplore.ieee.org/abstract/document/11498687/"
             text="Paper"
          %}

          {% include newtab.html
             url="https://github.com/zhu-xlab/weakim2h"
             text="Code"
          %}

        </p>

      </article>



      <!-- HTC-DC Net -->

      <article class="work-card">

        <p class="card-kicker">
          Monocular height estimation
        </p>

        <h3>HTC-DC Net</h3>

        <p class="card-subtitle">
          Dense height prediction from single optical images under
          long-tailed height distributions.
        </p>

        <p>
          HTC-DC Net investigates how monocular image cues can be used to infer
          pixel-wise height while addressing the severe imbalance between
          dominant low-height pixels and underrepresented tall buildings.
        </p>

        <ul>
          <li>
            Adapted a classification-regression framework with adaptive
            height representation for dense monocular height estimation.
          </li>

          <li>
            Introduced Head-Tail Cut to mitigate long-tail bias and improve
            predictions for underrepresented high-rise structures.
          </li>
        </ul>

        <div class="tag-list" aria-label="Topics">
          <span>Dense prediction</span>
          <span>Long-tail learning</span>
        </div>

        <p class="card-links">

          {% include newtab.html
             url="https://ieeexplore.ieee.org/document/10294289/"
             text="Paper"
          %}

          {% include newtab.html
             url="https://github.com/zhu-xlab/HTC-DC-Net"
             text="Code"
          %}

        </p>

      </article>

    </div>


    <p class="section-link">
      <a href="{{ '/publications/' | relative_url }}">
        View complete publication list &rarr;
      </a>
    </p>

  </section>



  <!-- =========================================================
       WHAT I WORK ON
       ========================================================= -->

  <section class="home-section" aria-labelledby="focus-title">

    <div class="section-header">
      <h2 id="focus-title">What I Work On</h2>
    </div>

    <div class="focus-grid">

      <article>

        <h3>
          Monocular Geometric Understanding
        </h3>

        <p>
          Inferring height and geometric structure from single-view imagery,
          with a focus on dense prediction, long-tailed targets, and robust
          generalization across geographic regions and spatial resolutions.
        </p>

      </article>


      <article>

        <h3>
          Learning with Limited &amp; Imperfect Supervision
        </h3>

        <p>
          Developing learning strategies that exploit noisy, incomplete,
          out-of-domain, or unlabeled data to reduce dependence on expensive
          high-quality annotations.
        </p>

      </article>


      <article>

        <h3>
          Large-scale Geospatial &amp; 3D Urban Modeling
        </h3>

        <p>
          Scaling computer-vision methods from research benchmarks to large
          Earth observation datasets, including global inference, geospatial
          processing, and 3D modeling of the built environment.
        </p>

      </article>

    </div>

  </section>



  <!-- =========================================================
       EXPERIENCE & EDUCATION
       ========================================================= -->

  <section
    class="home-section experience-strip"
    aria-labelledby="experience-title"
  >

    <div class="section-header">
      <h2 id="experience-title">
        Experience &amp; Education
      </h2>
    </div>


    <div class="timeline">

      <article>

        <p class="timeline-meta">
          Munich, Germany &middot; 2021-present
        </p>

        <h3>
          Technical University of Munich (TUM)
        </h3>

        <p>
          <strong>Research Associate</strong>
        </p>

      </article>


      <article>

        <p class="timeline-meta">
          Wessling, Germany &middot; 2021-2023
        </p>

        <h3>
          German Aerospace Center (DLR)
        </h3>

        <p>
          <strong>DLR/DAAD Doctoral Research Fellow</strong>
        </p>

      </article>


      <article>

        <p class="timeline-meta">
          Munich, Germany &middot; 2018-2020
        </p>

        <h3>
          Technical University of Munich (TUM)
        </h3>

        <p>
          <strong>
            M.Sc. in Earth-Oriented Space Science and Technology (ESPACE)
          </strong>
        </p>

      </article>


      <article>

        <p class="timeline-meta">
          Xiamen, China &middot; 2014-2018
        </p>

        <h3>
          Xiamen University
        </h3>

        <p>
          <strong>B.Sc. in Oceanography</strong>
        </p>

      </article>

    </div>

  </section>



  <!-- =========================================================
       TALKS & TUTORIALS
       ========================================================= -->

  <section class="home-section" aria-labelledby="talks-title">

    <div class="section-header">
      <h2 id="talks-title">
        Selected Talks &amp; Tutorials
      </h2>
    </div>


    <div class="timeline">

      <article>

        <p class="timeline-meta">
          Benevento, Italy &middot; Sep 2026
        </p>

        <h3>
          Foundation Models for Earth Observation
        </h3>

        <p>
          Lecture at
          {% include newtab.html
             url="https://iadf-school.org/"
             text="<strong>GRSS IADF School</strong>"
          %}.
        </p>

        <p class="card-links">
          {% include newtab.html
             url="https://github.com/snchen1230/FM4EO_IADF26"
             text="Lecture Material"
          %}
        </p>

      </article>


      <article>

        <p class="timeline-meta">
          Vienna, Austria &middot; Jun 2025
        </p>

        <h3>
          Easy and Efficient Fine-tuning of Foundation Models for Earth Observation
        </h3>

        <p>
          Tutorial at
          {% include newtab.html
             url="https://lps25.esa.int/"
             text="<strong>Living Planet Symposium 2025 (LPS 2025)</strong>"
          %}.
        </p>

        <p class="card-links">
          {% include newtab.html
             url="https://github.com/snchen1230/FM4EO_LPS25"
             text="Tutorial Material"
          %}
        </p>

      </article>

    </div>

  </section>



  <!-- =========================================================
       TEACHING
       ========================================================= -->

  <section class="home-section" aria-labelledby="teaching-title">

    <div class="section-header">
      <h2 id="teaching-title">
        Teaching
      </h2>
    </div>


    <div class="timeline">

      <article>

        <p class="timeline-meta">
          Technical University of Munich &middot;
          WiSe 2025/26 &middot;
          SoSe 2026 &middot;
          WiSe 2026/27
        </p>

        <h3>
          Urban Remote Sensing
        </h3>

        <p>
          <strong>Guest Lecturer</strong>
        </p>

      </article>


      <article>

        <p class="timeline-meta">
          Technical University of Munich &middot;
          WiSe 2024/25 &middot;
          WiSe 2025/26
        </p>

        <h3>
          Remote Sensing Seminar
        </h3>

        <p>
          <strong>Seminar Supervisor</strong>
        </p>

      </article>


      <article>

        <p class="timeline-meta">
          Technical University of Munich &middot;
          SoSe 2025
        </p>

        <h3>
          ML4EARTH Seminar
        </h3>

        <p>
          <strong>Seminar Supervisor</strong>
        </p>

      </article>

    </div>

  </section>



  <!-- =========================================================
       REVIEWING
       ========================================================= -->

  <section class="home-section" aria-labelledby="service-title">

    <div class="section-header">
      <h2 id="service-title">
        Reviewing
      </h2>
    </div>


    <div class="timeline">

      <article>
        <h3>
          {% include newtab.html
             url="https://www.sciencedirect.com/journal/isprs-journal-of-photogrammetry-and-remote-sensing"
             text="ISPRS Journal of Photogrammetry and Remote Sensing"
          %}
        </h3>
      </article>


      <article>
        <h3>
          {% include newtab.html
             url="https://www.sciencedirect.com/journal/remote-sensing-of-environment"
             text="Remote Sensing of Environment"
          %}
        </h3>
      </article>


      <article>
        <h3>
          {% include newtab.html
             url="https://www.sciencedirect.com/journal/international-journal-of-applied-earth-observation-and-geoinformation"
             text="International Journal of Applied Earth Observation and Geoinformation"
          %}
        </h3>
      </article>


      <article>
        <h3>
          {% include newtab.html
             url="https://www.nature.com/commsenv/"
             text="Communications Earth &amp; Environment"
          %}
        </h3>
      </article>


      <article>
        <h3>
          {% include newtab.html
             url="https://www.grss-ieee.org/publications/transactions-on-geoscience-remote-sensing/"
             text="IEEE Transactions on Geoscience and Remote Sensing (TGRS)"
          %}
        </h3>
      </article>

    </div>

  </section>

</div>