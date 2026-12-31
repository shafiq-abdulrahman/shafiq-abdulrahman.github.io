---
permalink: /
title: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<style>
/* Homepage — scoped to avoid changing the surrounding Jekyll theme */
.ab-home {
  --ab-ink: #202b36;
  --ab-muted: #465565;
  --ab-accent: #245c75;
  --ab-rule: #d4dce3;
  --ab-serif: Georgia, "Times New Roman", serif;
  --ab-sans: system-ui, -apple-system, "Segoe UI", sans-serif;
  color: var(--ab-ink);
  font-family: var(--ab-sans);
  font-size: 0.94rem;
  line-height: 1.75;
}
.ab-home *, .ab-home *::before, .ab-home *::after { box-sizing: border-box; }
.ab-home a { color: var(--ab-accent); text-underline-offset: 3px; }
.ab-home a:focus-visible, .ab-home summary:focus-visible {
  outline: 2px solid var(--ab-accent);
  outline-offset: 4px;
}

/* Banner and introduction */
.ab-home .ab-top-image { margin: 0 0 26px; }
.ab-home .ab-top-image img { display: block; width: 100%; height: auto; border-radius: 0; }
/* Introduction: text on the left, diagram on the right */
.ab-home .ab-hero {
  display: grid;
  grid-template-columns: minmax(0, 1fr) clamp(180px, 34%, 240px);
  align-items: center;
  gap: 24px;
  padding: 0 0 25px;
}
.ab-home .ab-hero-text { min-width: 0; overflow-wrap: anywhere; }
.ab-home .ab-hero-venn {
  display: block;
  width: 100%;
  max-width: 240px;
  min-width: 0;
  margin: 0;
  padding: 0;
  justify-self: end;
}
.ab-home .ab-hero-venn img {
  display: block;
  width: 100%;
  max-width: 100%;
  height: auto;
  margin: 0 auto;
  padding: 0;
  object-fit: contain;
  border: 0;
  border-radius: 0;
  box-shadow: none;
  background: transparent;
}
.ab-home .ab-hero-venn figcaption {
  display: block;
  width: 100%;
  margin: 8px 0 0;
  padding: 0;
  font: 400 0.72rem/1.5 var(--ab-sans);
  color: var(--ab-muted);
  text-align: center;
}
.ab-home .ab-title {
  margin: 0 0 6px;
  font-family: var(--ab-serif);
  font-size: clamp(1rem, 1.6vw, 1.25rem);
  font-weight: 600;
  line-height: 1.3;
  letter-spacing: -0.025em;
  color: var(--ab-ink);
  border: 0;
  padding: 0;
}
.ab-home .ab-subtitle { margin: 0 0 12px; color: var(--ab-muted); font-size: 0.98rem; }

/* Typewriter: visible fallback and reduced-motion support */
.ab-home #typewriter-container { margin: 16px 0 0; min-height: 1.6em; }
.ab-home #typewriter {
  font: 500 0.86rem/1.6 "Courier New", monospace;
  color: var(--ab-accent);
}
.ab-home #typewriter.is-typing::after {
  content: "|";
  margin-left: 2px;
  animation: ab-cursor 1.1s step-end infinite;
}
@keyframes ab-cursor { 50% { opacity: 0; } }
@media (prefers-reduced-motion: reduce) {
  .ab-home #typewriter.is-typing::after { animation: none; }
}

/* Research */
.ab-home .ab-section {
  border-top: 1px solid var(--ab-rule);
  margin: 0 0 30px;
  padding: 26px 0 0;
}
.ab-home .ab-section-head { margin: 0 0 14px; }
.ab-home .ab-section-title {
  font: 500 clamp(1.35rem, 2.5vw, 1.7rem)/1.3 var(--ab-serif);
  letter-spacing: -0.02em;
  color: var(--ab-ink);
  border: 0;
  padding: 0;
  margin: 0 0 8px;
}

.ab-home .ab-research-subtitle {
  font-family: var(--ab-sans);
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--ab-accent);
  letter-spacing: 0.01em;
  margin: 0 0 12px;
}

.ab-home .ab-section-note { margin: 0; color: var(--ab-muted); max-width: 70ch; font-size: 0.9rem; }
.ab-home .ab-research-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0 24px;
  margin: 10px 0 0;
}
.ab-home .ab-research-item {
  display: flex;
  align-items: center;
  gap: 16px;
  min-width: 0;
  padding: 18px 0;
  border-bottom: 1px solid var(--ab-rule);
}
.ab-home .ab-research-icon {
  display: block;
  width: 86px;
  height: 76px;
  flex: 0 0 86px;
  object-fit: contain;
  object-position: center;
  filter: saturate(0.72);
  border-radius: 5px;
  background: #fff;
  margin: 0;
}
.ab-home .ab-research-content { min-width: 0; }
.ab-home .ab-research-content h3 {
  color: var(--ab-ink);
  font: 700 0.96rem/1.4 var(--ab-sans);
  margin: 0 0 4px;
  padding: 0;
  border: 0;
}
.ab-home .ab-research-content p { font-size: 0.85rem; line-height: 1.6; color: var(--ab-muted); margin: 0; }

/* Quiet supporting information */
.ab-home .ab-notes { display: grid; gap: 17px; margin: 24px 0 0; }
.ab-home .ab-note { display: grid; grid-template-columns: 126px minmax(0, 1fr); gap: 12px; align-items: baseline; }
.ab-home .ab-note h3 {
  color: var(--ab-accent);
  font: 700 0.76rem/1.5 var(--ab-sans);
  letter-spacing: 0.035em;
  text-transform: uppercase;
  margin: 0;
  padding: 0;
  border: 0;
}
.ab-home .ab-note p { margin: 0; color: var(--ab-muted); font-size: 0.84rem; line-height: 1.7; }

/* Biography */
.ab-home .ab-about p {
  color: var(--ab-ink);
  font-size: 0.94rem;
  line-height: 1.8;
  margin: 0 0 14px;
}
.ab-home .ab-about p:last-child { margin-bottom: 0; }

/* Academic journey */
.ab-home .ab-timeline { display: grid; gap: 24px; }
.ab-home .ab-timeline-item {
  border-left: 2px solid var(--ab-rule);
  padding: 0 0 0 18px;
}
.ab-home .ab-timeline-title {
  font-size: 1rem;
  font-weight: 700;
  color: var(--ab-ink);
  line-height: 1.45;
}
.ab-home .ab-timeline-meta {
  color: var(--ab-accent);
  font-size: 0.85rem;
  font-weight: 500;
  margin: 3px 0 9px;
}
.ab-home .ab-timeline-item ul {
  color: var(--ab-muted);
  padding-left: 1.2em;
  margin: 0;
  font-size: 0.88rem;
  line-height: 1.7;
}
.ab-home .ab-timeline-item li + li { margin-top: 4px; }

/* Professional highlights — native, accessible collapsible sections */
.ab-home details { border-bottom: 1px solid var(--ab-rule); margin: 0; }
.ab-home summary {
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  padding: 14px 0;
  color: var(--ab-ink);
  font-size: 0.94rem;
  font-weight: 600;
  list-style: none;
}
.ab-home summary::-webkit-details-marker { display: none; }
.ab-home summary::after {
  content: "+";
  color: var(--ab-accent);
  font-size: 1.2rem;
  font-weight: 400;
  line-height: 1;
  flex-shrink: 0;
}
.ab-home details[open] > summary::after { content: "−"; }
.ab-home summary:hover { color: var(--ab-accent); }
.ab-home .ab-details-body {
  padding: 0 0 18px 12px;
  color: var(--ab-muted);
  font-size: 0.88rem;
  line-height: 1.7;
  overflow-wrap: anywhere;
}
.ab-home .ab-details-body ul { margin: 0; padding-left: 1.25em; }
.ab-home .ab-details-body li + li { margin-top: 6px; }
.ab-home .ab-details-body li ul { margin-top: 6px; }
.ab-home .ab-details-body .ab-detail-group {
  font: 600 0.78rem/1.5 var(--ab-sans);
  letter-spacing: 0.045em;
  text-transform: uppercase;
  color: var(--ab-accent);
  margin: 4px 0 10px;
  padding: 0;
  border: 0;
}
.ab-home .ab-details-body ul + .ab-detail-group {
  border-top: 1px solid var(--ab-rule);
  margin-top: 18px;
  padding-top: 13px;
}
.ab-home .ab-membership-banner { margin: 28px 0 0; }
.ab-home .ab-membership-banner img {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 0;
}

/* Responsive layout */
@media (max-width: 720px) {
  .ab-home .ab-hero { grid-template-columns: minmax(0, 1fr); gap: 16px; }
  .ab-home .ab-hero-venn { max-width: 240px; justify-self: center; }
  .ab-home .ab-research-grid { grid-template-columns: 1fr; }
  .ab-home .ab-research-item { padding: 14px 0; }
}
@media (max-width: 480px) {
  .ab-home .ab-note { grid-template-columns: 1fr; gap: 4px; }
  .ab-home .ab-research-icon { width: 72px; height: 64px; flex-basis: 72px; }
}
/* The Jekyll sidebar may narrow the homepage even on desktop. */
@supports (container-type: inline-size) {
  .ab-home { container-type: inline-size; }
  @container (max-width: 500px) {
    .ab-home .ab-hero { grid-template-columns: minmax(0, 1fr); gap: 16px; }
    .ab-home .ab-hero-venn { justify-self: center; }
    .ab-home .ab-research-grid { grid-template-columns: minmax(0, 1fr); }
  }
}
/* Keep readable dark text on the site's white background.
   Do not infer the website theme from the OS color scheme. */
</style>

<div class="ab-home">
  <div class="ab-top-image">
    <img src="{{ '/images/im3.png' | relative_url }}" alt="Shafiq Abdul Rahman">
  </div>

  <section class="ab-hero" aria-labelledby="ab-intro-title">
    <div class="ab-hero-text">
      <h1 class="ab-title" id="ab-intro-title">
        Applied Mathematics &times; Neuroscience
      </h1>
      <p class="ab-research-subtitle">
        Theoretical and Computational Neuroscience
      </p>
      <p class="ab-subtitle">
        PhD researcher at <a href="https://www.math.uh.edu/~josic/" target="_blank" rel="noopener noreferrer">Dr. Krešo's lab</a>, University of Houston
      </p>
      <div id="typewriter-container">
        <div id="typewriter">Check out my current projects in the Projects section...</div>
      </div>
    </div>

    <figure class="ab-hero-venn">
      <img src="{{ '/images/im33.png' | relative_url }}"
           alt="Venn diagram of applied mathematics, neuroscience, and machine learning, showing theoretical neuroscience, computational neuroscience, statistical learning, and NeuroAI."
           decoding="async">
    </figure>
  </section>

  <section class="ab-section" aria-labelledby="ab-research-title">
    <div class="ab-section-head">
      <h2 class="ab-section-title" id="ab-research-title">Research Interests</h2>
      <p class="ab-section-note">
        My research interests connect mathematical modelling with neural computation, population-level representations, and data-driven analysis.
      </p>
    </div>

    <div class="ab-research-grid">
      <article class="ab-research-item">
        <img src="{{ '/images/n4.png' | relative_url }}" alt="" class="ab-research-icon" loading="lazy">
        <div class="ab-research-content">
          <h3>Neural Representation</h3>
          <p>Geometry, neural manifolds</p>
        </div>
      </article>
      <article class="ab-research-item">
        <img src="{{ '/images/n3.png' | relative_url }}" alt="" class="ab-research-icon" loading="lazy">
        <div class="ab-research-content">
          <h3>Neural Dynamics</h3>
          <p>Neural circuit modelling and stochastic processes</p>
        </div>
      </article>
      <article class="ab-research-item">
        <img src="{{ '/images/n2.png' | relative_url }}" alt="" class="ab-research-icon" loading="lazy">
        <div class="ab-research-content">
          <h3>Neural Data Analysis</h3>
          <p>Bayesian inference and statistics</p>
        </div>
      </article>
      <article class="ab-research-item">
        <img src="{{ '/images/n1.png' | relative_url }}" alt="" class="ab-research-icon" loading="lazy">
        <div class="ab-research-content">
          <h3>Machine Learning &amp; AI</h3>
          <p>Artificial intelligence and neural computation</p>
        </div>
      </article>
    </div>

    <div class="ab-notes">
      <div class="ab-note">
        <h3>On my desk right now</h3>
        <p>Neural representation &middot; Neuroscience (BIOL) &middot; Artem's Neuro playlist &middot; Brain Facts (SfN)</p>
      </div>
      <div class="ab-note">
        <h3>Completed coursework</h3>
        <p>Cognitive Neuroscience (PSYC) &middot; Probability &middot; Statistics &middot; Bayesian Statistics &middot; Numerical Analysis &middot; Math in Data Science</p>
      </div>
    </div>
  </section>

<!-- =========================================================
     ABOUT
========================================================= -->
<section class="ab-section ab-about" aria-labelledby="ab-about-title">
  <div class="ab-section-head">
    <h2 class="ab-section-title" id="ab-about-title">A little about me</h2>
  </div>

  <p>
    Hi! I’m <strong>Abdul Rahman</strong>, a.k.a. <strong>Shafiq</strong>, and I often go by <strong>A.B.</strong>
    <em>(/eɪ biː/)</em> (whatever sticks 😄).  I'm glad you're taking the time to read this rather than simply scrolling past. 
  </p>

  <p>
  I’m an applied mathematics and neuroscience enthusiast. My interests lie 
  at the intersection of neural representation, stochastic processes, Bayesian 
  inference, neural dynamics, neural data analysis, and deep learning.
  Simply put, I enjoy using mathematics and computation to understand how 
  the brain works.
</p>

<p>
  Before beginning my PhD, I completed my Master's in Mathematics at
  <a href="https://www.iitm.ac.in/" target="_blank" rel="noopener noreferrer">IIT Madras</a>.
  My earlier research interests included limit-order-book modelling, 
  stochastic processes, machine learning, agent-based simulations, 
  reinforcement learning, and time-series analysis in financial markets.
</p>

<p>
  Yes, I transitioned from quantitative finance to neuroscience research.
  Along the way, I realized that financial gain alone was not what I wanted 
  to dedicate my career to. I wanted my research to serve a larger purpose 
  and contribute, even in a small way, to easing human suffering. 
  To me, research is more than a job: it’s a human imperative.
</p>

<p>
  Sounds a little nerdy, perhaps? But I have a life outside research too 
  (my brain deserves a break sometimes!). I enjoy photography, fitness, 
  football, chess, occasional drawing, and watching movies that make me 
  think or laugh.
</p>

<p>
  Always happy to connect, exchange ideas, or collaborate, especially 
  if you’re into math, tech, neuroscience, or interesting problems 
  worth thinking about :)
</p>

</section>

<!-- =========================================================
     ACADEMIC BACKGROUND
========================================================= -->

<section class="ab-section" aria-labelledby="ab-academic-title">
  <div class="ab-section-head">
    <h2 class="ab-section-title" id="ab-academic-title">Academic journey</h2>
  </div>

  <div class="ab-timeline">

    <div class="ab-timeline-item">
      <div class="ab-timeline-title">M.Sc. in Mathematics</div>
      <div class="ab-timeline-meta">IIT Madras · 2022–2024</div>
      <ul>
        <li>Master’s thesis: Technical Analysis in Mathematical Finance</li>
        <li>Institute Merit Scholarship recipient</li>
        <li>
          Coursework included stochastic calculus in finance, stochastic processes,
          probability and measure theory, mathematical finance, applied statistics,
          differential equations, functional analysis, and data visualization.
        </li>
      </ul>
    </div>

    <div class="ab-timeline-item">
      <div class="ab-timeline-title">B.Sc. in Mathematics</div>
      <div class="ab-timeline-meta">Government Arts College, Coimbatore · 2018–2021</div>
      <ul>
        <li>Undergraduate project: Linear Algebra and its Applications in Machine Learning</li>
        <li>Minor coursework in Physics and Statistics</li>
        <li>First Rank Holder · Gold Medalist</li>
      </ul>
    </div>

  </div>
</section>

<!-- =========================================================
     PROFESSIONAL DETAILS
========================================================= -->

<section class="ab-section" aria-labelledby="ab-professional-title">
  <div class="ab-section-head">
    <h2 class="ab-section-title" id="ab-professional-title">Professional highlights</h2>
  </div>

  <details>
    <summary>Professional Memberships</summary>
    <div class="ab-details-body">
      <ul>
        <li>Organization for Computational Neurosciences (OCNS), Student Member</li>
        <li>Society for Industrial and Applied Mathematics (SIAM), Student Member / UH Student Chapter</li>
        <li>Institute of Mathematical Statistics (IMS), Student Member</li>
        <li>American Mathematical Society (AMS), Student Member</li>
        <li>Society of Mathematical Biology (SMB), Student Member</li>
        <li>IEEE, Graduate Student Member
          <ul>
            <li>Computational Intelligence Society</li>
            <li>Computer Society</li>
            <li>IEEE Brain Technical Community</li>
          </ul>
        </li>
      </ul>
    </div>
  </details>

  <details>
    <summary>Honors &amp; Awards</summary>
    <div class="ab-details-body">
      <h3 class="ab-detail-group">PhD</h3>
      <ul>
        <li><b>2026:</b> NSM Alumni Association (Eckhard Pfeifer/Carolyn Farb) Scholarship, University of Houston Alumni Association Foundation (UHAAF), 2026–2027 Academic Year</li>

      </ul>
      <h3 class="ab-detail-group">Master's &amp; Undergraduate</h3>
      <ul>
        <li><b>2025:</b> Qualified CSIR NET, JRF — Eligible to be Assistant Professor in India</li>
        <li><b>2024:</b> Qualified Graduate Aptitude Test in Engineering (GATE)</li>
        <li><b>2022:</b> All India Rank 196 in IIT-JAM (among 12,716 mathematics aspirants)</li>
        <li><b>2021:</b> Rank 1, Department of Mathematics, Government Arts College, Coimbatore</li>
        <li><b>2018:</b> District Runner, Mathematics Model Exam, CSI College of Engineering, Nilgiris, India</li>
        <li><b>2018:</b> Rank 1, Young Ramanujam of School Award, Dhanish Ahmed Institute of Engineering, Coimbatore</li>
        <li><b>2016:</b> Nilgiri District Achiever, Tamil Nadu School Associations</li>
        <li><b>2016:</b> Kaitlyn Jeyaraj &amp; Bryan Wood Cash Award for Centum in Mathematics</li>
      </ul>
    </div>
  </details>

  <details>
    <summary>Talks &amp; Presentations</summary>
    <div class="ab-details-body">
      <h3 class="ab-detail-group">Master's &amp; Undergraduate</h3>
      <ul>
        <li><b>June 2024:</b> Contributory lectures on “Gaussian Functions, Errors and Stirling’s Approximations” — Summer Workshop on Pure Mathematics</li>
        <li><b>April 2024:</b> Presented “Itô's Rule” proof under Prof. Neelesh Upadhye, IIT Madras — Mathematical Finance</li>
        <li><b>Feb 2024:</b> Presented approximation of a class of functions by simple functions using convolution and measure theory under Prof. Barun Sarkar, IIT Madras</li>
        <li><b>Feb 2024:</b> Seminar on “Itô's Integration” for research scholars under Prof. Barun Sarkar, IIT Madras</li>
        <li><b>May 2023:</b> Seminar on “GCD over Euclidean Domains” — Mathematics Training and Talent Search Programme, IIT Madras</li>
        <li><b>May 2022:</b> Co-led discussion on “Significance of Eigenvalues and Eigenvectors” with Dr. Saranya, Government Arts College, Coimbatore</li>
      </ul>
    </div>
  </details>

<details>
  <summary>Workshops &amp; Conferences</summary>

  <div class="ab-details-body">
    <h3 class="ab-detail-group">PhD</h3>
      <ul>
       <li>
        <b>2026:</b> Probabilistic Inference in Neuroscience - Workshop at NITMB, Chicago (Nov 2–4)
      </li>
      <li>
        <b>2026:</b> Summer School on Stochastic Dynamics and Persistence in Biology,
        Texas A&amp;M (Jun 21–27)
      </li>

      </ul>
      <h3 class="ab-detail-group">Master's &amp; Undergraduate</h3>
      <ul>

      <li>
        <b>2024:</b> Mini Course on Markov Chains by Prof. Manjunath Krishnapur,
        IISc Bangalore
      </li>

      <li>
        <b>2024:</b> International FDP on Financial Mathematics, SPDE Theory,
        and Mathematical Modeling - VIT AP University
      </li>

      <li>
        <b>2024:</b> International Conference on Stochastic Calculus &amp; Applications
        to Finance - King’s College London &amp; IIT Madras
      </li>

      <li>
        <b>2024:</b> Workshop on Valuation of Equity Options using the
        Black–Scholes Model - IIQF
      </li>

      <li>
        <b>2024:</b> Python in Finance &amp; Open Range Breakout Strategy Workshop -
        StockGro at IIT Madras
      </li>

      <li>
        <b>2024:</b> Statistical Modeling &amp; Quant Challenge -
        Millennium Investment Management, IIT Madras
      </li>

      <li>
        <b>2024:</b> Advanced Training School on PDEs &amp; MATLAB -
        K. J. Somaiya College, Mumbai
      </li>

      <li>
        <b>2023:</b> One-month Summer School integrating Linear Algebra,
        Probability, Markov Chains, and Differential Equations - IIT Madras
      </li>

      <li>
        <b>2023:</b> MTTS Programme - Linear Algebra, Complex Analysis,
        Topology, Module &amp; Ring Theory, IIT Madras
      </li>

      <li>
        <b>2023:</b> Mathematics In-house Symposium - IIT Madras
      </li>

      <li>
        <b>2022:</b> National Conference on Computational Mathematics -
        NIT Puducherry
      </li>

      <li>
        <b>2022:</b> Workshop on Nonlinear Phenomena in Mathematical Biology -
        IIITM Gwalior
      </li>

      <li>
        <b>2021:</b> NPTEL Modern Algebra Course -
        Madurai Kamaraj University
      </li>

      <li>
        <b>2021:</b> KLA Workshop on AI &amp; HPC in Semiconductor Manufacturing —
        IIT Madras
      </li>

      <li>
        <b>2020:</b> Initiation into Linear Algebra —
        International Workshop, Mar Thoma College
      </li>

      <li>
        <b>2020:</b> Vedic Mathematics &amp; Foundations —
        Government Arts College, Coimbatore
      </li>
    </ul>
  </div>
</details>

  <details>
    <summary>Entrepreneurial &amp; Extracurricular Activities</summary>
    <div class="ab-details-body">
      <ul>
        <li><b>Professional Coaching - Theory &amp; Thought:</b> Guided thinking and mentorship in Mathematics and Statistics for graduate learners (Jun 2025–Present)</li>
        <li><b>Organizer &amp; Initiator:</b> Weekly Student Seminar Series, Department of Mathematics, IIT Madras (Nov 2023–May 2024)</li>
        <li><b>Student Chief Coordinator:</b> MTTS Programme, IIT Madras (May 2023) Facilitated 150+ students</li>
        <li><b>Super Coordinator:</b> FORAYS 23, IIT Madras (Feb 2023), Annual mathematics fest</li>
        <li><b>Founder:</b> SMART CART OFFICIAL, Online art &amp; craft studio (Jan 2019–Jun 2025)</li>
        <li><b>Photographer:</b> EYES OF ABDUL, Photography &amp; videography portfolio</li>
      </ul>
    </div>
  </details>

  <details>
  <summary>CV / Resume (Updated Fall 2026)</summary>
  <div class="ab-details-body">
    <ul>
      <li>
        <a href="https://drive.google.com/file/d/1KkIPecSBJa8i_NeCkTnuej2UcAHOcUbr/view?usp=sharing"
           target="_blank"
           rel="noopener noreferrer">
          <b>Curriculum Vitae</b>
        </a>
      </li>
    </ul>
  </div>
</details>

<div class="ab-membership-banner">
  <img src="{{ '/images/mem3.png' | relative_url }}"
       alt="Professional societies and research communities of interest"
       loading="lazy">
</div>

</section>

</div>

{% raw %}
<script>
(function () {
  const el = document.getElementById("typewriter");
  if (!el || window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;
  const text = el.textContent.trim();
  el.textContent = "";
  el.classList.add("is-typing");
  let i = 0;
  function type() {
    if (i < text.length) {
      el.textContent += text.charAt(i++);
      setTimeout(type, 28);
    } else {
      el.classList.remove("is-typing");
    }
  }
  type();
})();
</script>
{% endraw %}
