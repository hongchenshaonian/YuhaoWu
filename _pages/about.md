---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

# 👋 About me {#about-me}

<div class="intro-text">

<p>I am an <strong>undergraduate student</strong> and <strong>research assistant</strong> at <strong>Wuhan Polytechnic University</strong> under the supervision of <a href="https://www.scopus.com/authid/detail.uri?authorId=49362047300" target="_blank" rel="noopener noreferrer" style="color: #0366d6; font-weight: 700;">Prof. Xiantao Qin</a>. Since February 2024, I have been conducting independent research in Prof. Qin’s group.</p>

<p>Please feel free to contact me at <strong>richard.yuhao.wu@gmail.com</strong>.</p>

</div>


<style>
/* Intro copy spacing */
.intro-text p { margin: 0 0 1.05em 0; }
.intro-text p:last-child { margin-bottom: 0; }

/* Section headings */
.page__content h1 {
  position: relative;
  display: flex;
  align-items: center;
  gap: 0.45rem;
  margin: 0.85rem 0 0.7rem;
  padding: 0.52rem 0.9rem 0.52rem 1rem;
  border: 0;
  border-left: 5px solid #0366d6;
  border-radius: 6px 0 0 6px;
  background: linear-gradient(90deg, #e8f3ff 0%, rgba(232, 243, 255, 0.92) 30%, rgba(232, 243, 255, 0.58) 58%, rgba(232, 243, 255, 0.34) 82%, rgba(232, 243, 255, 0.18) 100%);
  box-shadow: none;
  color: #1f2937;
  font-size: 1.45em !important;
  line-height: 1.2;
  letter-spacing: 0;
}
.page__content h1:first-of-type {
  margin-top: 0.2rem;
}
.page__content h1::after {
  content: "";
  flex: 1 1 auto;
  min-width: 24px;
  height: 1px;
  margin-left: 0.55rem;
  background: linear-gradient(90deg, rgba(3, 102, 214, 0.36), rgba(3, 102, 214, 0.18) 48%, rgba(3, 102, 214, 0.04) 100%);
}
.page__content strong,
.page__content b {
  color: #111827;
  font-weight: 800 !important;
}

/* Research Experience Timeline Styling */
.timeline-container {
  position: relative;
  padding-left: 20px;
  border-left: 2px solid #e1e4e8;
  margin-bottom: 30px;
  margin-left: 8px;
}
.timeline-item { position: relative; margin-bottom: 16px; }
.timeline-item::before {
  content: ''; position: absolute; left: -27px; top: 5px;
  width: 12px; height: 12px; background-color: #0366d6;
  border-radius: 50%; border: 2px solid #fff;
}
.timeline-date { font-weight: 600; color: #0366d6; font-size: 0.95em; margin-bottom: 2px; }
.timeline-content { font-size: 0.95em; color: #24292e; }
.awards-timeline {
  margin-top: 0.15rem;
  margin-bottom: 1rem;
  padding-left: 18px;
}
.awards-timeline .timeline-item {
  display: grid;
  grid-template-columns: 3.25rem 1.1rem minmax(0, 1fr);
  column-gap: 0.1rem;
  align-items: baseline;
  margin-bottom: 0.55rem;
}
.awards-timeline .timeline-item::before {
  left: -25px;
  top: 0.45em;
  width: 10px;
  height: 10px;
}
.awards-timeline .timeline-date,
.awards-timeline .timeline-arrow,
.awards-timeline .timeline-content {
  font-family: inherit;
  font-size: 1em;
  line-height: 1.45;
}
.awards-timeline .timeline-date {
  margin-bottom: 0;
  font-weight: 700;
  color: #111827;
}
.awards-timeline .timeline-arrow {
  color: #24292e;
}
.awards-timeline .timeline-content {
  color: #24292e;
}

/* 现代化的 Show more 按钮 */
.timeline-details summary {
  display: inline-flex; align-items: center;
  margin-left: -20px;
  padding: 6px 14px; background-color: #f6f8fa;
  border: 1px solid #e1e4e8; border-radius: 20px;
  font-size: 0.85em; font-weight: 600; color: #586069;
  cursor: pointer; transition: all 0.2s ease; list-style: none;
}
.timeline-details summary:hover { background-color: #e1e4e8; color: #24292e; }
.timeline-details summary::-webkit-details-marker { display: none; }
.timeline-details[open] summary .summary-text { content: "Show less ▴"; }

/* Global Paper Box Hover Effect */
.paper-box {
  position: relative;
  display: flex;
  align-items: flex-start;
  margin-bottom: 10px;
  border-radius: 8px;
  padding: 14px;
  border: 1px solid #ececec;
  background-color: #ffffff;
  transition: transform 0.25s cubic-bezier(0.2, 0.8, 0.2, 1), box-shadow 0.25s cubic-bezier(0.2, 0.8, 0.2, 1);
}
.paper-box:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 24px rgba(0, 0, 0, 0.08);
  border-color: #e2e8f0;
}
.paper-box-image {
  flex: 0 0 32%;
  margin-right: 18px;
  border-radius: 8px;
  overflow: hidden;
  position: relative;
  transform: translateZ(0);
}
.paper-box.featured-paper .paper-box-image {
  flex-basis: 34%;
  max-width: 520px;
}
.aligned-paper .paper-box-image {
  flex-basis: 34%;
  max-width: 520px;
}
.paper-box-image video, .paper-box-image img {
  width: 100%;
  height: auto;
  object-fit: contain;
  display: block;
}
.paper-box-image img.patent-image {
  width: auto !important;
  max-width: 100% !important;
  max-height: 204px !important;
  margin: 0 !important;
  border: 1px solid rgba(148, 163, 184, 0.34);
  box-shadow: 0 12px 28px rgba(15, 23, 42, 0.16);
}
.paper-box-image.patent-figure {
  display: flex !important;
  flex: 0 0 auto !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: none !important;
  align-items: center;
  justify-content: flex-start;
  min-height: 0;
  padding: 0;
  background: transparent !important;
  box-shadow: none !important;
}
.paper-box-image.patent-figure.protected-figure {
  background: transparent !important;
}
.paper-box.compact-info-card {
  display: block !important;
  margin-bottom: 12px;
  padding: 12px 16px;
}
.paper-box.compact-info-card .paper-box-text {
  flex: none !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
}
.paper-box.compact-info-card .title {
  margin-bottom: 2px;
  line-height: 1.4;
}
.paper-box.compact-info-card .desc {
  margin: 0;
  font-size: 1em;
  line-height: 1.45;
}
.paper-box.compact-info-card ul.desc {
  margin: 8px 0 0 1.15rem;
  padding-left: 0;
}
.paper-box.compact-info-card ul.desc li {
  margin-bottom: 6px;
}
.paper-box.compact-info-card ul.desc li:last-child {
  margin-bottom: 0;
}
.page__content .section-image-note {
  margin: -0.65em 0 6px !important;
  padding-left: 35px !important;
  color: #6a737d;
  font-size: 1em !important;
  line-height: 1.2 !important;
}
.patent-inline-badge {
  display: inline-flex;
  margin-bottom: 8px;
  padding: 3px 8px;
  border-radius: 4px;
  background: #eef4f8;
  color: #374151;
  font-size: 0.75em;
  font-weight: 700;
  line-height: 1.2;
}
.paper-box-image.protected-figure {
  cursor: zoom-in;
  background: #f8fafc;
  user-select: none;
  -webkit-user-select: none;
  -webkit-touch-callout: none;
}
.paper-box-image.protected-figure:focus-visible {
  outline: 3px solid rgba(3, 102, 214, 0.45);
  outline-offset: 3px;
}
.paper-box-image.protected-figure img {
  pointer-events: none;
  -webkit-user-drag: none;
}
.paper-box-image.protected-figure::before,
.protected-image-stage::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: 3;
  background: rgba(255, 255, 255, 0.01);
}
.paper-box-image.protected-figure .badge {
  z-index: 5;
}
.protected-image-modal {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: none;
  align-items: center;
  justify-content: center;
  padding: 18px;
  background: rgba(15, 23, 42, 0.88);
  user-select: none;
  -webkit-user-select: none;
  -webkit-touch-callout: none;
}
.protected-image-modal.is-open {
  display: flex;
}
.protected-image-dialog {
  position: relative;
  width: fit-content;
  max-width: calc(100vw - 36px);
  max-height: calc(100vh - 36px);
}
.protected-image-stage {
  position: relative;
  overflow: hidden;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  max-width: 100%;
  border-radius: 8px;
  background: #ffffff;
  box-shadow: 0 24px 80px rgba(0, 0, 0, 0.35);
  cursor: zoom-out;
}
.protected-image-stage img {
  display: block;
  width: auto;
  max-width: calc(100vw - 36px);
  max-height: calc(100vh - 36px);
  pointer-events: none;
  -webkit-user-drag: none;
}
.protected-watermark {
  position: absolute;
  inset: 0;
  z-index: 4;
  display: block;
  pointer-events: none;
  overflow: hidden;
}
.protected-watermark span {
  position: absolute;
  left: var(--wm-x);
  top: var(--wm-y);
  display: block;
  color: rgba(107, 114, 128, 0.16);
  font-family: Arial, sans-serif;
  font-size: clamp(24px, 2.35vw, 40px);
  font-weight: 700;
  line-height: 1;
  text-align: center;
  white-space: nowrap;
  transform: translate(-50%, -50%) rotate(-26deg);
}
.protected-watermark-warning {
  display: none;
}
.protected-watermark-warning.is-visible { display: block; }
.protected-watermark-warning span {
  color: rgba(107, 114, 128, 0.18);
}
.protected-image-close {
  position: absolute;
  top: -16px;
  right: -16px;
  z-index: 6;
  width: 38px;
  height: 38px;
  border: 0;
  border-radius: 50%;
  background: #ffffff;
  color: #111827;
  font-size: 26px;
  line-height: 1;
  cursor: pointer;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}
body.protected-image-open {
  overflow: hidden;
}
@media print {
  .paper-box-image.protected-figure,
  .protected-image-modal {
    display: none !important;
  }
}
.paper-box-text {
  flex: 1;
}
.aligned-paper .paper-box-text {
  flex: 0 0 650px;
  width: 650px;
  max-width: none;
  min-width: 0;
  margin-left: -2.5rem;
  margin-right: 0;
  padding-right: 0;
  box-sizing: border-box;
}
.paper-box-text .title,
.peer-review-title {
  font-weight: 600;
  font-size: 1.06em;
}
.paper-box-text .title,
.peer-review-title,
.page__content #journal-peer-review {
  color: #1f2d3d;
}
.page__content #journal-peer-review {
  font-size: 1.32em;
}
.peer-review-metrics {
  font-weight: 700;
  color: #0366d6;
}
.paper-box-text .title {
  text-decoration: none;
  transition: color 0.2s ease;
}
.paper-box-text .title:hover { color: #0366d6; }
.paper-box-text .title a { color: inherit; text-decoration: none; }
.paper-box-text .title a:hover { color: #0366d6; }
.paper-box-text .authors { margin: 4px 0 3px 0; color: #333; font-size: 1em; }
.paper-box-text .venue { margin-bottom: 4px; color: #555; font-size: 1em; }
.article-link {
  margin-left: 0.75em;
  color: #0366d6;
  font-weight: 700;
  text-decoration: underline;
  text-underline-offset: 2px;
}
.article-link:hover,
.article-link:focus {
  color: #005cc5;
}
.paper-box-text .desc { font-size: 1em; margin: 6px 0 8px 0; color: #444; }
.paper-box-text .links a {
  margin-right: 10px;
  font-size: 1em;
  font-weight: 500;
  color: #0366d6;
  text-decoration: none;
}
.paper-box-text .links a:hover { text-decoration: underline; color: #005cc5; }
.badge {
  position: absolute; top: 6px; left: 6px;
  background: rgba(0, 0, 0, 0.72); color: #fff;
  padding: 2px 6px; border-radius: 4px; font-size: 0.75em;
  backdrop-filter: blur(4px);
}
.featured-work {
  display: inline-flex;
  align-items: center;
  vertical-align: middle;
  gap: 6px;
  margin-left: 8px;
  padding: 4px 10px 4px 6px;
  border: 1px solid #f1b600;
  border-radius: 8px;
  background: #fffdf2;
  color: #c98a00;
  font-size: 0.78em;
  font-weight: 700;
  line-height: 1;
  white-space: nowrap;
}
.featured-work-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #d89b00;
  color: #ffffff;
  font-size: 12px;
  line-height: 1;
}

/* Education & Experience Cards */
.exp-card {
  display: flex; align-items: flex-start;
  background: #fdfdfd; border: 1px solid #eaeaea;
  border-radius: 8px; padding: 16px; margin-bottom: 10px;
  transition: background-color 0.2s;
}
.exp-card:hover { background: #f8f9fa; }
.experience-card {
  display: block;
}
.education-card .exp-role {
  font-weight: 650;
}
.education-card .exp-time {
  color: #1f2937;
  font-size: 1em;
  font-weight: 600;
}
.education-card .exp-header .exp-desc,
.education-card .exp-header .exp-desc em {
  color: #1f2937;
  font-weight: 700;
}
.education-card .exp-desc strong {
  font-weight: 650 !important;
}
.education-card .score-line,
.education-card .score-line strong {
  font-weight: 400 !important;
}
.exp-logo {
  width: 72px;
  height: 72px;
  flex-shrink: 0;
  margin-right: 18px;
  border-radius: 4px;
  object-fit: contain;
}
.exp-content { flex-grow: 1; display: flex; flex-direction: column; justify-content: center; min-height: 72px; }
.exp-header {
  display: grid;
  grid-template-columns: minmax(0, 1fr) max-content;
  align-items: baseline;
  column-gap: 24px;
  margin-bottom: 0;
}
.exp-role {
  font-weight: 700;
  font-size: 1.05em;
  line-height: 1.28;
  color: #111827;
  margin: 0;
}
.exp-role a { color: inherit; text-decoration: none; }
.exp-role a:hover,
.exp-role a:focus { color: #005cc5; text-decoration: none; }
.exp-time {
  font-size: 1.05em;
  font-weight: 700;
  line-height: 1.28;
  color: #111827;
  white-space: nowrap;
  text-align: right;
}
.exp-org { font-weight: 500; color: #0366d6; font-size: 1em; margin-bottom: 6px; }
.exp-desc { font-size: 1em; color: #444; margin: 0; line-height: 1.5; }
.exp-header .exp-desc {
  font-size: 1.05em;
  color: #111827;
  font-weight: 700;
  line-height: 1.28;
}
.exp-header .exp-desc em {
  font-weight: 700;
}
.exp-details { margin-top: 5px; }
.exp-bullets {
  margin: 8px 0 0 1.15rem;
  padding-left: 0;
}
.exp-bullets li {
  margin-bottom: 6px;
}
.exp-bullets li:last-child {
  margin-bottom: 0;
}
.research-task-list {
  display: grid;
  gap: 0.62rem;
  margin-top: 10px;
}
.research-task {
  display: grid;
  grid-template-columns: max-content minmax(0, 1fr);
  column-gap: 0.38rem;
  row-gap: 0.16rem;
}
.research-task-marker {
  color: #111827;
  font-weight: 600;
  line-height: 1.42;
  white-space: nowrap;
}
.research-task-title {
  color: #111827;
  font-weight: 800;
  line-height: 1.42;
}
.research-task-detail {
  grid-column: 2;
  margin: 0;
  color: #374151;
  font-size: 0.98em;
  line-height: 1.48;
}
.awards-list {
  display: grid;
  gap: 0.56rem;
  margin: 0.2rem 0 1rem;
}
.award-row {
  display: grid;
  grid-template-columns: 4.4rem minmax(0, 1fr) 12.5rem;
  column-gap: 1rem;
  align-items: baseline;
  padding: 0.28rem 0;
}
.award-year {
  color: #111827;
  font-weight: 700;
  line-height: 1.45;
}
.award-title {
  color: #24292e;
  line-height: 1.45;
}
.award-result {
  color: #111827;
  font-weight: 700;
  line-height: 1.35;
  white-space: nowrap;
  text-align: left;
}

/* Highlights */
.highlight-award { font-weight: 600; color: #b31b1b; background: #fff0f0; padding: 2px 6px; border-radius: 4px; }
.highlight-honor { font-weight: 600; color: #005cc5; background: #f0f8ff; padding: 2px 6px; border-radius: 4px; }
.zh-translation { font-size: 0.85em; color: #666; font-weight: normal; }

@media (min-width: 900px) {
  h1[id="-awards"] + ul,
  h1[id="-projects"] + ul {
    max-width: calc(100% - 18rem);
  }
}

@media (max-width: 760px) {
  .exp-header {
    grid-template-columns: 1fr;
    row-gap: 2px;
  }

  .exp-time {
    white-space: normal;
  }

  .research-task {
    grid-template-columns: 1fr;
  }

  .research-task-detail {
    grid-column: 1;
    padding-left: 1.9rem;
  }

  .award-row {
    grid-template-columns: 3.8rem minmax(0, 1fr);
    row-gap: 0.28rem;
  }

  .award-result {
    grid-column: 2;
    text-align: left;
    white-space: normal;
  }
}

@media (max-width: 640px) {
  .page__content h1 {
    align-items: flex-start;
    margin: 0.75rem 0 0.6rem;
    padding: 0.48rem 0.72rem;
    font-size: 1.24em !important;
  }

  .page__content h1::after {
    display: none;
  }

  .page__content #journal-peer-review {
    font-size: 1.22em;
  }
}
</style>

# 🎓 Education {#education}

<div class="exp-card education-card">
  <img src="{{ '/personal_image/Wuhan_Polytechnic_University_Emblem.svg.png' | relative_url }}" class="exp-logo" alt="Wuhan Polytechnic University logo">
  <div class="exp-content">
    <div class="exp-header">
      <h3 class="exp-role"><a href="https://www.whpu.edu.cn/" target="_blank" rel="noopener noreferrer">Wuhan Polytechnic University</a></h3>
      <span class="exp-time">Wuhan, China</span>
    </div>

    <div class="exp-details">
      <div class="exp-header">
        <p class="exp-desc" style="margin: 0;"><em>Bachelor of Engineering (B.Eng.) in Architecture</em></p>
        <span class="exp-time">September 2022 – June 2027 (Expected)</span>
      </div>
      <p class="exp-desc score-line">Weighted average score: 81.03/100 (Last two years: 83.41/100)</p>
      <p class="exp-desc score-line">IELTS Academic: Overall 7.0 (All bands ≥ 6.0)</p>
    </div>
  </div>
</div>


# 📝 Publications {#publications}
<p class="section-image-note">(Please click on any image to view a larger version.) * Corresponding author.</p>

<div class='paper-box featured-paper publication-paper aligned-paper'>
  <div class='paper-box-image'>
    <div class='badge'>JCR Q1</div>
    <img src="{{ '/personal_image/SMT-Wu-preview.jpg' | relative_url }}" data-full-src="{{ '/personal_image/SMT-Wu.jpg' | relative_url }}" alt="Sustainable Materials and Technologies publication image">
  </div>
  <div class='paper-box-text'>
    <div class="title">Tailoring the performance of NaOH-activated phosphogypsum-GGBS-steel slag composites: Unraveling enhancement mechanisms through composition-property relationships<span class="featured-work"><span class="featured-work-icon">&#9733;</span><span>Featured Work</span></span></div>
    <div class="authors"><strong>Y. Wu</strong>, Z. Zheng, X. Wang, X. Li, G. Peng, Z. Liu, B. Hu, S. Zhu, J. Huang, X. Qin<sup>*</sup></div>
    <div class="venue"><em><strong>Sustainable Materials and Technologies</strong>, 48 (2026) e02016</em> <a class="article-link" href="https://doi.org/10.1016/j.susmat.2026.e02016" target="_blank" rel="noopener noreferrer">[Article Link]</a></div>
    <p class="desc"><strong>(SCIE, JCR Q1, IF = 9.7)</strong></p>
  </div>
</div>

<div class='paper-box featured-paper publication-paper aligned-paper'>
  <div class='paper-box-image'>
    <div class='badge'>JCR Q1</div>
    <img src="{{ '/personal_image/CBM-Wu-preview.jpg' | relative_url }}" data-full-src="{{ '/personal_image/CBM-Wu.jpg' | relative_url }}" alt="Construction and Building Materials revised publication image">
  </div>
  <div class='paper-box-text'>
    <div class="title">In-situ generation of nanoscale calcite and monohydrocalcite via low-L/S-ratio aqueous carbonation of alkali-activated steel slag under mild conditions for enhanced PG-GGBS cementitious materials<span class="featured-work"><span class="featured-work-icon">&#9733;</span><span>Featured Work</span></span></div>
    <div class="authors"><strong>Y. Wu</strong>, S. Zhu, Z. Liu, B. Hu, R. Luo, X. Qin<sup>*</sup></div>
    <div class="venue"><em><strong>Construction and Building Materials</strong>, 537 (2026) 147169</em> <a class="article-link" href="https://doi.org/10.1016/j.conbuildmat.2026.147169" target="_blank" rel="noopener noreferrer">[Article Link]</a></div>
    <p class="desc"><strong>(SCIE, JCR Q1, IF = 8.9)</strong></p>
  </div>
</div>

<div class='paper-box publication-paper aligned-paper'>
  <div class='paper-box-image'>
    <div class='badge'>JCR Q1</div>
    <img src="{{ '/personal_image/JEM-Wang-preview.jpg' | relative_url }}" data-full-src="{{ '/personal_image/JEM-Wang.jpg' | relative_url }}" alt="Journal of Environmental Management publication image">
  </div>
  <div class='paper-box-text'>
    <div class="title">Water resistance degradation and sulfate leaching behavior in phosphogypsum-based composite concrete: Simulation, mechanisms and coupling effects</div>
    <div class="authors">X. Wang, X. Qin<sup>*</sup>, S. Zhu, G. Peng, <strong>Y. Wu</strong>, Z. Liu, B. Hu, J. Huang</div>
    <div class="venue"><em><strong>Journal of Environmental Management</strong>, 405 (2026) 129753</em> <a class="article-link" href="https://doi.org/10.1016/j.jenvman.2026.129753" target="_blank" rel="noopener noreferrer">[Article Link]</a></div>
    <p class="desc"><strong>(SCIE, JCR Q1, IF = 9.2)</strong></p>
  </div>
</div>

<div class='paper-box publication-paper aligned-paper'>
  <div class='paper-box-image'>
    <div class='badge'>JCR Q1</div>
    <img src="{{ '/personal_image/CBM-Peng-preview.jpg' | relative_url }}" data-full-src="{{ '/personal_image/CBM-Peng.jpg' | relative_url }}" alt="Construction and Building Materials publication image">
  </div>
  <div class='paper-box-text'>
    <div class="title">Gel transformation promoted by Al-Na modification enhances the water resistance of phosphogypsum-based all solid waste cementitious materials</div>
    <div class="authors">G. Peng, S. Zhu, X. Wang, J. Zhang, <strong>Y. Wu</strong>, Z. Liu, B. Hu, X. Qin<sup>*</sup></div>
    <div class="venue"><em><strong>Construction and Building Materials</strong>, 535 (2026) 146819</em> <a class="article-link" href="https://doi.org/10.1016/j.conbuildmat.2026.146819" target="_blank" rel="noopener noreferrer">[Article Link]</a></div>
    <p class="desc"><strong>(SCIE, JCR Q1, IF = 8.9)</strong></p>
  </div>
</div>

<div class='paper-box publication-paper aligned-paper'>
  <div class='paper-box-image'>
    <div class='badge'>JCR Q2</div>
    <img src="{{ '/personal_image/JMCWM-Peng-preview.jpg' | relative_url }}" data-full-src="{{ '/personal_image/JMCWM-Peng.jpg' | relative_url }}" alt="Journal of Material Cycles and Waste Management publication image">
  </div>
  <div class='paper-box-text'>
    <div class="title">Recycling phosphogypsum through two-stage calcination modification: development of high-performance all-solid-waste cementitious materials</div>
    <div class="authors">G. Peng, X. Qin<sup>*</sup>, S. Zhu, X. Wang, J. Zhang, <strong>Y. Wu</strong>, Z. Liu, B. Hu, J. Huang</div>
    <div class="venue"><em><strong>Journal of Material Cycles and Waste Management</strong>, 28 (2026) 445–464</em> <a class="article-link" href="https://doi.org/10.1007/s10163-025-02425-y" target="_blank" rel="noopener noreferrer">[Article Link]</a></div>
    <p class="desc"><strong>(SCIE, JCR Q2, IF = 3.8)</strong></p>
  </div>
</div>

<div class='paper-box publication-paper aligned-paper'>
  <div class='paper-box-image'>
    <div class='badge'>EI Compendex</div>
    <img src="{{ '/personal_image/EI-Wang-preview.jpg' | relative_url }}" data-full-src="{{ '/personal_image/EI-Wang.jpg' | relative_url }}" alt="Science Technology and Engineering publication image">
  </div>
  <div class='paper-box-text'>
    <div class="title">Performance optimization and environmental benefits of nanosilica-modified phosphogypsum-based composite concrete</div>
    <div class="authors">X. Wang, X. Qin<sup>*</sup>, J. Zhang, G. Peng, S. Chen, <strong>Y. Wu</strong>, B. Hu, Z. Liu</div>
    <div class="venue"><em><strong>Science Technology and Engineering</strong>, 26 (2026) 8483&ndash;8492</em> <a class="article-link" href="http://www.stae.com.cn/jsygc/article/abstract/2507214" target="_blank" rel="noopener noreferrer">[Article Link]</a></div>
    <p class="desc"><strong>(EI Compendex)</strong></p>
  </div>
</div>

<div class='paper-box publication-paper compact-info-card'>
  <div class='paper-box-text'>
    <div class="title">CO<sub>2</sub> Mineralization pathways in phosphogypsum-based cementitious materials: Carbon sequestration and mechanical enhancement</div>
    <div class="authors">J. Zhang, S. Zhu, G. Peng, X. Wang, <strong>Y. Wu</strong>, X. Qin<sup>*</sup></div>
    <p class="desc"><strong>(In Preparation)</strong></p>
  </div>
</div>

# 📰 Patents {#patents}
<p class="section-image-note">(Please click on any image to view a larger version.)</p>

<div class='paper-box aligned-paper'>
  <div class='paper-box-image patent-figure'>
    <img class="patent-image" src="{{ '/personal_image/CN122897616A-preview.png' | relative_url }}" data-full-src="{{ '/personal_image/CN122897616A.png' | relative_url }}" alt="Notice of entry into substantive examination for 202610809441.9">
  </div>
  <div class='paper-box-text'>
    <span class="patent-inline-badge">Invention Patent</span>
    <div class="title">Carbonated steel slag–phosphogypsum–GGBS cementitious material and preparation method thereof</div>
    <div class="authors"><strong>Y. Wu</strong>, X. Qin, Z. Liu, R. Luo, S. Zhu, J. Liu, H. Liu, B. Hu, H. Xia, Z. Chen, F. Cao</div>
    <div class="venue"><em><strong>CN122897616A</strong>, 2026</em> <a class="article-link" href="https://patents.google.com/patent/CN122897616A/en" target="_blank" rel="noopener noreferrer">[Google Patents]</a></div>
    <p class="desc">China Invention Patent. Status: Published.</p>
  </div>
</div>

<div class='paper-box aligned-paper'>
  <div class='paper-box-image patent-figure'>
    <img class="patent-image" src="{{ '/personal_image/CN120590137A.jpg' | relative_url }}" data-full-src="{{ '/personal_image/CN120590137A.jpg' | relative_url }}" alt="Full-solid waste phosphogypsum cementitious material patent image">
  </div>
  <div class='paper-box-text'>
    <span class="patent-inline-badge">Invention Patent</span>
    <div class="title">Phosphogypsum-based all-solid-waste hydraulic cementitious material and its preparation method and application</div>
    <div class="authors">X. Wang, X. Qin, Z. Zheng, <strong>Y. Wu</strong>, X. Li, Z. Liu, B. Hu, J. Liu, S. Zhu</div>
    <div class="venue"><em><strong>CN120590137A</strong>, 2025</em> <a class="article-link" href="https://patents.google.com/patent/CN120590137A/en" target="_blank" rel="noopener noreferrer">[Google Patents]</a></div>
    <p class="desc">China Invention Patent. Status: Published.</p>
  </div>
</div>

<div class='paper-box aligned-paper'>
  <div class='paper-box-image patent-figure'>
    <img class="patent-image" src="{{ '/personal_image/CN122899098A-preview.png' | relative_url }}" data-full-src="{{ '/personal_image/CN122899098A.png' | relative_url }}" alt="Notice of entry into substantive examination for 202610809438.7">
  </div>
  <div class='paper-box-text'>
    <span class="patent-inline-badge">Invention Patent</span>
    <div class="title">Full-depth phosphogypsum-based multi-source solid waste composite subgrade and pavement structure</div>
    <div class="authors">X. Qin, R. Luo, Z. Liu, S. Zhu, Z. Zhang, B. Hu, H. Liu, <strong>Y. Wu</strong>, F. Cao</div>
    <div class="venue"><em><strong>CN122899098A</strong>, 2026</em> <a class="article-link" href="https://patents.google.com/patent/CN122899098A/en" target="_blank" rel="noopener noreferrer">[Google Patents]</a></div>
    <p class="desc">China Invention Patent. Status: Published.</p>
  </div>
</div>

<div class='paper-box aligned-paper'>
  <div class='paper-box-image patent-figure'>
    <img class="patent-image" src="{{ '/personal_image/CN122748948A-preview.png' | relative_url }}" data-full-src="{{ '/personal_image/CN122748948A.png' | relative_url }}" alt="Notice of entry into substantive examination for 202610809442.3">
  </div>
  <div class='paper-box-text'>
    <span class="patent-inline-badge">Invention Patent</span>
    <div class="title">Phosphogypsum–blast furnace slag–steel slag cementitious material enhanced by CO₂ mineralization and preparation method thereof</div>
    <div class="authors">X. Qin, Z. Liu, J. Zhang, S. Zhu, J. Liu, B. Hu, H. Liu, <strong>Y. Wu</strong>, F. Cao</div>
    <div class="venue"><em><strong>CN122748948A</strong>, 2026</em> <a class="article-link" href="https://patents.google.com/patent/CN122748948A/en" target="_blank" rel="noopener noreferrer">[Google Patents]</a></div>
    <p class="desc">China Invention Patent. Status: Published.</p>
  </div>
</div>

<div class='paper-box aligned-paper'>
  <div class='paper-box-image patent-figure'>
    <img class="patent-image" src="{{ '/personal_image/CN223190347U.jpg' | relative_url }}" data-full-src="{{ '/personal_image/CN223190347U.jpg' | relative_url }}" alt="Venetian blind and adjusting mechanism patent image">
  </div>
  <div class='paper-box-text'>
    <span class="patent-inline-badge">Utility model Patent</span>
    <div class="title">Venetian blind and adjusting mechanism</div>
    <div class="authors">H. Chen, Z. Li, <strong>Y. Wu</strong>, J. Han, Z. Tang, Y. Wang, C. Li</div>
    <div class="venue"><em><strong>CN223190347U</strong>, 2025</em> <a class="article-link" href="https://patents.google.com/patent/CN223190347U/en" target="_blank" rel="noopener noreferrer">[Google Patents]</a></div>
    <p class="desc">China Utility model Patent. Status: Granted.</p>
  </div>
</div>

# 🔬 Research Experience {#research-experience}

<div class="exp-card experience-card">
  <div class="exp-content">
    <div class="exp-header">
      <h3 class="exp-role">Prof. Xiantao Qin&rsquo;s Group, Wuhan Polytechnic University</h3>
      <span class="exp-time">Wuhan, China</span>
    </div>

    <div class="exp-header exp-details">
      <p class="exp-desc"><strong>Research Assistant</strong></p>
      <span class="exp-time">February 2024 – Present</span>
    </div>

    <div class="research-task-list">
      <div class="research-task">
        <div class="research-task-marker">[1] -&gt;</div>
        <div class="research-task-title">Modifying solid waste precursors through thermal treatment:</div>
        <p class="research-task-detail">Calcined phosphogypsum at 150&ndash;800 &deg;C in a muffle furnace to remove P/F impurities and transform gypsum phases.</p>
        <p class="research-task-detail">Conducted measurements of PG whiteness, density, pH, and particle size distribution under varied temperatures.</p>
      </div>

      <div class="research-task">
        <div class="research-task-marker">[2] -&gt;</div>
        <div class="research-task-title">Tailoring alkali-activated solid waste cementitious composites:</div>
        <p class="research-task-detail">Formulated solid-waste-based mix designs for high-performance alkali-activated cementitious composites.</p>
        <p class="research-task-detail">Integrated XRD, TG-DTG, and FTIR analyses to characterize hydration product evolution and phase assemblage.</p>
        <p class="research-task-detail">Identified a steel slag-assisted microcrack-sealing mechanism governing strength and water resistance enhancement.</p>
        <p class="research-task-detail">Benchmarked binder sustainability against OPC and CSA cement using CO<sub>2</sub> emission, energy, and cost metrics.</p>
      </div>

      <div class="research-task">
        <div class="research-task-marker">[3] -&gt;</div>
        <div class="research-task-title">Carbonating solid waste precursors for CO<sub>2</sub> mineralization and sequestration:</div>
        <p class="research-task-detail">Developed an ambient-condition aqueous carbonation method for efficient CO<sub>2</sub> mineralization of steel slag.</p>
        <p class="research-task-detail">Quantified phase assemblage, CO<sub>2</sub> uptake, and particle size using QXRD Rietveld, TG, and laser diffraction.</p>
        <p class="research-task-detail">Characterized carbonation product nucleation and growth processes using FTIR and SEM-EDS evidence.</p>
        <p class="research-task-detail">Established how carbonated steel slag enhanced the strength and water resistance of PG-GGBS binders.</p>
      </div>

      <div class="research-task">
        <div class="research-task-marker">[4] -&gt;</div>
        <div class="research-task-title">Enhancing water resistance of solid waste binders through chemical modification:</div>
        <p class="research-task-detail">Tuned solid-waste binder gel chemistry using NaAlO<sub>2</sub> as a dual Al-Na source to enhance water resistance.</p>
        <p class="research-task-detail">Quantified gel type proportions and transformation pathways through <sup>29</sup>Si NMR spectral deconvolution analysis.</p>
        <p class="research-task-detail">Proposed and validated a gel transformation coefficient for evaluating water resistance in solid waste binders.</p>
      </div>

      <div class="research-task">
        <div class="research-task-marker">[5] -&gt;</div>
        <div class="research-task-title">Modeling long-term degradation of solid waste concrete under water exposure:</div>
        <p class="research-task-detail">Designed an accelerated sulfate leaching protocol to simulate water resistance degradation under wet&ndash;dry cycling.</p>
        <p class="research-task-detail">Built a COMSOL transport model to project sulfate migration and leaching depth evolution over 360 cycles.</p>
        <p class="research-task-detail">Validated the model using 90 accelerated sulfate leaching cycles and correlated leaching depth with strength loss.</p>
      </div>
    </div>
  </div>
</div>

# 💼 Industry Experience {#work-experience}

<div class="exp-card experience-card">
  <div class="exp-content">
    <div class="exp-header">
      <h3 class="exp-role">Hubei Juhai Environment Technology Co., Ltd.</h3>
      <span class="exp-time">Xiaogan, China</span>
    </div>

    <div class="exp-header exp-details">
      <p class="exp-desc"><strong>Assistant Research Fellow</strong></p>
      <span class="exp-time">July – August 2024</span>
    </div>

    <ul class="exp-desc exp-bullets">
      <li>Collected phosphogypsum from multiple storage yards and conducted pollutant testing for industrial evaluation.</li>
      <li>Conducted on-site testing of solid waste road materials for engineering application and feasibility assessment.</li>
    </ul>
  </div>
</div>

# 💻 Funded Project Participation {#projects}

<div class='paper-box compact-info-card'>
  <div class='paper-box-text'>
    <div class="title">Hubei provincial technological innovation program</div>
    <p class="desc">Key technologies for preparing green cementitious materials from phosphogypsum in synergy with multi-source solid wastes and industrial demonstration of multi-scenario applications, <strong>Grant No. 2025BCB081</strong>, PI: Prof. Xiantao Qin.</p>
  </div>
</div>

<div class='paper-box compact-info-card'>
  <div class='paper-box-text'>
    <div class="title">Hubei provincial department of education science and technology plan project</div>
    <p class="desc">Multi-objective optimization and long-term performance evolution simulation of high-belite low-carbon phosphogypsum based multi-source solid waste cementitious materials, <strong>Grant No. D20251706</strong>, PI: Prof. Xiantao Qin.</p>
  </div>
</div>

# 🏆 Honors and Awards {#honors-awards}

<div class="awards-list">
  <div class="award-row">
    <div class="award-year">2025</div>
    <div class="award-title">Academic merit scholarship, Wuhan Polytechnic University</div>
    <div class="award-result">Third Class</div>
  </div>

  <div class="award-row">
    <div class="award-year">2025</div>
    <div class="award-title">2025 China youth Sci-Tech innovation open challenge, the 19th &ldquo;Challenge Cup&rdquo; national college student extracurricular academic and technological works competition</div>
    <div class="award-result">Second Prize</div>
  </div>

  <div class="award-row">
    <div class="award-year">2025</div>
    <div class="award-title">The 11th international BIM graduation design innovation competition for higher education institutions</div>
    <div class="award-result">Second Prize</div>
  </div>

  <div class="award-row">
    <div class="award-year">2024</div>
    <div class="award-title">The 13th Hubei &ldquo;Challenge Cup&rdquo; college student entrepreneurship plan competition</div>
    <div class="award-result">Second Prize</div>
  </div>

  <div class="award-row">
    <div class="award-year">2024</div>
    <div class="award-title">The 7th Hubei &ldquo;My Dream&ndash;Chutian Makers&rdquo; competition, China international college students&rsquo; innovation competition</div>
    <div class="award-result">Bronze Award</div>
  </div>
</div>

# 📋 Academic Service {#academic-service}

## Journal Peer Review {#journal-peer-review}

<p>
  <span class="peer-review-title">Low-carbon Materials and Green Construction</span>
  <span class="peer-review-metrics">(ESCI, IF=4.0, JCR&nbsp;Q1)</span>
</p>
