---
layout: splash
title: "CompNeuro"
permalink: /neuroscience/
author_profile: true
---

<div class="cn">

<!-- ================= HERO ================= -->

<section class="cn-hero">
  <div class="cn-hero-text">
    <p class="cn-eyebrow">CURRENT RESEARCH</p>
    <h1>Computational Neuroscience</h1>
    <p class="cn-lead">
      Mathematical models of neural circuits, neural representation,
      dynamical systems, and stochastic neural computation.
    </p>
    <ul class="cn-tags">
      <li>Neural Circuits</li>
      <li>Dynamical Systems</li>
      <li>Neural Geometry</li>
      <li>Modeling</li>
    </ul>
    <nav class="cn-jump" aria-label="On this page">
      <a href="#learning-framework">Learning framework</a>
      <a href="#resource-hub">Resource hub</a>
      <a href="#ai-people">People in AI</a>
    </nav>
  </div>

  <video class="cn-video" autoplay muted loop playsinline preload="auto"
         aria-label="Computational neuroscience visualization">
    <source src="{{ '/images/cns.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support HTML5 video.
  </video>
</section>


<!-- ================= LEARNING FRAMEWORK ================= -->

<section class="cn-section" id="learning-framework" data-tabs>
  <p class="cn-eyebrow">LEARNING</p>
  <h2>Framework</h2>

  <div class="cn-areas" role="tablist" aria-label="Computational neuroscience areas">
    <button type="button" class="cn-area" role="tab" id="tab-dynamics" aria-controls="dynamics" aria-selected="true">Neural Dynamics &amp; Circuit Modeling</button>
    <button type="button" class="cn-area" role="tab" id="tab-geometry" aria-controls="geometry" aria-selected="false" tabindex="-1">Neural Representations &amp; Geometry</button>
    <button type="button" class="cn-area" role="tab" id="tab-coding" aria-controls="coding" aria-selected="false" tabindex="-1">Neural Coding &amp; Probabilistic Inference</button>
    <button type="button" class="cn-area" role="tab" id="tab-methods" aria-controls="methods" aria-selected="false" tabindex="-1">Neural Data Analysis &amp; Machine Learning</button>
  </div>

  <div class="cn-panel" id="dynamics" role="tabpanel" aria-labelledby="tab-dynamics">
    <h3>Neural Dynamics and Circuit Modeling</h3>
    <p class="cn-question">How does neural activity evolve over time, and how do neural circuits generate computations?</p>
    <div class="cn-topics">
      <details>
        <summary>Dynamical Systems</summary>
        <p>ODEs, SDEs, linear and nonlinear dynamics, fixed points, stability, bifurcations, oscillations, chaos.</p>
      </details>
      <details>
        <summary>Attractor Networks</summary>
        <p>Point, continuous, ring, torus and bump attractors; Hopfield networks.</p>
      </details>
      <details>
        <summary>Recurrent Neural Networks</summary>
        <p>Vanilla RNNs, continuous-time RNNs, gated RNNs (GRU/LSTM), low-rank, task-trained and spiking RNNs.</p>
      </details>
      <details>
        <summary>Biophysical Neuron Models</summary>
        <p>Hodgkin-Huxley, integrate-and-fire, Izhikevich, conductance-based and compartmental models.</p>
      </details>
      <details>
        <summary>Neural Circuit and Population Models</summary>
        <p>Wilson-Cowan models, excitation-inhibition networks, balanced networks, mean-field theory, neural mass and neural field models.</p>
      </details>
      <details>
        <summary>Learning and Plasticity</summary>
        <p>Hebbian learning, STDP, homeostatic plasticity, reward-modulated learning and adaptation.</p>
      </details>
      <details>
        <summary>Advanced Dynamical Methods</summary>
        <p>Koopman operators, dynamic mode decomposition, system identification, control theory, observability and controllability.</p>
      </details>
    </div>
  </div>

  <div class="cn-panel" id="geometry" role="tabpanel" aria-labelledby="tab-geometry" hidden>
    <h3>Neural Representations and Geometry</h3>
    <p class="cn-question">How is information structured and organized in neural population activity?</p>
    <div class="cn-topics">
      <details>
        <summary>Neural Population Representations</summary>
        <p>Population state spaces, mixed selectivity, distributed representations and neural trajectories.</p>
      </details>
      <details>
        <summary>Representational Dimensionality</summary>
        <p>Intrinsic and effective dimensionality, latent representations, dimensionality expansion and compression.</p>
      </details>
      <details>
        <summary>Neural Manifold Geometry</summary>
        <p>Neural manifolds, differential and Riemannian geometry, curvature, geodesics and manifold alignment.</p>
      </details>
      <details>
        <summary>Topology of Neural Activity</summary>
        <p>Homology, cohomology, Betti numbers, persistent homology and cohomology, ring and torus topology.</p>
      </details>
      <details>
        <summary>Representational Similarity</summary>
        <p>RSA, representational distances, CCA-based alignment, cross-condition generalization and invariance.</p>
      </details>
      <details>
        <summary>Geometry of Neural Computation</summary>
        <p>Coding and null spaces, orthogonality, rotational dynamics, manifold capacity, untangling and linear separability.</p>
      </details>
      <details>
        <summary>High-Dimensional Geometry</summary>
        <p>Random projections, random matrix theory, concentration of measure and geometric classification theory.</p>
      </details>
    </div>
  </div>

  <div class="cn-panel" id="coding" role="tabpanel" aria-labelledby="tab-coding" hidden>
    <h3>Neural Coding and Probabilistic Inference</h3>
    <p class="cn-question">How do neural systems encode, decode and use information under uncertainty?</p>
    <div class="cn-topics">
      <details>
        <summary>Neural Coding Principles</summary>
        <p>Rate, temporal, population, sparse and distributed coding; tuning curves and receptive fields.</p>
      </details>
      <details>
        <summary>Neural Encoding Models</summary>
        <p>LN/LNP models, GLMs, Poisson and point-process encoding, spike-history models.</p>
      </details>
      <details>
        <summary>Neural Decoding</summary>
        <p>Bayesian, maximum-likelihood, MAP, linear and population decoding.</p>
      </details>
      <details>
        <summary>Information Theory</summary>
        <p>Entropy, mutual information, Fisher information, Cramér-Rao bounds and efficient coding.</p>
      </details>
      <details>
        <summary>Bayesian and Probabilistic Inference</summary>
        <p>Bayesian estimation, graphical models, variational inference, sampling and predictive coding.</p>
      </details>
      <details>
        <summary>Probabilistic Neural Representations</summary>
        <p>Probabilistic population codes (PPCs), distributed distributional codes (DDCs), sampling-based codes, uncertainty and posterior representations.</p>
      </details>
      <details>
        <summary>Sequential Inference and Decision-Making</summary>
        <p>HMMs, Kalman and particle filters, drift-diffusion models, evidence accumulation and POMDPs.</p>
      </details>
      <details>
        <summary>Normative Neural Computation</summary>
        <p>Efficient coding, information bottleneck, optimal estimation, Bayesian decision theory and active inference.</p>
      </details>
    </div>
  </div>

  <div class="cn-panel" id="methods" role="tabpanel" aria-labelledby="tab-methods" hidden>
    <h3>Neural Data Analysis and Machine Learning Methods</h3>
    <p class="cn-question">Mathematical, statistical and computational tools for analyzing, modeling and predicting neural activity.</p>
    <div class="cn-topics">
      <details>
        <summary>Probability and Statistical Methods</summary>
        <p>Probability distributions, MLE/MAP, hypothesis testing, bootstrap, permutation tests and cross-validation.</p>
      </details>
      <details>
        <summary>Spike-Train and Neural Data Analysis</summary>
        <p>PSTHs, firing rates, spike-count statistics, Fano factor, correlations and spike sorting.</p>
      </details>
      <details>
        <summary>Dimensionality Reduction</summary>
        <p>PCA/SVD, FA/GPFA, ICA, LDA, CCA, dPCA, jPCA, t-SNE and UMAP.</p>
      </details>
      <details>
        <summary>Statistical Machine Learning</summary>
        <p>Regression, GLMs, SVMs, random forests, Gaussian processes, clustering and classifiers.</p>
      </details>
      <details>
        <summary>Deep Learning Methods</summary>
        <p>Feedforward networks, CNNs, RNNs, transformers, autoencoders and generative models.</p>
      </details>
      <details>
        <summary>Neural Signal Processing</summary>
        <p>Fourier and wavelet analysis, filtering, spectral analysis, EEG, LFP, MEG and calcium imaging.</p>
      </details>
      <details>
        <summary>Time-Series and Latent-State Modeling</summary>
        <p>State-space models, HMMs, Kalman filters, latent dynamics and system identification.</p>
      </details>
      <details>
        <summary>Optimization and Scientific Computing</summary>
        <p>Gradient methods, backpropagation, regularization, numerical methods, Python/MATLAB and reproducibility.</p>
      </details>
    </div>
  </div>

  <p class="cn-note">A flexible learning framework for theoretical and computational neuroscience. Topics may overlap across areas.</p>
</section>


<!-- ================= RESOURCE HUB ================= -->

<section class="cn-section" id="resource-hub" data-tabs>
  <p class="cn-eyebrow">LEARNING &amp; RESEARCH</p>
  <h2>🧠 Computational Neuroscience Resource Hub</h2>

  <div class="cn-tabs" role="tablist" aria-label="Research resources">
    <button type="button" class="cn-tab" role="tab" id="tab-learning" aria-controls="learning" aria-selected="true">📘 Learning</button>
    <button type="button" class="cn-tab" role="tab" id="tab-books" aria-controls="books" aria-selected="false" tabindex="-1">📝 Books</button>
    <button type="button" class="cn-tab" role="tab" id="tab-institutes" aria-controls="institutes" aria-selected="false" tabindex="-1">🏛 Institutes</button>
    <button type="button" class="cn-tab" role="tab" id="tab-conferences" aria-controls="conferences" aria-selected="false" tabindex="-1">🎤 Conferences</button>
    <button type="button" class="cn-tab" role="tab" id="tab-people" aria-controls="people" aria-selected="false" tabindex="-1">🧠 People</button>
    <button type="button" class="cn-tab" role="tab" id="tab-ai-people" aria-controls="ai-people" aria-selected="false" tabindex="-1">🤖 People in AI</button>
    <button type="button" class="cn-tab" role="tab" id="tab-tools" aria-controls="tools" aria-selected="false" tabindex="-1">💻 Tools</button>
    <button type="button" class="cn-tab" role="tab" id="tab-datasets" aria-controls="datasets" aria-selected="false" tabindex="-1">📊 Data</button>
    <button type="button" class="cn-tab" role="tab" id="tab-media" aria-controls="media" aria-selected="false" tabindex="-1">🎧 Media</button>
    <button type="button" class="cn-tab" role="tab" id="tab-more-resources" aria-controls="more-resources" aria-selected="false" tabindex="-1">🔗 More</button>
  </div>


  <!-- COURSES & LEARNING RESOURCES -->

  <div class="cn-panel" id="learning" role="tabpanel" aria-labelledby="tab-learning">
    <h3>Courses &amp; Learning Resources</h3>
    <div class="cn-grid">
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">📘</span>
        <div>
          <a class="cn-card-link" href="https://compneuro.neuromatch.io/tutorials/intro.html" target="_blank" rel="noopener noreferrer">Neuromatch Computational Neuroscience</a>
          <p>Tutorials, prerequisite material and computational neuroscience course videos.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🎓</span>
        <div>
          <a class="cn-card-link" href="https://neural-reckoning.org/comp-neuro-resources.html" target="_blank" rel="noopener noreferrer">Dan Goodman's (Neural Reckoning) Resources</a>
          <p>Collection of resources and links for computational neuroscience.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🎓</span>
        <div>
          <a class="cn-card-link" href="https://lcnwww.epfl.ch/gerstner/NeuronalDynamics-MOOCall.html" target="_blank" rel="noopener noreferrer">EPFL (Gerstner) Neuronal Dynamics Course</a>
          <p>Full computational neuroscience course from the Laboratory of Computational Neuroscience.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🐍</span>
        <div>
          <a class="cn-card-link" href="https://www.cambridge.org/core/books/handson-network-machine-learning-with-python/9735741A096973A9C963E930BBAF5368" target="_blank" rel="noopener noreferrer">Network Machine Learning with Python</a>
          <p>Networks, machine learning and Python.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🤖</span>
        <div>
          <a class="cn-card-link" href="https://kordinglab.com/resources/" target="_blank" rel="noopener noreferrer">Kording Lab (Penn) Resources</a>
          <p>Collection of resources and links for computational neuroscience.</p>
        </div>
      </article>
    </div>
  </div>


  <!-- TEXTBOOKS -->

  <div class="cn-panel" id="books" role="tabpanel" aria-labelledby="tab-books" hidden>
    <h3>Textbooks</h3>
    <div class="cn-grid">
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧠</span>
        <div>
          <a class="cn-card-link" href="https://mitpress.mit.edu/9780262541855/theoretical-neuroscience/" target="_blank" rel="noopener noreferrer">Theoretical Neuroscience</a>
          <p>Peter Dayan &amp; L. F. Abbott</p>
          <small>Neural coding, biophysics, networks, learning and plasticity.</small>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">⚡</span>
        <div>
          <a class="cn-card-link" href="https://neuronaldynamics.epfl.ch/" target="_blank" rel="noopener noreferrer">Neuronal Dynamics</a>
          <p>Gerstner, Kistler, Naud &amp; Paninski</p>
          <small>Neurons, networks, neural coding and dynamics.</small>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧩</span>
        <div>
          <a class="cn-card-link" href="https://www.routledge.com/Theoretical-Neuroscience-Understanding-Cognition/Wang/p/book/9781032604817" target="_blank" rel="noopener noreferrer">Theoretical Neuroscience: Understanding Cognition</a>
          <p>Xiao-Jing Wang</p>
          <small>Neural circuits, dynamical systems, cognition and decision making.</small>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🐍</span>
        <div>
          <a class="cn-card-link" href="https://mitpress.mit.edu/9780262548083/modeling-neural-circuits-made-simple-with-python/" target="_blank" rel="noopener noreferrer">Modeling Neural Circuits Made Simple with Python</a>
          <p>Robert Rosenbaum</p>
          <small>Mathematical and computational modeling of neurons and neural circuits.</small>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">📈</span>
        <div>
          <a class="cn-card-link" href="https://mitpress.mit.edu/9780262013277/dynamical-systems-in-neuroscience/" target="_blank" rel="noopener noreferrer">Dynamical Systems in Neuroscience</a>
          <p>Eugene Izhikevich</p>
          <small>Nonlinear dynamics, excitability, bifurcations and neuronal models.</small>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">📊</span>
        <div>
          <a class="cn-card-link" href="https://mitpress.mit.edu/9780262681087/spikes/" target="_blank" rel="noopener noreferrer">Spikes</a>
          <p>Rieke, Warland, de Ruyter van Steveninck &amp; Bialek</p>
          <small>Neural coding and information in spike trains.</small>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🐍</span>
        <div>
          <a class="cn-card-link" href="https://fbullo.github.io/lnd/" target="_blank" rel="noopener noreferrer">Neural Dynamics</a>
          <p>Lectures by Francesco Bullo</p>
        </div>
      </article>
    </div>
  </div>


  <!-- LEADING INSTITUTES -->

  <div class="cn-panel" id="institutes" role="tabpanel" aria-labelledby="tab-institutes" hidden>
    <h3>Leading Institutes</h3>
    <div class="cn-grid">
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🏛️</span>
        <div>
          <a class="cn-card-link" href="https://mcgovern.mit.edu/" target="_blank" rel="noopener noreferrer">MIT McGovern Institute</a>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🎓</span>
        <div>
          <a class="cn-card-link" href="https://pni.princeton.edu/" target="_blank" rel="noopener noreferrer">Princeton Neuroscience Institute</a>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧠</span>
        <div>
          <a class="cn-card-link" href="https://www.ucl.ac.uk/life-sciences/gatsby" target="_blank" rel="noopener noreferrer">Gatsby Computational Neuroscience Unit</a>
          <p>UCL</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🔬</span>
        <div>
          <a class="cn-card-link" href="https://alleninstitute.org/" target="_blank" rel="noopener noreferrer">Allen Institute</a>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧬</span>
        <div>
          <a class="cn-card-link" href="https://www.janelia.org/" target="_blank" rel="noopener noreferrer">Janelia Research Campus</a>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">📐</span>
        <div>
          <a class="cn-card-link" href="https://ctn.zuckermaninstitute.columbia.edu/" target="_blank" rel="noopener noreferrer">Columbia Center for Theoretical Neuroscience</a>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">💡</span>
        <div>
          <a class="cn-card-link" href="https://cbs.fas.harvard.edu/" target="_blank" rel="noopener noreferrer">Center for Brain Science</a>
          <p>Harvard University</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">⚛️</span>
        <div>
          <a class="cn-card-link" href="https://www.kitp.ucsb.edu/" target="_blank" rel="noopener noreferrer">Kavli Institute for Theoretical Physics</a>
          <p>UC Santa Barbara</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">📊</span>
        <div>
          <a class="cn-card-link" href="https://bsi-ni.brain.riken.jp/dbtools" target="_blank" rel="noopener noreferrer">Laboratory for Mathematical Neuroscience</a>
          <p>RIKEN (Historical)</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🦾</span>
        <div>
          <a class="cn-card-link" href="https://roboti.us/lab/" target="_blank" rel="noopener noreferrer">Movement Control Laboratory</a>
          <p>UC San Diego (Historical)</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🌲</span>
        <div>
          <a class="cn-card-link" href="https://redwood.berkeley.edu/" target="_blank" rel="noopener noreferrer">Redwood Center for Theoretical Neuroscience</a>
          <p>UC Berkeley</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">〰️</span>
        <div>
          <a class="cn-card-link" href="https://sccn.ucsd.edu/" target="_blank" rel="noopener noreferrer">Swartz Center for Computational Neuroscience</a>
          <p>UC San Diego</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🔗</span>
        <div>
          <a class="cn-card-link" href="https://inc.ucsd.edu/" target="_blank" rel="noopener noreferrer">Institute for Neural Computation</a>
          <p>UC San Diego</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧮</span>
        <div>
          <a class="cn-card-link" href="https://www.simonsfoundation.org/flatiron/computational-neuroscience/" target="_blank" rel="noopener noreferrer">Flatiron Institute</a>
          <p>Center for Computational Neuroscience</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🕸️</span>
        <div>
          <a class="cn-card-link" href="https://seunglab.org/" target="_blank" rel="noopener noreferrer">Seung Lab</a>
          <p>Princeton University</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧭</span>
        <div>
          <a class="cn-card-link" href="https://fietelab.mit.edu/" target="_blank" rel="noopener noreferrer">Fiete Lab</a>
          <p>MIT</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🌐</span>
        <div>
          <a class="cn-card-link" href="https://compneuroweb.com/labs.html" target="_blank" rel="noopener noreferrer">Computational Neuroscience on the Web</a>
          <p>Laboratory Directory</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🔢</span>
        <div>
          <a class="cn-card-link" href="https://www.nitmb.org/" target="_blank" rel="noopener noreferrer">NITMB</a>
          <p>National Institute for Theory and Mathematics in Biology</p>
        </div>
      </article>
    </div>
  </div>


  <!-- MAJOR CONFERENCES -->

  <div class="cn-panel" id="conferences" role="tabpanel" aria-labelledby="tab-conferences" hidden>
    <h3>Major Conferences</h3>
    <div class="cn-grid">
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🎤</span>
        <div>
          <a class="cn-card-link" href="https://www.cosyne.org/" target="_blank" rel="noopener noreferrer">COSYNE</a>
          <p>Computational and Systems Neuroscience.</p>
          <small>COSYNE, Inc.</small>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🎤</span>
        <div>
          <a class="cn-card-link" href="https://www.cnsorg.org/" target="_blank" rel="noopener noreferrer">CNS</a>
          <p>Annual Computational Neuroscience Meeting.</p>
          <small>Organization for Computational Neurosciences (OCNS)</small>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🎤</span>
        <div>
          <a class="cn-card-link" href="https://ccneuro.org/" target="_blank" rel="noopener noreferrer">CCN</a>
          <p>Cognitive Computational Neuroscience.</p>
          <small>International CCN Community</small>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">📐</span>
        <div>
          <a class="cn-card-link" href="https://icmns.org/" target="_blank" rel="noopener noreferrer">ICMNS</a>
          <p>International Conference on Mathematical Neuroscience.</p>
          <small>Founded through Inria, France</small>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🎤</span>
        <div>
          <a class="cn-card-link" href="https://bernstein-network.de/en/bernstein-conference/" target="_blank" rel="noopener noreferrer">Bernstein Conference</a>
          <p>Computational and Theoretical Neuroscience.</p>
          <small>Bernstein Network, Germany</small>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧠</span>
        <div>
          <a class="cn-card-link" href="https://www.sfn.org/" target="_blank" rel="noopener noreferrer">SfN: Neuroscience</a>
          <p>Annual international neuroscience meeting.</p>
          <small>Society for Neuroscience, USA</small>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🎤</span>
        <div>
          <a class="cn-card-link" href="https://www.lakeconferences.org/" target="_blank" rel="noopener noreferrer">Lake Conference</a>
          <p>Neural Coding and Dynamics.</p>
          <small>Allen Institute &amp; Circuit Neuroscience Basel</small>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">📐</span>
        <div>
          <a class="cn-card-link" href="https://smb.org/Annual-SMB-Meetings" target="_blank" rel="noopener noreferrer">SMB Annual Meeting</a>
          <p>Mathematical Biology and Neuroscience.</p>
          <small>Society for Mathematical Biology</small>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🤖</span>
        <div>
          <strong>AI &amp; Machine Learning Conferences</strong>
          <p>NeuroAI, neural networks and representation learning.</p>
          <small><a href="https://neurips.cc/" target="_blank" rel="noopener noreferrer">NeurIPS</a> &middot; <a href="https://icml.cc/" target="_blank" rel="noopener noreferrer">ICML</a> &middot; <a href="https://iclr.cc/" target="_blank" rel="noopener noreferrer">ICLR</a></small>
        </div>
      </article>
    </div>
  </div>


  <!-- COMPUTATIONAL NEUROSCIENTISTS -->

  <div class="cn-panel" id="people" role="tabpanel" aria-labelledby="tab-people" hidden>
    <h3>Computational Neuroscientists</h3>
    <div class="cn-grid">
      <article class="cn-card">
        <div>
          <a class="cn-card-link" href="https://www.salk.edu/scientist/terrence-sejnowski/" target="_blank" rel="noopener noreferrer">Terrence Sejnowski</a>
          <p>Salk Institute / UC San Diego</p>
          <ul class="cn-tags"><li>Neural computation</li><li>Neural networks</li><li>Learning and memory</li><li>Computational neuroscience</li><li>Brain-inspired AI</li></ul>
        </div>
      </article>
      <article class="cn-card">
        <div>
          <a class="cn-card-link" href="https://www.epfl.ch/labs/lcn/" target="_blank" rel="noopener noreferrer">Wulfram Gerstner</a>
          <p>EPFL Switzerland</p>
          <ul class="cn-tags"><li>Spiking neuron models</li><li>Synaptic plasticity</li><li>Learning rules</li><li>Neural dynamics</li><li>Computational neuroscience</li></ul>
        </div>
      </article>
      <article class="cn-card">
        <div>
          <a class="cn-card-link" href="https://www.simonsfoundation.org/people/larry-abbott/" target="_blank" rel="noopener noreferrer">Larry Abbott</a>
          <p>Columbia University</p>
          <ul class="cn-tags"><li>Neural circuits</li><li>Population coding</li><li>Neural dynamics</li><li>Theoretical neuroscience</li><li>Learning</li></ul>
        </div>
      </article>
      <article class="cn-card">
        <div>
          <a class="cn-card-link" href="https://profiles.stanford.edu/surya-ganguli" target="_blank" rel="noopener noreferrer">Surya Ganguli</a>
          <p>Stanford University</p>
          <ul class="cn-tags"><li>Neural networks</li><li>Deep learning theory</li><li>Neural population geometry</li><li>High-dimensional data</li><li>Theoretical neuroscience</li></ul>
        </div>
      </article>
      <article class="cn-card">
        <div>
          <a class="cn-card-link" href="https://med.stanford.edu/profiles/scott-linderman" target="_blank" rel="noopener noreferrer">Scott Linderman</a>
          <p>Stanford University</p>
          <ul class="cn-tags"><li>Statistical neuroscience</li><li>Machine learning</li><li>Neural data analysis</li><li>Latent dynamical systems</li><li>Bayesian modeling</li></ul>
        </div>
      </article>
      <article class="cn-card">
        <div>
          <a class="cn-card-link" href="https://www.stat.columbia.edu/~cunningham/" target="_blank" rel="noopener noreferrer">John Cunningham</a>
          <p>Columbia University</p>
          <ul class="cn-tags"><li>Computational neuroscience</li><li>Machine learning</li><li>Neural data analysis</li><li>Dimensionality reduction</li><li>Neural population activity</li></ul>
        </div>
      </article>
      <article class="cn-card">
        <div>
          <a class="cn-card-link" href="https://www.gatsby.ucl.ac.uk/~pel/" target="_blank" rel="noopener noreferrer">Peter Latham</a>
          <p>Gatsby, UCL</p>
          <ul class="cn-tags"><li>Theoretical neuroscience</li><li>Neural coding</li><li>Neural computation</li><li>Probabilistic inference</li><li>Network dynamics</li></ul>
        </div>
      </article>
      <article class="cn-card">
        <div>
          <a class="cn-card-link" href="https://www.gatsby.ucl.ac.uk/~maneesh" target="_blank" rel="noopener noreferrer">Maneesh Sahani</a>
          <p>Gatsby, UCL</p>
          <ul class="cn-tags"><li>Machine learning</li><li>Neural coding</li><li>Statistical neuroscience</li><li>Sensory processing</li><li>Neural data analysis</li></ul>
        </div>
      </article>
      <article class="cn-card">
        <div>
          <a class="cn-card-link" href="https://profiles.imperial.ac.uk/c.clopath" target="_blank" rel="noopener noreferrer">Claudia Clopath</a>
          <p>Imperial College London</p>
          <ul class="cn-tags"><li>Synaptic plasticity</li><li>Learning and memory</li><li>Neural circuits</li><li>Network dynamics</li><li>Computational neuroscience</li></ul>
        </div>
      </article>
      <article class="cn-card">
        <div>
          <a class="cn-card-link" href="https://psychology.princeton.edu/person/jonathan-pillow" target="_blank" rel="noopener noreferrer">Jonathan Pillow</a>
          <p>Princeton</p>
          <ul class="cn-tags"><li>Computational neuroscience</li><li>Neural coding</li><li>Statistical modeling</li><li>Bayesian inference</li><li>Neural data analysis</li></ul>
        </div>
      </article>
      <article class="cn-card">
        <div>
          <a class="cn-card-link" href="https://www.buzsakilab.com/" target="_blank" rel="noopener noreferrer">György Buzsáki</a>
          <p>NYU Grossman School of Medicine NY</p>
          <ul class="cn-tags"><li>Neural oscillations</li><li>Hippocampus</li><li>Memory</li><li>Neural circuits</li><li>Population dynamics</li></ul>
        </div>
      </article>
      <article class="cn-card">
        <div>
          <a class="cn-card-link" href="https://www.fil.ion.ucl.ac.uk/~karl/" target="_blank" rel="noopener noreferrer">Karl Friston</a>
          <p>UCL</p>
          <ul class="cn-tags"><li>Computational neuroscience</li><li>Predictive coding</li><li>Free-energy principle</li><li>Active inference</li><li>Neuroimaging</li></ul>
        </div>
      </article>
      <article class="cn-card">
        <div>
          <a class="cn-card-link" href="https://neural-reckoning.org/dan_goodman.html" target="_blank" rel="noopener noreferrer">Dan Goodman</a>
          <p>Imperial College London (Neuromatch)</p>
          <ul class="cn-tags"><li>Computational neuroscience</li><li>Auditory neuroscience</li><li>Neural coding</li><li>Spiking neural networks</li><li>Neuromatch</li></ul>
        </div>
      </article>
    </div>
  </div>


  <!-- THE PEOPLE OF MODERN AI, AND HOW THEY CONNECT -->

  <div class="cn-panel" id="ai-people" role="tabpanel" aria-labelledby="tab-ai-people" hidden>
    <h3>The People of Modern AI, and How They Connect</h3>
    <p class="cn-question">
      John Hopfield and Geoffrey Hinton pioneered neural networks; Andrew Barto and
      Richard Sutton pioneered reinforcement learning. Their students and colleagues
      lead to OpenAI, Anthropic and Google DeepMind.
    </p>

    <div class="aimap" id="aimap">
      <div class="aimap-bar">
        <div class="aimap-group" role="group" aria-label="View">
          <button type="button" data-aimap-view="map" aria-pressed="true">Map</button>
          <button type="button" data-aimap-view="list" aria-pressed="false">Full details</button>
        </div>
        <div class="aimap-group aimap-zoom" role="group" aria-label="Map zoom">
          <button type="button" data-aimap-zoom="out" aria-label="Zoom out">&minus;</button>
          <button type="button" data-aimap-zoom="fit">Fit</button>
          <button type="button" data-aimap-zoom="in" aria-label="Zoom in">+</button>
          <button type="button" data-aimap-zoom="full">Full screen</button>
        </div>
      </div>

      <ul class="aimap-key" aria-label="Color key"></ul>

      <div class="aimap-mapview">
        <div class="aimap-viewport" tabindex="0" role="region" aria-label="Map of people in AI. Scroll or drag to move around.">
          <div class="aimap-sizer"><div class="aimap-stage"></div></div>
        </div>
        <div class="aimap-detail" aria-live="polite"></div>
      </div>

      <div class="aimap-list" hidden></div>

      <noscript><p>This map needs JavaScript to be shown.</p></noscript>
    </div>
  </div>


  <!-- SIMULATION & COMPUTATIONAL TOOLS -->

  <div class="cn-panel" id="tools" role="tabpanel" aria-labelledby="tab-tools" hidden>
    <h3>Simulation &amp; Computational Tools</h3>
    <div class="cn-grid">
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">⚡</span>
        <div>
          <a class="cn-card-link" href="https://brian2.readthedocs.io/" target="_blank" rel="noopener noreferrer">Brian2</a>
          <p>Spiking neural network simulator.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧠</span>
        <div>
          <a class="cn-card-link" href="https://www.neuron.yale.edu/neuron/" target="_blank" rel="noopener noreferrer">NEURON</a>
          <p>Biophysical neuron simulation.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🔗</span>
        <div>
          <a class="cn-card-link" href="https://www.nest-simulator.org/" target="_blank" rel="noopener noreferrer">NEST Simulator</a>
          <p>Large-scale spiking neural networks.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🫎</span>
        <div>
          <a class="cn-card-link" href="https://www.mooseneuro.org/" target="_blank" rel="noopener noreferrer">MOOSE Neuro</a>
          <p>Multiscale neuronal and biochemical simulation.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🔥</span>
        <div>
          <a class="cn-card-link" href="https://pytorch.org/" target="_blank" rel="noopener noreferrer">PyTorch</a>
          <p>Machine learning and NeuroAI.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">∇</span>
        <div>
          <a class="cn-card-link" href="https://jax.readthedocs.io/" target="_blank" rel="noopener noreferrer">JAX</a>
          <p>Differentiable scientific computing.</p>
        </div>
      </article>
    </div>
  </div>


  <!-- PUBLIC BRAIN DATASETS -->

  <div class="cn-panel" id="datasets" role="tabpanel" aria-labelledby="tab-datasets" hidden>
    <h3>Public Brain Datasets</h3>
    <div class="cn-grid">
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🗺</span>
        <div>
          <a class="cn-card-link" href="https://portal.brain-map.org/" target="_blank" rel="noopener noreferrer">Allen Brain Map</a>
          <p>Open brain atlas and neuroscience datasets.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧠</span>
        <div>
          <a class="cn-card-link" href="https://openneuro.org/" target="_blank" rel="noopener noreferrer">OpenNeuro</a>
          <p>Open neuroimaging datasets.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">📊</span>
        <div>
          <a class="cn-card-link" href="https://about.dandiarchive.org/" target="_blank" rel="noopener noreferrer">DANDI Archive</a>
          <p>Neurophysiology data archive.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧮</span>
        <div>
          <a class="cn-card-link" href="https://modeldb.science/" target="_blank" rel="noopener noreferrer">ModelDB</a>
          <p>Database of computational neuroscience models.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧠</span>
        <div>
          <a class="cn-card-link" href="https://opensourcebrain.org/" target="_blank" rel="noopener noreferrer">Open Source Brain</a>
          <p>Open models, projects, tutorials and computational neuroscience resources.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🌳</span>
        <div>
          <a class="cn-card-link" href="https://neuromorpho.org/" target="_blank" rel="noopener noreferrer">NeuroMorpho.Org</a>
          <p>Digitally reconstructed neuronal morphologies.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧬</span>
        <div>
          <a class="cn-card-link" href="https://www.ebi.ac.uk/biomodels/" target="_blank" rel="noopener noreferrer">BioModels</a>
          <p>Repository of computational models of biological systems.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🕸</span>
        <div>
          <a class="cn-card-link" href="https://www.humanconnectome.org/" target="_blank" rel="noopener noreferrer">Human Connectome Project</a>
          <p>Human brain connectivity datasets.</p>
        </div>
      </article>
    </div>
  </div>


  <!-- ARTICLES, PODCASTS & YOUTUBE -->

  <div class="cn-panel" id="media" role="tabpanel" aria-labelledby="tab-media" hidden>
    <h3>Articles, Podcasts &amp; YouTube</h3>
    <div class="cn-grid">
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">▶️</span>
        <div>
          <a class="cn-card-link" href="https://www.youtube.com/artemkirsanov" target="_blank" rel="noopener noreferrer">Artem Kirsanov</a>
          <p>Computational neuroscience YouTube channel.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">📰</span>
        <div>
          <a class="cn-card-link" href="https://www.thetransmitter.org/" target="_blank" rel="noopener noreferrer">The Transmitter</a>
          <p>Neuroscience news, commentary and research.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧠</span>
        <div>
          <a class="cn-card-link" href="https://www.brainfacts.org/" target="_blank" rel="noopener noreferrer">BrainFacts</a>
          <p>Neuroscience education from the Society for Neuroscience.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🎧</span>
        <div>
          <a class="cn-card-link" href="https://braininspired.co/" target="_blank" rel="noopener noreferrer">Brain Inspired Podcast</a>
          <p>Conversations about neuroscience, AI and cognition.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🎧</span>
        <div>
          <a class="cn-card-link" href="https://www.diygenius.com/best-neuroscience-documentaries/" target="_blank" rel="noopener noreferrer">Brain Documentaries</a>
          <p>Videos on neuroscience, brain and cognition.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧠</span>
        <div>
          <a class="cn-card-link" href="https://kids.frontiersin.org/articles/neuroscience-and-psychology?sort=most-popular" target="_blank" rel="noopener noreferrer">Frontiers for Young Minds</a>
          <p>Neuroscience and psychology articles for younger readers.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🔬</span>
        <div>
          <a class="cn-card-link" href="http://www.youtube.com/@BrainPrize" target="_blank" rel="noopener noreferrer">Brain Prize</a>
          <p>Videos and lectures featuring neuroscience research and discoveries.</p>
        </div>
      </article>
    </div>
  </div>


  <!-- MORE COMPUTATIONAL NEUROSCIENCE RESOURCES -->

  <div class="cn-panel" id="more-resources" role="tabpanel" aria-labelledby="tab-more-resources" hidden>
    <h3>More Computational Neuroscience Resources</h3>
    <div class="cn-grid">
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🌐</span>
        <div>
          <a class="cn-card-link" href="https://compneuroweb.com/" target="_blank" rel="noopener noreferrer">Computational Neuroscience on the Web</a>
          <p>Links to labs, researchers and computational neuroscience resources.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">📚</span>
        <div>
          <a class="cn-card-link" href="http://compneuropapers.tumblr.com/" target="_blank" rel="noopener noreferrer">Interesting Computational Neuroscience Papers</a>
          <p>A collection of papers related to computational neuroscience.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">📖</span>
        <div>
          <a class="cn-card-link" href="http://compneuro.uwaterloo.ca/research/theoretical-neuroscience/comments-on-theoretical-neuroscience-books.html" target="_blank" rel="noopener noreferrer">Comments on Theoretical Neuroscience Books</a>
          <p>Notes and recommendations on theoretical neuroscience texts.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🎓</span>
        <div>
          <a class="cn-card-link" href="http://www.genesis-sim.org/cnslecs/cnslecs.html" target="_blank" rel="noopener noreferrer">Introductory Computational Neuroscience Lectures</a>
          <p>Introductory lecture material for computational neuroscience.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🛠️</span>
        <div>
          <a class="cn-card-link" href="https://github.com/OpenSourceBrain/OSB_Documentation/blob/master/contents/Help/08_Simulators.md" target="_blank" rel="noopener noreferrer">Open Source Brain Simulator Guide</a>
          <p>Overview of simulators used for computational neuroscience models.</p>
        </div>
      </article>
      <article class="cn-card">
        <span class="cn-icon" aria-hidden="true">🧩</span>
        <div>
          <a class="cn-card-link" href="https://neuroml.org/" target="_blank" rel="noopener noreferrer">NeuroML</a>
          <p>A model description language for computational neuroscience.</p>
        </div>
      </article>
    </div>
  </div>
</section>

</div>

<style>
/* ---------- Colors: change them here ---------- */
.cn {
  --bg: #090d18;
  --card: #111829;
  --line: #27314a;
  --text: #e8edf8;
  --soft: #aeb9d0;
  --accent: #9db2ff;
  --fill: #4a63e6;
  color: var(--text);
  color-scheme: dark;
}
.cn *, .cn *::before, .cn *::after { box-sizing: border-box; }
.cn [hidden] { display: none !important; }
.cn h1, .cn h2, .cn h3 { border: 0; color: #fff; text-wrap: balance; }
.cn ul { list-style: none; }
.cn button { margin: 0; font-family: inherit; line-height: 1.35; cursor: pointer; }
.cn a:focus-visible, .cn button:focus-visible, .cn summary:focus-visible {
  outline: 2px solid var(--accent); outline-offset: 3px;
}

/* ---------- Sections ---------- */
.cn-hero, .cn-section {
  border: 1px solid var(--line);
  border-radius: 20px;
  background: var(--bg);
}
.cn-section { margin-top: 28px; padding: clamp(22px, 4vw, 48px); scroll-margin-top: 90px; }
.cn-section h2 { margin: 0 0 26px; font-size: clamp(24px, 3vw, 32px); line-height: 1.25; }
.cn-section h3 { margin: 0 0 8px; font-size: clamp(19px, 2vw, 23px); line-height: 1.3; }
.cn .cn-eyebrow { margin: 0 0 8px; color: var(--accent); font-size: 12px; font-weight: 700; letter-spacing: .14em; }
.cn .cn-question { max-width: 760px; margin: 0 0 22px; color: var(--soft); font-size: 16px; line-height: 1.6; }
.cn .cn-note { margin: 22px 0 0; color: var(--soft); font-size: 14px; }

/* ---------- Hero ---------- */
.cn-hero {
  display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1.1fr);
  align-items: center; gap: clamp(24px, 4vw, 56px);
  padding: clamp(28px, 5vw, 68px); overflow: hidden;
  background:
    radial-gradient(circle at 78% 45%, rgba(74, 99, 230, .24), transparent 46%),
    linear-gradient(145deg, #060a14, #0b1122);
}
.cn-hero h1 { margin: 0 0 18px; font-size: clamp(32px, 4.4vw, 54px); line-height: 1.08; letter-spacing: -.02em; }
.cn .cn-lead { max-width: 520px; margin: 0 0 20px; color: #c8d1e6; font-size: 18px; line-height: 1.6; }
.cn-video { display: block; width: 100%; height: auto; border-radius: 14px; pointer-events: none; }
.cn-jump { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 28px; }
.cn-jump a {
  padding: 11px 18px; border: 1px solid #46547d; border-radius: 10px;
  color: #fff; font-size: 15px; font-weight: 600; line-height: 1.3; text-decoration: none;
  transition: background .18s ease, border-color .18s ease;
}
.cn-jump a:first-child { border-color: var(--fill); background: var(--fill); }
.cn-jump a:hover { border-color: var(--accent); background: #2b3a80; }

/* ---------- Small tags ---------- */
.cn .cn-tags { display: flex; flex-wrap: wrap; gap: 6px; margin: 0; padding: 0; }
.cn .cn-tags li { margin: 0; padding: 3px 9px; border-radius: 6px; background: #1c2742; color: #c5d0ec; font-size: 13px; line-height: 1.45; }

/* ---------- Framework ---------- */
.cn-areas { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 10px; margin-bottom: 28px; }
.cn-area {
  min-height: 78px; padding: 14px 16px; border: 1px solid var(--line); border-radius: 12px;
  background: var(--card); color: #cbd5ea; font-size: 15px; font-weight: 600; text-align: left;
  transition: background .18s ease, border-color .18s ease;
}
.cn-area:hover, .cn-tab:hover { border-color: var(--accent); color: #fff; }
.cn-area[aria-selected="true"], .cn-tab[aria-selected="true"] { border-color: var(--fill); background: var(--fill); color: #fff; }
.cn-topics { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); align-items: start; gap: 10px; }
.cn-topics details { border: 1px solid var(--line); border-radius: 12px; background: var(--card); }
.cn-topics details[open] { border-color: #5a6cb8; }
.cn-topics summary {
  display: flex; align-items: center; justify-content: space-between; gap: 12px;
  padding: 14px 16px; border-radius: 12px; color: var(--text); cursor: pointer;
  font-size: 16px; font-weight: 600; line-height: 1.4; list-style: none;
}
.cn-topics summary::-webkit-details-marker { display: none; }
.cn-topics summary:hover { background: #18213a; }
.cn-topics summary::after {
  content: ""; flex: 0 0 8px; height: 8px; margin: 0 3px 4px 0;
  border: solid var(--accent); border-width: 0 2px 2px 0;
  transform: rotate(45deg); transition: transform .18s ease;
}
.cn-topics details[open] summary::after { margin-bottom: -4px; transform: rotate(225deg); }
.cn-topics details p { margin: 0; padding: 0 16px 16px; color: var(--soft); font-size: 15px; line-height: 1.6; }

/* ---------- Resource hub ---------- */
.cn-tabs { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 30px; }
.cn-tab {
  padding: 10px 15px; border: 1px solid var(--line); border-radius: 10px;
  background: var(--card); color: #cbd5ea; font-size: 15px; font-weight: 500;
  transition: background .18s ease, border-color .18s ease;
}
.cn-panel h3 + .cn-grid { margin-top: 20px; }
.cn-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(270px, 1fr)); gap: 14px; }
.cn-card {
  position: relative; display: flex; align-items: flex-start; gap: 14px; margin: 0; padding: 18px;
  border: 1px solid var(--line); border-radius: 14px; background: var(--card);
  transition: border-color .18s ease, background .18s ease;
}
.cn-card:hover, .cn-card:focus-within { border-color: #7288e8; background: #16203a; }
.cn-card > div { min-width: 0; }
.cn-icon {
  display: grid; place-items: center; flex: 0 0 42px; height: 42px;
  border-radius: 10px; background: #1c2742; color: #fff; font-size: 21px; line-height: 1;
}
.cn-card-link, .cn-card strong { display: block; color: #fff; font-size: 16px; font-weight: 600; line-height: 1.35; text-decoration: none; }
.cn-card-link:hover { color: var(--accent); text-decoration: none; }
/* Makes the whole card clickable */
.cn-card-link::after { content: ""; position: absolute; inset: 0; border-radius: 14px; }
.cn .cn-card p { margin: 5px 0 0; color: var(--soft); font-size: 14.5px; line-height: 1.5; }
.cn .cn-card small { display: block; margin-top: 7px; color: var(--accent); font-size: 13.5px; line-height: 1.5; }
.cn .cn-card small a { color: var(--accent); }
.cn .cn-card .cn-tags { margin-top: 12px; }

/* ---------- Smaller screens ---------- */
@media (max-width: 900px) {
  .cn-hero { grid-template-columns: minmax(0, 1fr); }
  .cn-areas { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 640px) {
  .cn-topics, .cn-grid { grid-template-columns: minmax(0, 1fr); }
  .cn-hero, .cn-section { border-radius: 16px; }
  .cn-section { padding: 22px 16px; }
  .cn-area { padding: 12px; font-size: 14px; }
  .cn-tab { padding: 10px 12px; font-size: 14px; }
}
@media (prefers-reduced-motion: reduce) {
  .cn * { transition: none !important; }
}

/* ---------- People in AI map ---------- */
.aimap {
  --field: #9aa5b8; color: #e6ebf5; font-size: 14px; line-height: 1.5;
}
.aimap *, .aimap *::before, .aimap *::after { box-sizing: border-box; }
.aimap [hidden] { display: none !important; }
.aimap a { color: #a9bcff; text-decoration: underline; text-decoration-color: rgba(143, 168, 255, .45); text-underline-offset: 3px; }
.aimap a:hover { color: #fff; text-decoration-color: currentColor; }
.aimap button {
  margin: 0; font-family: inherit; line-height: 1.3; cursor: pointer;
}
.aimap a:focus-visible, .aimap button:focus-visible, .aimap-viewport:focus-visible {
  outline: 2px solid #9ab0ff; outline-offset: 2px;
}

/* Field colors, used by the key, the boxes and the detail cards */
.aimap .f-pioneer { --field: #f39a4d; }
.aimap .f-neural { --field: #6f9bff; }
.aimap .f-reward { --field: #46c795; }
.aimap .f-both { --field: #ecc94b; }
.aimap .f-org { --field: #9aa5b8; }

/* Toolbar */
.aimap-bar { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 10px; margin-bottom: 14px; }
.aimap-group { display: flex; gap: 6px; }
.aimap-group button {
  min-height: 38px; padding: 7px 14px; border: 1px solid #343c51; border-radius: 9px;
  background: #111725; color: #c3ccdf; font-size: 13px; font-weight: 500;
}
.aimap-group button:hover { color: #fff; border-color: #6685ff; }
.aimap-group button[aria-pressed="true"] { color: #fff; border-color: #6685ff; background: #263569; }
.aimap .aimap-key { display: flex; flex-wrap: wrap; gap: 6px 18px; margin: 0 0 12px; padding: 0; list-style: none; }
.aimap .aimap-key li { display: flex; align-items: center; gap: 7px; margin: 0; color: #aeb9d5; font-size: 13px; }
.aimap-key i { width: 12px; height: 12px; border-radius: 3px; background: var(--field); }
.aimap-key svg { width: 30px; height: 8px; }

/* Map */
.aimap-viewport {
  overflow: auto; max-height: 82vh; border: 1px solid #262e40; border-radius: 12px;
  background: #0a0f19; cursor: grab; scrollbar-width: thin; scrollbar-color: #343c51 transparent;
}
.aimap-viewport.is-fit { max-height: none; }
.aimap-viewport.is-dragging { cursor: grabbing; user-select: none; }
.aimap-sizer { position: relative; overflow: hidden; margin: 0 auto; }
.aimap-stage { position: absolute; top: 0; left: 0; transform-origin: 0 0; }
.aimap-lines { position: absolute; top: 0; left: 0; overflow: visible; }
.aimap-lines path { fill: none; stroke: #66738f; stroke-width: 2; }
.aimap-lines path.is-dashed { stroke-dasharray: 7 6; }
.aimap-lines .aimap-tip { fill: #66738f; stroke: none; }
.aimap-edge { transition: opacity .18s ease; }
.aimap-edge.is-on path { stroke: #a9bcff; stroke-width: 3; }
.aimap-edge.is-on .aimap-tip { fill: #a9bcff; stroke: none; }
.aimap-edge.is-off { opacity: .16; }
.aimap-label {
  position: absolute; transform: translate(-50%, -50%); padding: 1px 6px; border-radius: 6px;
  background: #0a0f19; color: #b9c4dc; font-size: 13px; line-height: 1.3; white-space: nowrap;
  pointer-events: none; transition: opacity .18s ease;
}
.aimap-label.is-on { color: #fff; background: #263569; }
.aimap-label.is-off { opacity: .16; }
.aimap-node {
  position: absolute; display: flex; flex-direction: column; justify-content: center;
  padding: 8px 8px 8px 11px; border: 1px solid #2c3650; border-left: 5px solid var(--field);
  border-radius: 10px; background: #131b2b; transition: opacity .18s ease, border-color .18s ease;
}
.aimap-node.f-pioneer { background: #2b2018; border-color: var(--field); }
.aimap-node:hover { border-color: var(--field); }
.aimap-node.is-on { border-color: #a9bcff; box-shadow: 0 0 0 2px #6685ff; }
.aimap-node.is-off { opacity: .28; }
.aimap-hit {
  position: absolute; inset: 0; width: 100%; height: 100%; padding: 0;
  border: 0; border-radius: 10px; background: transparent;
}
.aimap-top { display: flex; align-items: center; gap: 9px; }
.aimap-icon { flex: 0 0 38px; width: 38px; height: 38px; }
.aimap-icon svg { display: block; width: 100%; height: 100%; }
.aimap-node .aimap-name { position: relative; z-index: 1; color: #fff; font-size: 17px; font-weight: 700; line-height: 1.2; }
.aimap-role { margin-top: 7px; color: #cdd5e4; font-size: 14.5px; line-height: 1.35; }
.aimap-win { margin-top: 5px; color: #ffd977; font-size: 14px; line-height: 1.35; }

/* Detail box and full list */
.aimap-detail:not(:empty) { margin-top: 14px; }
.aimap-card {
  padding: 18px; border: 1px solid #262e40; border-left: 5px solid var(--field);
  border-radius: 12px; background: #0e1420;
}
.aimap-card .aimap-top { margin-bottom: 12px; }
.aimap-card .aimap-name { font-size: 18px; font-weight: 700; line-height: 1.25; }
.aimap-close { margin-left: auto !important; padding: 7px 12px; border: 1px solid #343c51; border-radius: 9px; background: #111725; color: #c3ccdf; font-size: 13px; }
.aimap-close:hover { color: #fff; border-color: #6685ff; }
.aimap-card dl { display: grid; grid-template-columns: 92px minmax(0, 1fr); gap: 6px 12px; margin: 0; font-size: 14px; }
.aimap-card dt { margin: 0; color: #8f9bb3; font-size: 14px; font-weight: 400; }
.aimap-card dd { margin: 0; color: #dfe5f1; font-size: 14px; font-style: normal; }
.aimap-card dd div + div { margin-top: 3px; }
.aimap-list { display: grid; grid-template-columns: repeat(auto-fill, minmax(290px, 1fr)); gap: 14px; }

.aimap:fullscreen { overflow: auto; padding: 18px 22px; background: #080b13; }
@media (max-width: 600px) {
  .aimap-list { grid-template-columns: 1fr; }
  .aimap-card { padding: 15px; }
  .aimap-card dl { grid-template-columns: 1fr; gap: 1px; }
  .aimap-card dd { margin-bottom: 8px; }
}
@media (prefers-reduced-motion: reduce) {
  .aimap-edge, .aimap-label, .aimap-node { transition: none; }
}
</style>

<!-- TABS: one script runs both sets of tabs -->

<script>
(function () {
  "use strict";
  function start() {
    var groups = Array.from(document.querySelectorAll(".cn [data-tabs]")).map(function (section) {
      var tabs = Array.from(section.querySelectorAll('[role="tab"]'));

      function open(tab, focus) {
        tabs.forEach(function (item) {
          var on = item === tab;
          item.setAttribute("aria-selected", String(on));
          item.tabIndex = on ? 0 : -1;
          document.getElementById(item.getAttribute("aria-controls")).hidden = !on;
        });
        if (focus) { tab.focus(); }
      }

      tabs.forEach(function (tab, i) {
        tab.addEventListener("click", function () { open(tab, false); });
        tab.addEventListener("keydown", function (event) {
          var last = tabs.length - 1;
          var next = { ArrowRight: i === last ? 0 : i + 1, ArrowLeft: i ? i - 1 : last, Home: 0, End: last }[event.key];
          if (next === undefined) { return; }
          event.preventDefault();
          open(tabs[next], true);
        });
      });
      return { section: section, tabs: tabs, open: open };
    });

    /* A link such as /neuroscience/#ai-people opens that tab */
    function openHash(hash) {
      return groups.some(function (group) {
        var tab = group.tabs.find(function (t) { return "#" + t.getAttribute("aria-controls") === hash; });
        if (!tab) { return false; }
        group.open(tab, false);
        group.section.scrollIntoView();
        return true;
      });
    }
    document.querySelectorAll(".cn-jump a").forEach(function (link) {
      link.addEventListener("click", function (event) {
        var hash = link.getAttribute("href");
        if (openHash(hash)) {
          event.preventDefault();
          history.replaceState(null, "", hash);
        }
      });
    });
    window.addEventListener("hashchange", function () { openHash(window.location.hash); });
    openHash(window.location.hash);
  }
  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", start);
  } else {
    start();
  }
})();
</script>

<!-- PEOPLE IN AI: to update the map, change the two lists marked EDIT HERE -->

<script>
(function () {
  "use strict";

  /* =====================================================
     EDIT HERE (1 of 2): THE BOXES
     id      short name used by the connections list below
     col,row place on the map: columns 0 to 4, rows 0 to 4
     field   pioneer, neural, reward, both or org
     role    short line on the map
     Every other line shows in the details. Leave one out
     and it is not shown.
  ====================================================== */
  var people = [
    { id: "shazeer", col: 0, row: 0, field: "neural", icon: "attention",
      name: "Noam Shazeer", url: "https://noamshazeer.com",
      role: "AI architecture lead, OpenAI",
      now: "Lead for AI architecture research, OpenAI (since June 2026)",
      phd: "No PhD; BS from Duke",
      start: "Maths and computing",
      known: "Transformer and mixture-of-experts (both 2017)",
      founded: "Character.AI (2021)" },

    { id: "hopfield", col: 2, row: 0, field: "pioneer", icon: "hopfield",
      name: "John Hopfield", url: "https://ias.edu/node/39386",
      role: "Professor Emeritus, Princeton",
      now: "Professor Emeritus, Princeton University",
      phd: "1958, Cornell, with Albert Overhauser",
      start: "Physics",
      known: "Hopfield network (1982)",
      founded: "Caltech's Computation and Neural Systems PhD program (1986, co-founder)",
      prizes: ["Nobel Prize in Physics 2024, with Geoffrey Hinton"], win: ["Nobel 2024"] },

    { id: "barto", col: 4, row: 0, field: "reward", icon: "star",
      name: "Andrew Barto", url: "https://people.cs.umass.edu/~barto/",
      role: "Professor Emeritus, UMass",
      now: "Professor Emeritus, UMass Amherst",
      phd: "1975, Michigan, with Bernard Zeigler",
      start: "Mathematics",
      known: "Founding modern reinforcement learning with Sutton (1980s), and their textbook (1998)",
      prizes: ["Turing Award 2024, with Richard Sutton"], win: ["Turing 2024"] },

    { id: "gomez", col: 0, row: 1, field: "neural", icon: "layers",
      name: "Aidan Gomez", url: "https://aidangomez.ca",
      role: "CEO, Cohere",
      now: "CEO, Cohere",
      phd: "Oxford (began 2018), with Yarin Gal and Yee Whye Teh",
      start: "Computer science",
      known: "Transformer (2017), with Shazeer and others",
      founded: "Cohere (2019, co-founder)" },

    { id: "hinton", col: 1, row: 1, field: "pioneer", icon: "network",
      name: "Geoffrey Hinton", url: "https://www.cs.toronto.edu/~hinton/",
      role: "Professor Emeritus, Toronto",
      now: "Professor Emeritus, University of Toronto",
      phd: "1978, Edinburgh, with Christopher Longuet-Higgins",
      start: "Psychology",
      known: "Boltzmann machine (1985) and backpropagation (1986)",
      founded: "Gatsby Unit, UCL (1998); DNNresearch (2012)",
      prizes: ["Nobel Prize in Physics 2024, with John Hopfield", "Turing Award 2018, with Yann LeCun and Yoshua Bengio"],
      win: ["Nobel 2024", "Turing 2018"] },

    { id: "sejnowski", col: 2, row: 1, field: "neural", icon: "signals",
      name: "Terry Sejnowski", url: "https://www.salk.edu/scientist/terrence-sejnowski/",
      role: "Professor, Salk and UCSD",
      now: "Professor, Salk Institute and UC San Diego",
      phd: "1978, Princeton, with John Hopfield",
      start: "Physics",
      known: "Boltzmann machine (1985) and ICA signal separation (1995)",
      founded: "The journal Neural Computation (1989)",
      prizes: ["Brain Prize 2024, with Larry Abbott and Haim Sompolinsky"], win: ["Brain Prize 2024"] },

    { id: "sutton", col: 4, row: 1, field: "reward", icon: "bars",
      name: "Richard Sutton", url: "https://apps.ualberta.ca/directory/person/rsutton",
      role: "Professor, Alberta; Oak Lab",
      now: "Professor, University of Alberta; co-founder, Oak Lab",
      phd: "1984, UMass Amherst, with Andrew Barto",
      start: "Psychology",
      known: "Temporal-difference learning (1988)",
      founded: "Oak Lab (2026, co-founder)",
      prizes: ["Turing Award 2024, with Andrew Barto"], win: ["Turing 2024"] },

    { id: "lecun", col: 0, row: 2, field: "neural", icon: "grid",
      name: "Yann LeCun", url: "https://yann.lecun.com",
      role: "Executive Chairman, AMI Labs",
      now: "Executive Chairman, AMI Labs; Professor, NYU",
      phd: "1987, Pierre and Marie Curie University, Paris",
      start: "Engineering",
      known: "Convolutional networks (1989)",
      founded: "Facebook AI Research (2013); AMI Labs (2025, co-founder)",
      prizes: ["Turing Award 2018, with Geoffrey Hinton and Yoshua Bengio"], win: ["Turing 2018"] },

    { id: "sutskever", col: 1, row: 2, field: "neural", icon: "photo",
      name: "Ilya Sutskever", url: "https://www.cs.toronto.edu/~ilya/",
      role: "CEO, Safe Superintelligence",
      now: "CEO, Safe Superintelligence",
      phd: "2013, Toronto, with Geoffrey Hinton",
      start: "Mathematics",
      known: "AlexNet (2012) and sequence-to-sequence learning (2014)",
      founded: "OpenAI (2015, co-founder); Safe Superintelligence (2024, co-founder)" },

    { id: "dayan", col: 2, row: 2, field: "both", icon: "spikes",
      name: "Peter Dayan", url: "https://www.kyb.tuebingen.mpg.de/person/95844/251691",
      role: "Director, Max Planck Institute",
      now: "Director, Max Planck Institute for Biological Cybernetics",
      phd: "1991, Edinburgh, with David Willshaw",
      start: "Mathematics",
      known: "Q-learning convergence proof (1992) and dopamine as reward prediction error (1997)",
      founded: "Gatsby Unit, UCL (1998, helped found it)",
      prizes: ["Brain Prize 2017, with Ray Dolan and Wolfram Schultz"], win: ["Brain Prize 2017"] },

    { id: "hassabis", col: 3, row: 2, field: "both", icon: "protein",
      name: "Demis Hassabis", url: "https://www.demishassabis.com",
      role: "Chair, Google DeepMind",
      now: "Chair, Google DeepMind; Chief Scientist, Alphabet; CEO, Isomorphic Labs",
      phd: "2009, UCL, with Eleanor Maguire",
      start: "Computer science",
      known: "AlphaFold 2 (2020)",
      founded: "Elixir Studios (1998); DeepMind (2010, co-founder); Isomorphic Labs (2021)",
      prizes: ["Nobel Prize in Chemistry 2024, with John Jumper and David Baker"], win: ["Nobel 2024"] },

    { id: "silver", col: 4, row: 2, field: "reward", icon: "stones",
      name: "David Silver", url: "https://davidstarsilver.wordpress.com/",
      role: "CEO, Ineffable Intelligence",
      now: "CEO, Ineffable Intelligence; Professor, UCL",
      phd: "2009, Alberta, with Richard Sutton",
      start: "Computer science",
      known: "AlphaGo (2016) and AlphaZero (2017)",
      founded: "Elixir Studios (1998, co-founder); Ineffable Intelligence (2025)",
      prizes: ["ACM Prize in Computing 2019"], win: ["ACM Prize 2019"] },

    { id: "altman", col: 0, row: 3, field: "org", icon: "rocket",
      name: "Sam Altman", url: "https://blog.samaltman.com",
      role: "CEO, OpenAI",
      now: "CEO, OpenAI (since 2019)",
      phd: "No PhD; left Stanford early",
      start: "Computer science, then startups",
      known: "Running Y Combinator, then OpenAI",
      founded: "Loopt (2005, co-founder); OpenAI (2015, co-founder)" },

    { id: "openai", col: 1, row: 3, field: "org", icon: "chat",
      name: "OpenAI", url: "https://openai.com",
      role: "Founded 2015. Makes ChatGPT",
      about: "Founded in December 2015. Co-founders include Sam Altman, Ilya Sutskever, Greg Brockman and Elon Musk. Makes ChatGPT (2022)." },

    { id: "guez", col: 2, row: 3, field: "both", icon: "tree",
      name: "Arthur Guez", url: "https://acguez.github.io/",
      role: "Researcher, Periodic Labs",
      now: "Member of Technical Staff, Periodic Labs",
      phd: "2015, Gatsby Unit, UCL, with Peter Dayan (first supervisor) and David Silver (second)",
      start: "Computer science",
      known: "Bayes-adaptive planning (2012)" },

    { id: "alphago", col: 3, row: 3, field: "org", icon: "board",
      name: "AlphaGo paper", url: "https://doi.org/10.1038/nature16961",
      role: "Nature, 2016",
      about: "Published in Nature in January 2016. Four people on this map are co-authors: David Silver, Arthur Guez, Ilya Sutskever and Demis Hassabis." },

    { id: "deepmind", col: 4, row: 3, field: "org", icon: "joystick",
      name: "Google DeepMind", url: "https://deepmind.google",
      role: "Founded 2010 as DeepMind",
      about: "Founded as DeepMind in 2010 by Demis Hassabis, Shane Legg and Mustafa Suleyman. Bought by Google in 2014." },

    { id: "amodei", col: 1, row: 4, field: "neural", icon: "chart",
      name: "Dario Amodei", url: "https://darioamodei.com/",
      role: "CEO, Anthropic",
      now: "CEO, Anthropic",
      phd: "2011, Princeton (biophysics), with Michael Berry and William Bialek; postdoc at Stanford",
      start: "Physics",
      known: "Leading the GPT-2 and GPT-3 work at OpenAI",
      founded: "Anthropic (2021, co-founder)" },

    { id: "anthropic", col: 2, row: 4, field: "org", icon: "shield",
      name: "Anthropic", url: "https://www.anthropic.com",
      role: "Founded 2021. Makes Claude",
      about: "Founded in 2021 by Dario Amodei, his sister Daniela Amodei and other former OpenAI staff. Makes Claude (2023)." }
  ];

  /* =====================================================
     EDIT HERE (2 of 2): THE CONNECTIONS
     from, to  ids from the list above
     type      phd (arrow), postdoc (dashed arrow),
               arrow, or link (plain line)
     label     words on the line
     fromSays, toSays  words in the details, seen from the
               "from" box and from the "to" box (optional)
     Neighbors join up by themselves. The other settings
     (path, a, b, lane, at) only move a line or its label
     so that lines do not cross boxes.
  ====================================================== */
  var links = [
    { from: "hopfield", to: "hinton", type: "link", label: "shared 2024 Nobel", path: "side-top", b: 48 },
    { from: "shazeer", to: "hinton", type: "link", label: "co-authors, 2017", path: "side-top", b: -48 },
    { from: "hopfield", to: "sejnowski", type: "phd" },
    { from: "hinton", to: "sejnowski", type: "link", label: "co-authors", toSays: "Co-author, Boltzmann machine (1985)", fromSays: "Co-author, Boltzmann machine (1985)" },
    { from: "hinton", to: "gomez", type: "arrow", label: "intern", fromSays: "Intern, Google Brain", toSays: "Mentor, Google Brain" },
    { from: "hinton", to: "sutskever", type: "phd" },
    { from: "hinton", to: "lecun", type: "postdoc", a: -48 },
    { from: "hinton", to: "dayan", type: "postdoc", a: 48, b: -48 },
    { from: "sejnowski", to: "dayan", type: "postdoc" },
    { from: "dayan", to: "hassabis", type: "postdoc", fromSays: "Postdoctoral fellow, Gatsby Unit (2009)" },
    { from: "hassabis", to: "silver", type: "link", label: "friends", fromSays: "Friend since Cambridge", toSays: "Friend since Cambridge" },
    { from: "barto", to: "sutton", type: "phd" },
    { from: "sutton", to: "silver", type: "phd" },
    { from: "dayan", to: "guez", type: "phd", fromSays: "PhD student (first supervisor)", toSays: "PhD supervisor (first)" },
    { from: "silver", to: "guez", type: "phd", label: "PhD, 2nd supervisor", a: -48, b: 48, lane: 0.72, at: 0.27,
      fromSays: "PhD student (second supervisor)", toSays: "PhD supervisor (second)" },
    { from: "sutskever", to: "alphago", type: "link", label: "co-author", a: 48, b: -48, lane: 0.28, at: 0.2 },
    { from: "hassabis", to: "alphago", type: "link", label: "co-author" },
    { from: "guez", to: "alphago", type: "link", label: "co-author" },
    { from: "alphago", to: "deepmind", type: "link", label: "made at", fromSays: "Made here", toSays: "Made here" },
    { from: "silver", to: "deepmind", type: "link", label: "led RL team", fromSays: "Led its reinforcement learning team", toSays: "Led its reinforcement learning team" },
    { from: "sutskever", to: "openai", type: "arrow", label: "co-founder" },
    { from: "altman", to: "openai", type: "arrow", label: "co-founder", fromSays: "Co-founder and CEO", toSays: "Co-founder and CEO" },
    { from: "openai", to: "amodei", type: "arrow", label: "staff, 2016 to 2020", fromSays: "Staff, 2016 to 2020; VP of Research", toSays: "Worked here, 2016 to 2020; VP of Research" },
    { from: "amodei", to: "anthropic", type: "arrow", label: "co-founder", fromSays: "Co-founder and CEO", toSays: "Co-founder and CEO" }
  ];

  /* ============ Nothing below needs editing ============ */

  var fields = [
    ["pioneer", "Pioneers of neural networks"], ["neural", "Neural networks"],
    ["reward", "Reinforcement learning"], ["both", "Links both fields"],
    ["org", "Company, paper or business leader"]
  ];

  var ring = '<circle cx="50" cy="50" r="46" fill="#fff"/>';
  var icons = {
    hopfield: ring + '<path d="M50 22 77 42 67 74 33 74 23 42Z M50 22 67 74 M50 22 33 74 M77 42 33 74 M77 42 23 42 M67 74 23 42" stroke-width="2"/><g fill="#d9772b"><circle cx="50" cy="22" r="7"/><circle cx="77" cy="42" r="7"/><circle cx="67" cy="74" r="7"/><circle cx="33" cy="74" r="7"/><circle cx="23" cy="42" r="7"/></g>',
    network: ring + '<path d="M22 36 50 26 78 50 M22 36 50 50 78 50 M22 36 50 74 78 50 M22 64 50 26 M22 64 50 50 M22 64 50 74" stroke-width="2"/><g fill="#4a7fb5"><circle cx="22" cy="36" r="7"/><circle cx="22" cy="64" r="7"/></g><g fill="#d9772b"><circle cx="50" cy="26" r="7"/><circle cx="50" cy="50" r="7"/><circle cx="50" cy="74" r="7"/></g><circle cx="78" cy="50" r="7" fill="#2f7d6b"/>',
    star: ring + '<path d="M50 20 59 40 80 42 64 56 69 77 50 66 31 77 36 56 20 42 41 40Z" fill="#e8b437"/>',
    attention: ring + '<path d="M24 58Q50 14 76 58 M24 58Q37 38 50 58 M50 58Q63 38 76 58" stroke="#c8553d"/><g fill="#4a7fb5"><rect x="15" y="60" width="18" height="12"/><rect x="41" y="60" width="18" height="12"/><rect x="67" y="60" width="18" height="12"/></g>',
    layers: ring + '<rect x="28" y="66" width="44" height="12" fill="#4a7fb5"/><rect x="28" y="51" width="44" height="12" fill="#2f7d6b"/><rect x="28" y="36" width="44" height="12" fill="#e8b437"/><rect x="28" y="21" width="44" height="12" fill="#c8553d"/>',
    signals: ring + '<path d="M18 38Q26 18 34 38 42 58 50 38 58 18 66 38 74 58 82 38" stroke="#4a7fb5" stroke-width="5"/><path d="M22 74V60H36V74H50V60H64V74H78" stroke="#c8553d" stroke-width="5"/>',
    bars: ring + '<rect x="22" y="60" width="12" height="16" fill="#9ccfb8"/><rect x="37" y="48" width="12" height="28" fill="#68b392"/><rect x="52" y="38" width="12" height="38" fill="#448f70"/><rect x="67" y="30" width="12" height="46" fill="#2f7d6b"/><path d="M20 25H80" stroke="#c8553d"/>',
    grid: ring + '<rect x="24" y="24" width="52" height="52" fill="#cfe0f0"/><path d="M37 24V76M50 24V76M63 24V76M24 37H76M24 50H76M24 63H76" stroke-width="1.5"/><rect x="37" y="37" width="26" height="26" fill="#d9772b"/>',
    photo: ring + '<rect x="22" y="28" width="56" height="44" fill="#cfe6f5"/><circle cx="64" cy="41" r="6" fill="#e8b437"/><path d="M22 72 40 46 54 64 62 55 78 72Z" fill="#2f7d6b"/>',
    spikes: ring + '<path d="M14 60H30L35 28 40 70 44 60H54L59 28 64 70 68 60H86" stroke="#c8553d" stroke-width="4"/>',
    protein: ring + '<path d="M24 34 40 24 56 34 44 48 28 56 40 72 58 66 62 50 78 44"/><g fill="#4a7fb5"><circle cx="24" cy="34" r="6"/><circle cx="28" cy="56" r="6"/><circle cx="78" cy="44" r="6"/></g><g fill="#2f7d6b"><circle cx="40" cy="24" r="6"/><circle cx="40" cy="72" r="6"/></g><g fill="#e8b437"><circle cx="56" cy="34" r="6"/><circle cx="58" cy="66" r="6"/></g><g fill="#c8553d"><circle cx="44" cy="48" r="6"/><circle cx="62" cy="50" r="6"/></g>',
    stones: '<circle cx="50" cy="50" r="46" fill="#f0d9a8"/><circle cx="38" cy="44" r="18" fill="#222"/><circle cx="62" cy="58" r="18" fill="#fff"/>',
    tree: ring + '<path d="M50 24 32 48 22 72M32 48 42 72M68 48 60 72"/><path d="M50 24 68 48 78 72" stroke="#c8553d" stroke-width="5"/><circle cx="50" cy="24" r="7" fill="#e8b437"/><g fill="#fff"><circle cx="32" cy="48" r="6"/><circle cx="22" cy="72" r="5"/><circle cx="42" cy="72" r="5"/><circle cx="60" cy="72" r="5"/></g><g fill="#c8553d"><circle cx="68" cy="48" r="6"/><circle cx="78" cy="72" r="5"/></g>',
    rocket: ring + '<path d="M44 68 50 86 56 68Z" fill="#e8b437"/><path d="M38 50 26 68 40 66Z M62 50 74 68 60 66Z" fill="#c8553d"/><path d="M50 14Q66 32 62 68H38Q34 32 50 14Z" fill="#dfe5ec"/><circle cx="50" cy="42" r="7" fill="#4a7fb5"/>',
    chart: ring + '<path d="M26 24V74H78"/><path d="M32 66Q58 62 72 30" stroke="#4a7fb5" stroke-width="5"/><circle cx="72" cy="30" r="6" fill="#d9772b"/>',
    chat: '<path d="M20 16H80Q90 16 90 26V60Q90 70 80 70H48L30 88V70H20Q10 70 10 60V26Q10 16 20 16Z" fill="#fff"/><circle cx="32" cy="43" r="6" fill="#2f7d6b"/><circle cx="50" cy="43" r="6" fill="#e0a030"/><circle cx="68" cy="43" r="6" fill="#c8553d"/>',
    shield: '<path d="M50 8 84 20V48Q84 76 50 92 16 76 16 48V20Z" fill="#4a7fb5"/><path d="M34 50 46 62 68 36" stroke="#fff" stroke-width="8"/>',
    joystick: '<path d="M46 34H54V64H46Z" fill="#bbb"/><circle cx="50" cy="24" r="14" fill="#c8553d"/><path d="M18 64H82L90 88H10Z" fill="#6b7fa6"/><ellipse cx="72" cy="75" rx="7" ry="4" fill="#e0a030"/>',
    board: '<rect x="8" y="8" width="84" height="84" fill="#e3b566"/><path d="M20 20H80M20 40H80M20 60H80M20 80H80M20 20V80M40 20V80M60 20V80M80 20V80" stroke-width="1.5"/><g fill="#222"><circle cx="40" cy="40" r="9"/><circle cx="60" cy="60" r="9"/><circle cx="80" cy="60" r="9"/></g><g fill="#fff"><circle cx="60" cy="40" r="9"/><circle cx="40" cy="60" r="9"/></g>'
  };

  var typeWords = {
    phd: ["PhD student", "PhD student", "PhD supervisor"],
    postdoc: ["postdoc", "Postdoc", "Postdoc supervisor"]
  };

  var boxW = 194, boxH = 150, gapX = 72, gapY = 84, edge = 8;
  var byId = {};
  people.forEach(function (p) {
    p.x = edge + p.col * (boxW + gapX);
    p.y = edge + p.row * (boxH + gapY);
    p.cx = p.x + boxW / 2;
    p.cy = p.y + boxH / 2;
    byId[p.id] = p;
  });
  var stageW = Math.max.apply(null, people.map(function (p) { return p.x + boxW; })) + edge;
  var stageH = Math.max.apply(null, people.map(function (p) { return p.y + boxH; })) + edge;

  function esc(text) {
    return String(text).replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;");
  }
  function iconSvg(name) {
    return '<svg viewBox="0 0 100 100" aria-hidden="true" fill="none" stroke="#333" stroke-width="3" stroke-linecap="round" stroke-linejoin="round">' + (icons[name] || ring) + '</svg>';
  }
  function nameLink(p) {
    return '<a class="aimap-name" href="' + esc(p.url) + '" target="_blank" rel="noopener noreferrer">' + esc(p.name) + '</a>';
  }

  /* Works out the corner points of one line and where its label sits */
  function route(link) {
    var f = byId[link.from], t = byId[link.to];
    var a = link.a || 0, b = link.b || 0, points, label;
    var side;
    if (link.path === "side-top") {
      side = t.cx > f.cx ? 1 : -1;
      points = [[f.cx + side * boxW / 2, f.cy], [t.cx + b, f.cy], [t.cx + b, t.y]];
      label = [(points[0][0] + points[1][0]) / 2, f.cy];
    } else if (f.row === t.row) {
      side = t.cx > f.cx ? 1 : -1;
      points = [[f.cx + side * boxW / 2, f.cy], [t.cx - side * boxW / 2, t.cy]];
      label = [(points[0][0] + points[1][0]) / 2, f.cy - 13];
    } else {
      var down = t.row > f.row;
      var y1 = down ? f.y + boxH : f.y, y2 = down ? t.y : t.y + boxH;
      if (f.col === t.col && a === b) {
        points = [[f.cx + a, y1], [t.cx + b, y2]];
        label = [f.cx + a, (y1 + y2) / 2];
      } else {
        var y = y1 + (y2 - y1) * (link.lane || 0.5);
        points = [[f.cx + a, y1], [f.cx + a, y], [t.cx + b, y], [t.cx + b, y2]];
        label = [points[1][0] + (points[2][0] - points[1][0]) * (link.at || 0.5), y];
      }
    }
    return { points: points, label: label };
  }

  function start() {
    var root = document.getElementById("aimap");
    if (!root) { return; }
    var viewport = root.querySelector(".aimap-viewport");
    var sizer = root.querySelector(".aimap-sizer");
    var stage = root.querySelector(".aimap-stage");
    var detail = root.querySelector(".aimap-detail");
    var list = root.querySelector(".aimap-list");
    var mapView = root.querySelector(".aimap-mapview");
    var zoomBar = root.querySelector(".aimap-zoom");
    var scale = 1, fitted = true, selected = null, viewChosen = false;

    root.querySelector(".aimap-key").innerHTML = fields.map(function (f) {
      return '<li class="f-' + f[0] + '"><i></i>' + f[1] + '</li>';
    }).join("") +
      '<li><svg viewBox="0 0 30 8" aria-hidden="true"><path d="M0 4H22" stroke="#aeb9d5" stroke-width="2"/><path d="M21 0 30 4 21 8Z" fill="#aeb9d5"/></svg>PhD or role</li>' +
      '<li><svg viewBox="0 0 30 8" aria-hidden="true"><path d="M0 4H22" stroke="#aeb9d5" stroke-width="2" stroke-dasharray="5 4"/><path d="M21 0 30 4 21 8Z" fill="#aeb9d5"/></svg>Postdoc</li>' +
      '<li><svg viewBox="0 0 30 8" aria-hidden="true"><path d="M0 4H30" stroke="#aeb9d5" stroke-width="2"/></svg>Worked together or shared</li>';

    /* Lines, labels and boxes */
    var lines = "", labels = "";
    links.forEach(function (link, i) {
      var r = route(link), p = r.points, n = p.length;
      var end = p[n - 1], before = p[n - 2], tip = "";
      var dx = Math.sign(end[0] - before[0]), dy = Math.sign(end[1] - before[1]);
      var words = link.label || typeWords[link.type][0];
      var drawn = p.slice();
      if (link.type !== "link") {
        var bx = end[0] - dx * 11, by = end[1] - dy * 11;
        tip = '<path class="aimap-tip" d="M' + end[0] + " " + end[1] + "L" + (bx - dy * 6) + " " + (by - dx * 6) + "L" + (bx + dy * 6) + " " + (by + dx * 6) + 'Z"/>';
        drawn[n - 1] = [end[0] - dx * 8, end[1] - dy * 8];
      }
      lines += '<g class="aimap-edge" data-link="' + i + '"><path' + (link.type === "postdoc" ? ' class="is-dashed"' : "") + ' d="M' + drawn.map(function (q) { return q[0] + " " + q[1]; }).join("L") + '"/>' + tip + '</g>';
      labels += '<span class="aimap-label" data-link="' + i + '" style="left:' + r.label[0] + 'px;top:' + r.label[1] + 'px">' + esc(words) + '</span>';
    });
    var boxes = people.map(function (p) {
      return '<div class="aimap-node f-' + p.field + '" data-id="' + p.id + '" style="left:' + p.x + 'px;top:' + p.y + 'px;width:' + boxW + 'px;height:' + boxH + 'px">' +
        '<button type="button" class="aimap-hit" aria-pressed="false" aria-label="Show connections of ' + esc(p.name) + '"></button>' +
        '<div class="aimap-top"><span class="aimap-icon">' + iconSvg(p.icon) + '</span>' + nameLink(p) + '</div>' +
        '<div class="aimap-role">' + esc(p.role) + '</div>' +
        (p.win ? '<div class="aimap-win">\uD83C\uDFC6 ' + p.win.map(esc).join(" \u00B7 ") + '</div>' : "") + '</div>';
    }).join("");
    stage.style.width = stageW + "px";
    stage.style.height = stageH + "px";
    stage.innerHTML = '<svg class="aimap-lines" width="' + stageW + '" height="' + stageH + '" aria-hidden="true">' + lines + '</svg>' + labels + boxes;

    /* One full card: used under the map and in the full list */
    function card(p, closable) {
      var rows = "";
      function row(title, value) {
        if (value) { rows += "<dt>" + title + "</dt><dd>" + value + "</dd>"; }
      }
      row("Now", p.now && esc(p.now));
      row("PhD", p.phd && esc(p.phd));
      row("Started in", p.start && esc(p.start));
      row("Known for", p.known && esc(p.known));
      row("Founded", p.founded && esc(p.founded));
      row("Prizes", p.prizes && p.prizes.map(function (z) { return "<div>\uD83C\uDFC6 " + esc(z) + "</div>"; }).join(""));
      row("About", p.about && esc(p.about));
      var ties = links.filter(function (l) { return l.from === p.id || l.to === p.id; }).map(function (l) {
        var out = l.from === p.id, other = byId[out ? l.to : l.from], w = typeWords[l.type];
        var says = out ? (l.fromSays || (w ? w[1] : l.label)) : (l.toSays || (w ? w[2] : l.label));
        return "<div>" + esc(other.name) + ": " + esc(says.charAt(0).toLowerCase() === says.charAt(0) ? says.charAt(0).toUpperCase() + says.slice(1) : says) + "</div>";
      }).join("");
      row("Connections", ties);
      return '<article class="aimap-card f-' + p.field + '"><div class="aimap-top"><span class="aimap-icon">' + iconSvg(p.icon) + '</span>' + nameLink(p) +
        (closable ? '<button type="button" class="aimap-close">Clear</button>' : "") + '</div><dl>' + rows + '</dl></article>';
    }
    list.innerHTML = people.map(function (p) { return card(p, false); }).join("");

    function select(id) {
      selected = id;
      var near = {};
      if (id) { near[id] = true; }
      links.forEach(function (l, i) {
        var on = id && (l.from === id || l.to === id);
        if (on) { near[l.from] = true; near[l.to] = true; }
        stage.querySelectorAll('[data-link="' + i + '"]').forEach(function (el) {
          el.classList.toggle("is-on", !!on);
          el.classList.toggle("is-off", !!id && !on);
        });
      });
      stage.querySelectorAll(".aimap-node").forEach(function (el) {
        var own = el.dataset.id === id;
        el.classList.toggle("is-on", own);
        el.classList.toggle("is-off", !!id && !near[el.dataset.id]);
        el.querySelector(".aimap-hit").setAttribute("aria-pressed", String(own));
      });
      detail.innerHTML = id ? card(byId[id], true) : "";
    }

    /* Zoom */
    function fitScale() { return Math.max(0.62, Math.min(1.5, viewport.clientWidth / stageW)); }
    function setScale(next, keepCenter) {
      var old = scale;
      var mx = viewport.scrollLeft + viewport.clientWidth / 2, my = viewport.scrollTop + viewport.clientHeight / 2;
      scale = Math.max(0.4, Math.min(2.5, next));
      sizer.style.width = Math.floor(stageW * scale) + "px";
      sizer.style.height = Math.ceil(stageH * scale) + "px";
      stage.style.transform = "scale(" + scale + ")";
      viewport.classList.toggle("is-fit", fitted);
      if (keepCenter) {
        viewport.scrollLeft = mx * scale / old - viewport.clientWidth / 2;
        viewport.scrollTop = my * scale / old - viewport.clientHeight / 2;
      }
    }
    function fit() {
      if (!viewport.clientWidth) { return; }
      fitted = true;
      setScale(fitScale(), false);
    }

    function showView(view) {
      var isMap = view === "map";
      mapView.hidden = !isMap;
      zoomBar.hidden = !isMap;
      list.hidden = isMap;
      root.querySelectorAll("[data-aimap-view]").forEach(function (b) {
        b.setAttribute("aria-pressed", String(b.dataset.aimapView === view));
      });
      if (isMap && fitted) { fit(); }
    }

    stage.addEventListener("click", function (event) {
      if (moved || event.target.closest("a")) { return; }
      var node = event.target.closest(".aimap-node");
      var id = node ? node.dataset.id : null;
      select(id && id !== selected ? id : null);
    });
    detail.addEventListener("click", function (event) {
      if (!event.target.closest(".aimap-close")) { return; }
      var hit = stage.querySelector('[data-id="' + selected + '"] .aimap-hit');
      select(null);
      if (hit) { hit.focus({ preventScroll: true }); }
    });
    root.querySelector(".aimap-bar").addEventListener("click", function (event) {
      var button = event.target.closest("button");
      if (!button) { return; }
      if (button.dataset.aimapView) { viewChosen = true; showView(button.dataset.aimapView); return; }
      var action = button.dataset.aimapZoom;
      if (action === "fit") { fit(); }
      if (action === "in" || action === "out") {
        fitted = false;
        setScale(scale * (action === "in" ? 1.25 : 0.8), true);
      }
      if (action === "full") {
        if (document.fullscreenElement) { document.exitFullscreen(); } else { root.requestFullscreen(); }
      }
    });

    var fullButton = root.querySelector('[data-aimap-zoom="full"]');
    if (!root.requestFullscreen) { fullButton.hidden = true; }
    document.addEventListener("fullscreenchange", function () {
      fullButton.textContent = document.fullscreenElement === root ? "Exit full screen" : "Full screen";
    });

    /* Drag with a mouse; touch screens already scroll by finger */
    var drag = null, moved = false;
    viewport.addEventListener("pointerdown", function (event) {
      moved = false;
      if (event.pointerType !== "mouse" || event.button !== 0) { return; }
      drag = { x: event.clientX, y: event.clientY, left: viewport.scrollLeft, top: viewport.scrollTop };
    });
    window.addEventListener("pointermove", function (event) {
      if (!drag) { return; }
      var dx = event.clientX - drag.x, dy = event.clientY - drag.y;
      if (!moved && Math.abs(dx) + Math.abs(dy) < 6) { return; }
      moved = true;
      viewport.classList.add("is-dragging");
      viewport.scrollLeft = drag.left - dx;
      viewport.scrollTop = drag.top - dy;
    });
    window.addEventListener("pointerup", function () {
      drag = null;
      viewport.classList.remove("is-dragging");
    });
    viewport.addEventListener("dragstart", function (event) { event.preventDefault(); });

    /* The tab starts hidden, so size the map when it first gets a width.
       Small screens open on the full details, which read better there. */
    var lastWidth = 0;
    function resized() {
      var width = root.clientWidth;
      if (!width || width === lastWidth) { return; }
      lastWidth = width;
      if (!viewChosen) { showView(width < 640 ? "list" : "map"); }
      if (fitted) { fit(); }
    }
    if ("ResizeObserver" in window) { new ResizeObserver(resized).observe(root); }
    window.addEventListener("resize", resized);
    select(null);
    resized();
  }

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", start);
  } else {
    start();
  }
})();
</script>
