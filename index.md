---
layout: default
title: Yuyang Jiang
---

<!-- ============================================================
     Yuyang Jiang — Academic Homepage
     Undergraduate · Communication Engineering · Xidian University
     ============================================================ -->

<section id="about" class="hero">
  <div class="hero-content">
    <h1>{{ site.title }}</h1>
    <p class="subtitle">
      Undergraduate Student · Communication Engineering
    </p>
    <p class="subtitle-secondary">
      <span class="icon">🏸</span> Badminton Enthusiast
    </p>
    <p class="affiliation">
      <a href="https://en.xidian.edu.cn/" target="_blank" rel="noopener">Xidian University</a>
    </p>
    <p class="intro">
      I am an undergraduate student in Communication Engineering at Xidian University,
      with broad interests in <strong>machine learning</strong>, <strong>signal processing</strong>,
      and <strong>multimedia communication</strong>.
      I enjoy building things from scratch to understand how they work, and applying
      algorithmic ideas to real-world signal and data problems.
      Outside of research and coding, I am an enthusiastic badminton player and enjoy competitive training.
    </p>
    <div class="hero-links">
      <a href="https://github.com/{{ site.github_username }}" target="_blank" rel="noopener">GitHub</a>
      <span class="dot">·</span>
      <a href="mailto:{{ site.email }}">Email</a>
    </div>
  </div>
</section>

---

## Research Interests

<div class="interests-grid" markdown="1">
- **Machine Learning** — classical algorithms, implementation from scratch, understanding fundamentals
- **Signal Processing** — representation, compression, transformation of signals
- **Multimedia Communication** — efficient transmission of high-dimensional media data
- **Digital Human Communication** — blendshape compression, real-time facial animation pipelines
- **Representation Learning** — PCA, dimensionality reduction, sparse coding
- **Learning-based Communication Systems** — applying ML to communication engineering problems
</div>

---

## Selected Projects

### Machine Learning Foundations from Scratch

[GitHub →](https://github.com/jiangyuyang66-creator/ml-foundations-from-scratch){: .project-link }

A NumPy-based implementation and experimental study of classical machine learning algorithms. Every algorithm is built from first principles using only NumPy — no high-level model-training APIs.

**Modules**: Linear regression, logistic regression, multi-class classification, feedforward neural networks, backpropagation, regularization, bias-variance analysis.

**Highlights**:
- Mathematical formulation with clear notation
- Fully vectorized NumPy implementation
- Reproducible Jupyter notebooks with experiments and visualizations
- Comprehensive unit tests (110 tests)
- Self-contained: no TensorFlow, PyTorch, or scikit-learn model classes

---

### Digital Human Blendshape Compression

[GitHub →](https://github.com/jiangyuyang66-creator/digital-human-blendshape-compression){: .project-link }

A research-oriented project on parameter-level compression for digital human facial animation. Studies PCA-based low-dimensional coding and sparse residual compensation for 52-dimensional ARKit-compatible blendshape coefficients.

**Key results**:
- PCA *k* = 20 achieves **2.60×** theoretical dimensional compression (52 → 20)
- Sparse residual compensation at *T* = 0.20 reduces Max Error from 0.536 → 0.200 (**62.7% reduction**)
- Only **0.194%** of frame–channel positions require correction
- Future direction: end-to-end real-time pipeline (MediaPipe → network → UE MetaHuman)

---

## Personal Interests

{: .section-title}

I enjoy badminton as a long-term sport. It helps me maintain focus, discipline, and consistency — qualities that also shape the way I approach technical learning and research projects. Training and competition have taught me the value of persistent, incremental improvement, which I carry into my academic work.

---

## Learning Notes

I maintain structured learning notes and implementations for machine learning, signal processing, and related topics. My approach emphasizes understanding fundamentals through implementation and experimentation.

- [Machine Learning Foundations](https://github.com/jiangyuyang66-creator/ml-foundations-from-scratch) — from-scratch algorithm implementations
- [Digital Human Blendshape Compression](https://github.com/jiangyuyang66-creator/digital-human-blendshape-compression) — PCA + sparse residual research project

---

## Technical Skills

<div class="skills-grid" markdown="1">
**Languages**: Python  
**Scientific Computing**: NumPy, SciPy, scikit-learn  
**Visualization**: Matplotlib, Jupyter Notebook  
**Tools**: Git, GitHub, command-line workflow  
**Machine Learning**: Linear/logistic regression, neural networks, PCA, gradient-based optimization  
**Signal Processing**: Dimensionality reduction, sparse representation
</div>

---

## Contact

{: .section-title}

- **Email**: [{{ site.email }}](mailto:{{ site.email }})
- **GitHub**: [{{ site.github_username }}](https://github.com/{{ site.github_username }})
- **Location**: Xi'an, China

---

<p class="footer-note">
  &copy; {{ site.time | date: '%Y' }} Yuyang Jiang. Built with Jekyll. Hosted on GitHub Pages.
</p>
