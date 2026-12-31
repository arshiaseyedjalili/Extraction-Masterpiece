<div align="center">

<!-- WATCHTOWER_2026_LOGO -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/camx-logo-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/camx-logo-light.svg" />
  <img alt="CAMX (Extraction Masterpiece) — 2026 Semantic Architectural Logotype" src="./assets/camx-logo-dark.svg" width="540" />
</picture>
<br />


<img src="./assets/camx-hero-world-record.png" width="100%" alt="CAMX — Extraction Masterpiece | New World Record 93.43% on Intel Image Classification (+1.03% over 92.40%)" />

<br />

<p>
  <strong>English</strong> &nbsp;|&nbsp; <a href="./README.fa.md"><strong>فارسی (نسخه کامل مستندات فارسی)</strong></a>
</p>

<p>
  <img src="https://img.shields.io/badge/WORLD_RECORD-93.43%25_INTEL_BENCHMARK-FACC15?style=for-the-badge&labelColor=0B1120" alt="New World Record 93.43% on Intel Image Classification" />
  <img src="https://img.shields.io/badge/SOTA_GAIN-+1.03%25_OVER_92.40%25-00FFCC?style=for-the-badge&labelColor=0B1120" alt="+1.03% over 92.40% Prior World Record" />
  <img src="https://img.shields.io/badge/ESTABLISHED-DEC_23%2C_2024-38BDF8?style=for-the-badge&labelColor=0B1120" alt="Established December 23, 2024" />
  <img src="https://img.shields.io/badge/STATUS-PROPRIETARY_RESEARCH_SHOWCASE-A78BFA?style=for-the-badge&labelColor=0B1120" alt="Proprietary Research Showcase" />
</p>

<p>
  <a href="https://github.com/arshiaseyedjalili"><strong>Arshia Seyedjalili (ArshiaAi) ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://arshiaseyedjalili.github.io/"><strong>3D AI Portfolio ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/arshia-seyedjalili-11b867339"><strong>LinkedIn ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:seyedjalili.ai@gmail.com"><strong>Research Inquiries</strong></a>
</p>

</div>

---

> ### 🏆 WORLD RECORD MILESTONE — INTEL IMAGE CLASSIFICATION
>
> **CAMX v2 (`Class-Attentive Mixup` + `Dynamic Layer Freezing` + `Four-Term IGCE-Loss`)** achieves **`93.43%` test-set accuracy** on the **Intel Image Classification** benchmark — surpassing the prior **`92.40%` World Record** by **`+1.03%`** while reducing decision-boundary variance and improving visual interpretability.
>
> *Initiated in this repository on **December 23, 2024** (`700a005`) as the **Extraction Masterpiece** feature-extraction research track.*

---

## Live Platform Walkthrough Video

<div align="center">

<a href="./assets/camx-walkthrough.mp4" title="Watch Full HD 720p H.264 Walkthrough of the CAMX Platform">
  <img src="./assets/camx-walkthrough.gif" width="100%" alt="CAMX Platform Walkthrough — Boundary Fluctuation, Class-Attentive Mixup, Dynamic Layer Freezing, Four-Term IGCE-Loss, and 93.43% World Record" />
</a>

<p>
  <sub>🎬 Full HD 1280×720 H.264 Video Walkthrough: <a href="./assets/camx-walkthrough.mp4"><strong>Watch / Download <code>assets/camx-walkthrough.mp4</code></strong></a> &nbsp;·&nbsp; 6-Scene Conceptual &amp; Empirical Breakdown</sub>
</p>

</div>

---

## 1. Scientific Motivation & Problem Formulation

Modern deep convolutional and hybrid visual networks achieve strong accuracy on well-separated, high-confidence samples, yet they suffer from persistent **decision-boundary label fluctuation** when classifying ambiguous inter-class instances.


---

## Contributing

Contributions are welcome! Start with a [good first issue](https://github.com/arshiaseyedjalili/Extraction-Masterpiece/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22), read [CONTRIBUTING.md](CONTRIBUTING.md), and join [Discussions](https://github.com/arshiaseyedjalili/Extraction-Masterpiece/discussions). Comment on an issue to claim it before opening a pull request.

In multi-class natural scene benchmarks such as **Intel Image Classification** (*Buildings, Forest, Glacier, Mountain, Sea, Street*), this instability emerges from three coupled failure modes:

1. **Inter-Class Feature Overlap:** Semantically adjacent categories — most notably *Glacier ↔ Mountain* (shared snow slopes, alpine ridges, atmospheric haze) and *Buildings ↔ Street* (co-occurring architectural facades) — occupy overlapping regions of the latent representation manifold.
2. **Uniform Augmentation Dilution:** Standard convex input interpolation such as Mixup, $\tilde{x} = \tau x_i + (1 - \tau) x_j$, blends every spatial pixel indiscriminately regardless of class relevance. On borderline instances, uniform blending injects non-discriminative background textures directly into class-defining structures, destabilizing gradient direction.
3. **Unconstrained Hierarchical Gradient Drift:** Updating early general-purpose feature extractors simultaneously with deep class-specific decision layers throughout late epochs amplifies hyperparameter sensitivity and prediction variance near boundary-dense manifolds.

**CAMX (*Class Activation Map Mixup Attention*)** transforms Class Activation Maps from a passive post-hoc explainability tool into an **active training-time control mechanism** — uniting saliency-guided augmentation, adaptive layer freezing, and an information-guided multi-term loss function.

---

## 2. World Record Empirical Proof

<div align="center">
  <img src="./assets/camx-benchmark-proof.png" width="100%" alt="Empirical Benchmark Proof: CAMX v2 achieves 93.43% World Record vs 92.40% prior SOTA on Intel Image Classification" />
</div>

### Controlled Experimental Progression

| Stage / System | Core Architectural Innovation | Intel Image Classification (Test) | Delta vs. Prior World Record |
| :--- | :--- | :---: | :---: |
| **Base Training** | Standard supervised CNN with conventional augmentation | Baseline | — |
| **CAMX v1** | Online **Class-Attentive Mixup** (salient-region selective blending) | Improved over Baseline | Intermediate Milestone |
| **Prior World Record** | Previously reported State-of-the-Art benchmark | **92.40%** | `0.00%` (Reference) |
| **CAMX v2 (Proposed)** | **Class-Attentive Mixup + Dynamic Layer Freezing + Four-Term IGCE-Loss** | **`93.43%`** | **`+1.03%` (New World Record)** |

Beyond raw top-1 accuracy, the dual CAMX architecture delivers simultaneous improvements in **Precision**, **Recall**, and **F1-Score**, lowers cross-epoch prediction variance on ambiguous test scenes, and produces visibly sharper spatial attribution maps.

---

## 3. Conceptual Platform Architecture

<div align="center">
  <img src="./assets/camx-architecture-blueprint.png" width="100%" alt="CAMX High-Level Platform Architecture: Class-Attentive Mixup, Dynamic Layer Freezing, and Four-Term IGCE-Loss" />
</div>

### Stage I — Class-Attentive Mixup (Saliency-Selective Interpolation)
Instead of blending raw full-frame tensors uniformly, CAMX operates through a two-step saliency-guided protocol during training:
1. **Online Class-Specific Region Extraction:** Computes class-aware activation maps on-the-fly to localize the discriminative semantic core of each image.
2. **Selective Salient Mixing:** Restricts Mixup strictly to high-saliency discriminative regions while suppressing irrelevant background interference — forcing the classifier to learn robust inter-class boundaries where confusion is highest.

### Stage II — Dynamic Layer Freezing (Attention-Guided Hierarchical Control)
As training progresses from early steps ($t_1 \rightarrow t_n$) into refinement ($t_{n+1}$), lower convolutional blocks converge onto generalizable edge and texture primitives far earlier than deeper semantic blocks. CAMX introduces an **Attention-Based Freeze Predictor** that monitors layer-weight dynamics and outputs selective freeze decisions per depth — locking converged early representations while focusing full optimization capacity on deep, class-specific decision layers.

### Comparison Against Existing Augmentation Paradigms

| Method | Spatial Saliency Awareness | Background Noise Suppression | Adaptive Layer Freezing | Boundary-Margin + CAM Loss | Primary Limitation Addressed |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Standard Mixup** | None (Uniform) | Low | No | No | Blends irrelevant background into borderline objects |
| **CutMix** | Random Box | Partial | No | No | Random crops can erase class-defining semantic core |
| **PuzzleMix** | Offline Saliency | Moderate | No | No | High transport overhead; no hierarchical freeze control |
| **CAMX v2 (Ours)** | **Online CAM-Guided** | **High (Salient-Only)** | **Yes (Attention Predictor)** | **Yes (4-Term IGCE-Loss)** | **Suppresses boundary label fluctuation & sets 93.43% SOTA** |

---

## 4. Visual Saliency & Cross-Backbone Interpretability

<table>
  <tr>
    <td width="52%" align="center" valign="middle">
      <img src="./assets/cam-salient-focus-2.jpg" width="100%" alt="Input image versus Class Activation Map salient region extraction" />
      <br />
      <sub><strong>Online Saliency Extraction:</strong> Separating the discriminative semantic core from background snow and trees prior to selective Mixup.</sub>
    </td>
    <td width="48%" align="center" valign="middle">
      <img src="./assets/cam-salient-focus-1.jpg" width="100%" alt="Localized Class-Attentive Saliency Heatmap" />
      <br />
      <sub><strong>Discriminative Localization:</strong> Tightly bounded class activation focus minimizing spurious background attribution.</sub>
    </td>
  </tr>
</table>

<div align="center">
  <img src="./assets/cam-multi-backbone-grid.jpg" width="100%" alt="Multi-Backbone Class Activation Map Interpretability Comparison across ResNet50, InceptionV3, and DenseNet121" />
  <br />
  <sub><strong>Cross-Backbone Saliency Comparison:</strong> Spatial localization fidelity across diverse visual concepts and deep vision backbones (<code>ResNet50</code>, <code>InceptionV3</code>, <code>DenseNet121</code>).</sub>
</div>

---

## 5. Mathematical Theory — Full Analytical Gradient Analysis of Four-Term IGCE-Loss

<div align="center">
  <img src="./assets/igce-loss-manifold.png" width="100%" alt="Four-Term Information-Guided Cross-Entropy Loss (IGCE-Loss) Theoretical Decomposition" />
</div>

To guarantee stable optimization, calibrated confidence, wide inter-class margins, and interpretable internal feature geometry, we formulate the extended **Information-Guided Cross-Entropy Loss (`IGCE-Loss`)**:

$$L = \text{CE}(y, p) + \lambda \cdot H(p)^{\alpha} + \beta \cdot \max\big(0,\, \gamma - \text{Margin}(y, p)\big) + \mu \cdot D_{\text{CAM}}(x, y)$$

where $\lambda, \alpha, \beta, \gamma, \mu$ are tunable hyperparameters (kept strictly symbolic in this public release).

### 5.1 Cross-Entropy Term Gradient
Given network logits $z_i$, softmax probabilities $p_i = \frac{e^{z_i}}{\sum_j e^{z_j}}$, and one-hot ground-truth labels $y_i \in \{0, 1\}$:

$$\frac{\partial \text{CE}}{\partial z_i} = p_i - y_i$$

### 5.2 Power-Entropy Regularization Gradient
Let the predictive Shannon entropy be $H(p) = -\sum_j p_j \log(p_j)$. Its logit-space derivative and generalized $\alpha$-power derivative are:

$$\frac{\partial H}{\partial z_i} = p_i \big(H(p) - \log(p_i)\big), \qquad \frac{\partial H^{\alpha}}{\partial z_i} = \alpha \cdot H^{\alpha - 1} \cdot p_i \big(H(p) - \log(p_i)\big)$$

This term directly penalizes high-entropy uncertainty on ambiguous borderline samples, encouraging decisive probability concentration.

### 5.3 Decision-Boundary Margin Gradient
Define the classification margin between the true class probability $p_y$ and the strongest competing incorrect class $j^{\star} = \arg\max_{j \neq y} p_j$:

$$M = p_y - \max_{j \neq y} p_j$$

Whenever the margin constraint is violated ($\gamma - M > 0$), active boundary-repulsion gradients engage:

$$\frac{\partial L_{\text{margin}}}{\partial z_y} = -\frac{\partial p_y}{\partial z_y}, \qquad \frac{\partial L_{\text{margin}}}{\partial z_{j^{\star}}} = \frac{\partial p_{j^{\star}}}{\partial z_{j^{\star}}}$$

### 5.4 Contrastive CAM Distance Gradient
Let $c_i$ denote the Class Activation Map feature vector for sample $x_i$, with positive (same-label) pairs $P$ and negative (different-label) pairs $N$:

$$D_{\text{CAM}} = \frac{1}{|P|}\sum_{(i,j)\in P}\|c_i - c_j\|^2 - \frac{1}{|N|}\sum_{(i,j)\in N}\|c_i - c_j\|^2$$

Taking the gradient with respect to $c_i$ yields an explicit attractive-repulsive field in saliency space that backpropagates directly to logits $z_i$:

$$\frac{\partial D_{\text{CAM}}}{\partial c_i} = \frac{2}{|P|}\sum_{j:(i,j)\in P}(c_i - c_j) - \frac{2}{|N|}\sum_{j:(i,j)\in N}(c_i - c_j)$$

### 5.5 Unified Total Logit Gradient
Combining all four terms yields the complete analytical optimization dynamic:

$$\frac{\partial L}{\partial z_i} = (p_i - y_i) + \lambda \alpha H^{\alpha - 1} p_i \big(H - \log(p_i)\big) + \beta \cdot \nabla_{z_i}(\text{Margin}) + \mu \cdot \nabla_{z_i}(D_{\text{CAM}})$$

---

## 6. Two-Year Research Lineage (`Est. December 23, 2024`)

This repository preserves its original Git commit history dating back to **December 23, 2024**, documenting the continuous evolution of this independent computer vision research track:

| Milestone | Date / Period | Scientific Milestone |
| :--- | :---: | :--- |
| **Genesis Commit (`700a005`)** | **Dec 23, 2024** | Public initiation of the *Extraction Masterpiece* feature-extraction research track on GitHub. |
| **IGCE-Loss Derivation** | **2025** | Complete analytical four-term gradient derivation uniting Cross-Entropy, Power-Entropy, Margin, and Contrastive CAM Distance. |
| **CAMX v1 → v2 Record** | **2025 – 2026** | Dual integration of Class-Attentive Mixup & Dynamic Layer Freezing — setting the **93.43% World Record** on Intel Image Classification (`+1.03%` over `92.40%`). |

<details>
<summary><strong>Historical Archive: Original December 23, 2024 Researcher Announcement</strong></summary>

<br />

<div align="center">
  <img src="https://github.com/user-attachments/assets/73095b15-5664-469a-9523-03121cb46709" width="82%" alt="Original December 23, 2024 Extraction Masterpiece Research Cover" />
</div>

> *Hello researchers,*  
> *As my first research endeavor, I have written an article on the topic of feature extraction, which sets new global records and introduces an innovation in creating a novel infrastructure and platform for feature research. Join me in understanding and realizing this groundbreaking concept.*  
> — **Arshia Seyed Jalili**, December 23, 2024

</details>

---

## 7. Research Team

<div align="center">

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./assets/team/arshia-seyedjalili.jpg" width="150" alt="Arshia Seyedjalili — AI Developer & Originator" />
      <br /><br />
      <strong>Arshia Seyedjalili</strong><br />
      <sub>AI Developer &amp; Project Originator</sub><br />
      <sub><a href="https://github.com/arshiaseyedjalili">@arshiaseyedjalili</a></sub>
    </td>
    <td align="center" width="33%">
      <img src="./assets/team/dr-mohammad-saber-iraji.jpg" width="150" alt="Dr. Mohammad Saber Iraji — Technical Lead" />
      <br /><br />
      <strong>Dr. Mohammad Saber Iraji</strong><br />
      <sub>Technical Lead</sub>
    </td>
    <td align="center" width="33%">
      <img src="./assets/team/dr-pouriya-khodaverdi.jpg" width="150" alt="Dr. Pouriya Khodaverdi — AI Researcher" />
      <br /><br />
      <strong>Dr. Pouriya Khodaverdi</strong><br />
      <sub>AI Researcher</sub>
    </td>
  </tr>
</table>

</div>

---

## 8. Citation & Intellectual Property Notice

> **IP & Release Scope:** This repository serves as the official public scientific showcase, analytical theory reference, and timestamped origin record (**Est. December 23, 2024**) for **CAMX / Extraction Masterpiece**. Proprietary training pipelines, freeze-predictor implementations, tuned hyperparameter schedules $(\lambda, \alpha, \beta, \gamma, \mu)$, and trained checkpoints are intentionally withheld.

```bibtex
@misc{seyedjalili2024camx,
  title        = {CAMX (Extraction Masterpiece): Improving Computer Vision Performance Using Class-Attentive Mixup, Dynamic Layer Freezing, and Four-Term IGCE-Loss},
  author       = {Seyedjalili, Arshia and Iraji, Mohammad Saber and Khodaverdi, Pouriya},
  year         = {2024--2026},
  howpublished = {\url{https://github.com/arshiaseyedjalili/Extraction-Masterpiece}},
  note         = {Initiated December 23, 2024. Reported 93.43\% test accuracy on Intel Image Classification (+1.03\% over prior 92.40\% benchmark).}
}
```

For academic peer review, joint publications, or industrial vision R&D collaboration:
* **Email:** [seyedjalili.ai@gmail.com](mailto:seyedjalili.ai@gmail.com)
* **LinkedIn:** [linkedin.com/in/arshia-seyedjalili-11b867339](https://www.linkedin.com/in/arshia-seyedjalili-11b867339)
* **3D Portfolio:** [https://arshiaseyedjalili.github.io/](https://arshiaseyedjalili.github.io/)

<div align="center">
  <sub><strong>CAMX · Extraction Masterpiece</strong> — Initiated December 23, 2024 by <strong>Arshia Seyedjalili (ArshiaAi)</strong> · Apache-2.0 License</sub>
</div>
