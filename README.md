<div align="center">

<img src="./assets/camx-hero-banner.svg" width="100%" alt="CAMX — Extraction Masterpiece | Class-Attentive Mixup & Dynamic Layer Freezing (93.43% on Intel Image Classification)" />

<br /><br />

<p>
  <img src="https://img.shields.io/badge/ORIGIN-DEC_23%2C_2024-38BDF8?style=for-the-badge&labelColor=0B1120" alt="Established December 23, 2024" />
  <img src="https://img.shields.io/badge/INTEL_BENCHMARK-93.43%25_(+1.03%25)-FFB84D?style=for-the-badge&labelColor=0B1120" alt="93.43% Intel Image Classification Benchmark" />
  <img src="https://img.shields.io/badge/FRAMEWORK-CAMX_%2B_IGCE--LOSS-00FFCC?style=for-the-badge&labelColor=0B1120" alt="CAMX and IGCE-Loss" />
  <img src="https://img.shields.io/badge/RELEASE-RESEARCH_SHOWCASE-A78BFA?style=for-the-badge&labelColor=0B1120" alt="Research Showcase — Proprietary Core Withheld" />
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

## Executive Overview · معرفی پژوهش

**CAMX (*Class Activation Map Mixup Attention*)** — initiated in this repository on **December 23, 2024** under the research track **Extraction Masterpiece** — is a computer vision training and representation-stabilization framework designed to resolve **decision-boundary label fluctuation** in deep visual classifiers.

While modern deep networks excel on high-confidence visual samples, they frequently exhibit prediction variance on **inter-class borderline samples** due to:
1. Overlapping feature distributions across semantically adjacent classes,
2. Elevated epistemic uncertainty near class decision boundaries, and
3. Gradient instability across hierarchical network depths during uniform augmentation.

**CAMX** resolves this through a unified three-part scientific paradigm — **Class-Attentive Mixup**, **Dynamic Layer Freezing**, and the **Four-Term Information-Guided Cross-Entropy Loss (IGCE-Loss)** — achieving **93.43% test accuracy** on the **Intel Image Classification** benchmark, outperforming the previously reported **92.40%** record by **+1.03%**.

<div dir="rtl" align="right">

> **خلاصه فارسی:** پروژه پژوهشی **CAMX** (شروع‌شده در همین مخزن از **۲۳ دسامبر ۲۰۲۴ / دی ۱۴۰۳**) یک چارچوب نوین در **بینایی ماشین تبیین‌پذیر** برای مهار نوسان پیش‌بینی (Label Fluctuation) در نمونه‌های نزدیک به مرز تصمیم است. ترکیب **Class-Attentive Mixup**، مکانیزم **انجماد پویا لایه‌ها (Dynamic Layer Freezing)** و تابع خطای چهاربخشی **IGCE-Loss** منجر به ثبت دقت **۹۳٫۴۳٪** روی معیار **Intel Image Classification** (بیش از ۱ درصد بالاتر از رکورد قبلی **۹۲٫۴۰٪**) شده است. به‌منظور حفظ مالکیت فکری، این مخزن صرفاً مستندات علمی، مبانی ریاضی و نتایج تجربی را نمایش می‌دهد و کدهای اجرایی و تنظیمات اختصاصی منتشر نشده‌اند.

</div>

---

## Empirical Benchmark Milestone · رکورد تجربی

<div align="center">
  <img src="./assets/camx-benchmark-chart.svg" width="100%" alt="CAMX v2 Empirical Benchmark Progression: 93.43% vs 92.40% Previous Record on Intel Image Classification" />
</div>

| Model / Stage | Architecture Focus | Intel Image Classification (Test) | Status |
| :--- | :--- | :---: | :--- |
| **Base Training** | Standard supervised CNN baseline | Baseline | Reference |
| **CAMX v1** | Class-Attentive Mixup prototype | Improved over Base | Iteration 1 |
| **Previous Reported Record** | Prior State-of-the-Art benchmark | **92.40%** | Prior SOTA |
| **CAMX v2 (Proposed)** | Class-Attentive Mixup + Dynamic Layer Freezing + IGCE-Loss | **93.43%** (**`+1.03%`**) | **Surpassed SOTA** |

---

## High-Level Scientific Architecture

<div align="center">
  <img src="./assets/camx-architecture-overview.svg" width="100%" alt="CAMX High-Level Architecture: Class-Attentive Mixup, Dynamic Layer Freezing, and Four-Term IGCE-Loss" />
</div>

### Why Standard Mixup Breaks Down Near Boundaries
Conventional Mixup blends entire image tensors uniformly regardless of sample difficulty or spatial relevance. For ambiguous borderline samples, uniform blending mixes non-discriminative background textures into class-defining structures — diluting gradient signal where precision matters most.

### The CAMX Scientific Edge
1. **Class-Attentive Mixup (Saliency-Guided Feature Selection):** Extracts core class-specific regions via Class Activation Maps during training and applies selective mixing strictly over salient discriminative regions — reinforcing class-defining geometry while suppressing background interference.
2. **Dynamic Layer Freezing (Adaptive Hierarchical Control):** Tracks layer representations across training steps and uses an attention-based freeze predictor to selectively freeze stabilized early layers, protecting general low-level filters while concentrating gradient capacity on deeper class-specific layers.
3. **Visual Interpretability by Construction:** Rather than treating CAMs solely as a post-hoc diagnostic tool, CAMX brings activation maps directly into the optimization loop — improving both quantitative accuracy and qualitative saliency localization.

---

## Visual Saliency & Multi-Backbone Evidence

<table>
  <tr>
    <td width="52%" align="center" valign="middle">
      <img src="./assets/cam-salient-focus-2.jpg" width="100%" alt="Input image vs Class Activation Map salient focus" />
      <br />
      <sub><strong>Salient Feature Extraction:</strong> Isolating class-defining regions before selective mixup.</sub>
    </td>
    <td width="48%" align="center" valign="middle">
      <img src="./assets/cam-salient-focus-1.jpg" width="100%" alt="Class-Attentive Saliency Heatmap Localization" />
      <br />
      <sub><strong>Discriminative Localization:</strong> Concentrating attention on core class structure rather than background noise.</sub>
    </td>
  </tr>
</table>

<div align="center">
  <img src="./assets/cam-multi-backbone-grid.jpg" width="100%" alt="Multi-Backbone Class Activation Map Interpretability Comparison across ResNet50, InceptionV3, and DenseNet121" />
  <br />
  <sub><strong>Cross-Architecture Activation Analysis:</strong> Comparing spatial saliency sharpness across multi-class visual concepts and CNN backbones (ResNet50, InceptionV3, DenseNet121).</sub>
</div>

---

## Theoretical Foundation — Four-Term IGCE-Loss

To stabilize optimization and enforce explicit decision-boundary geometry, we formulate the **Information-Guided Cross-Entropy Loss (`IGCE-Loss`)** combining four complementary objectives:

<div align="center">
  <img src="./assets/igce-loss-theory.svg" width="100%" alt="Four-Term IGCE-Loss Formulation" />
</div>

$$L = \text{CE}(y, p) + \lambda \cdot H(p)^{\alpha} + \beta \cdot \max\big(0,\, \gamma - \text{Margin}(y, p)\big) + \mu \cdot D_{\text{CAM}}(x, y)$$

Where:
* $\text{CE}(y, p)$ enforces calibrated probability alignment with ground-truth labels $y$.
* $H(p) = -\sum_j p_j \log(p_j)$ penalizes high prediction entropy to reduce ambiguity on hard samples.
* $\text{Margin}(y, p) = p_y - \max_{j \neq y} p_j$ widens separation between the true class and its closest competing class.
* $D_{\text{CAM}}(x, y)$ introduces a **contrastive CAM distance** over positive (same-class) pairs $P$ and negative (different-class) pairs $N$:

$$D_{\text{CAM}} = \frac{1}{|P|}\sum_{(i,j)\in P}\|c_i - c_j\|^2 - \frac{1}{|N|}\sum_{(i,j)\in N}\|c_i - c_j\|^2$$

Yielding the unified logit-space gradient structure:

$$\frac{\partial L}{\partial z_i} = (p_i - y_i) + \lambda \alpha H^{\alpha - 1} p_i \big(H - \log(p_i)\big) + \beta \cdot \nabla_{z_i}(\text{Margin}) + \mu \cdot \nabla_{z_i}(D_{\text{CAM}})$$

> *Symbolic weights $(\lambda, \alpha, \beta, \gamma, \mu)$, scheduling policies, and dynamic freeze predictors remain proprietary and are intentionally omitted from public release.*

---

## Research Timeline & Origin (`Est. December 23, 2024`)

This repository preserves the original Git history from **December 23, 2024**, documenting the continuous multi-year evolution of this research track:

| Milestone | Period | Deliverable |
| :--- | :--- | :--- |
| **Genesis Commit (`700a005`)** | **Dec 23, 2024** | Initial public announcement of the *Extraction Masterpiece* feature-extraction research track on GitHub. |
| **IGCE-Loss Derivation** | **2025** | Analytical gradient derivation of the four-term Information-Guided Cross-Entropy objective (`CE + Entropy + Margin + D_CAM`). |
| **CAMX v1 → v2 Architecture** | **2025 – 2026** | Integration of Class-Attentive Mixup with Dynamic Layer Freezing, achieving **93.43%** on Intel Image Classification (`+1.03%` over `92.40%`). |

<details>
<summary><strong>Archive: Original Researcher Note (December 23, 2024)</strong></summary>

<br />

<div align="center">
  <img src="https://github.com/user-attachments/assets/73095b15-5664-469a-9523-03121cb46709" width="85%" alt="Original December 23, 2024 Extraction Masterpiece Cover" />
</div>

> *Hello researchers,*  
> *As my first research endeavor, I have written an article on the topic of feature extraction, which sets new global records and introduces an innovation in creating a novel infrastructure and platform for feature research. Join me in understanding and realizing this groundbreaking concept.*  
> — **Arshia Seyed Jalili**, December 23, 2024

</details>

---

## Research Team

<div align="center">

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./assets/team/arshia-seyedjalili.jpg" width="150" alt="Arshia Seyedjalili — AI Developer" />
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

## Intellectual Property & Collaboration

> **Scientific Transparency & IP Notice:** This repository serves as the official public research showcase, theoretical reference, and timestamped origin record (**Est. December 23, 2024**) for **CAMX / Extraction Masterpiece**. Proprietary training pipelines, hyperparameter schedules, and checkpoint weights are withheld from public distribution.

For academic peer review, joint publications, or industrial computer vision collaboration:
* **Email:** [seyedjalili.ai@gmail.com](mailto:seyedjalili.ai@gmail.com)
* **LinkedIn:** [linkedin.com/in/arshia-seyedjalili-11b867339](https://www.linkedin.com/in/arshia-seyedjalili-11b867339)
* **Interactive 3D Portfolio:** [https://arshiaseyedjalili.github.io/](https://arshiaseyedjalili.github.io/)

<div align="center">
  <sub><strong>CAMX · Extraction Masterpiece</strong> — Initiated December 23, 2024 by <strong>Arshia Seyedjalili (ArshiaAi)</strong> · Licensed under Apache-2.0</sub>
</div>
