<div align="center">

<!-- WATCHTOWER_2026_LOGO -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/camx-logo-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/camx-logo-light.svg" />
  <img alt="CAMX (Extraction Masterpiece) — 2026 Semantic Architectural Logotype" src="./assets/camx-logo-dark.svg" width="540" />
</picture>
<br />


<img src="./assets/camx-hero-world-record.png" width="100%" alt="CAMX — Extraction Masterpiece | رکورد جهانی ۹۳٫۴۳٪ در معیار Intel Image Classification" />

<br />

<p>
  <a href="./README.md"><strong>English</strong></a> &nbsp;|&nbsp; <strong>فارسی (نسخه کامل مستندات فارسی)</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/WORLD_RECORD-93.43%25_INTEL_BENCHMARK-FACC15?style=for-the-badge&labelColor=0B1120" alt="رکورد جهانی ۹۳٫۴۳٪ در Intel Image Classification" />
  <img src="https://img.shields.io/badge/SOTA_GAIN-+1.03%25_OVER_92.40%25-00FFCC?style=for-the-badge&labelColor=0B1120" alt="۱٫۰۳ درصد بالاتر از رکورد قبلی ۹۲٫۴۰٪" />
  <img src="https://img.shields.io/badge/ESTABLISHED-DEC_23%2C_2024-38BDF8?style=for-the-badge&labelColor=0B1120" alt="آغاز پژوهش از ۲۳ دسامبر ۲۰۲۴" />
  <img src="https://img.shields.io/badge/STATUS-PROPRIETARY_RESEARCH_SHOWCASE-A78BFA?style=for-the-badge&labelColor=0B1120" alt="ویترین پژوهشی — کدهای اختصاصی محفوظ است" />
</p>

<p>
  <a href="https://github.com/arshiaseyedjalili"><strong>عرشیا سیدجلیلی (ArshiaAi) ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://arshiaseyedjalili.github.io/"><strong>پورتفولیو سه‌بعدی ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/arshia-seyedjalili-11b867339"><strong>لینکدین ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:seyedjalili.ai@gmail.com"><strong>ارتباط پژوهشی</strong></a>
</p>

</div>

---

<div dir="rtl" align="right">

> ### 🏆 رکورد جهانی جدید — معیار Intel Image Classification
>
> چارچوب پژوهشی **CAMX v2** (ترکیب **Class-Attentive Mixup**، **انجماد پویا لایه‌ها / Dynamic Layer Freezing** و **تابع خطای چهاربخشی IGCE-Loss**) موفق به ثبت دقت **`۹۳٫۴۳٪`** روی داده آزمون معیار **Intel Image Classification** شد — یعنی **`+۱٫۰۳٪` بالاتر از رکورد جهانی قبلی (`۹۲٫۴۰٪`)**، همراه با کاهش نوسان پیش‌بینی در مرز تصمیم و افزایش چشمگیر تبیین‌پذیری بصری.
>
> *این مسیر پژوهشی از تاریخ **۲۳ دسامبر ۲۰۲۴ (۳ دی ۱۴۰۳)** با کامیت اولیه (`700a005`) در همین مخزن تحت عنوان **Extraction Masterpiece** آغاز شده است.*

---

## ویدیوی معرفی نحوه عملکرد پلتفرم CAMX

<div align="center">

<a href="./assets/camx-walkthrough.mp4" title="مشاهده ویدیوی Full HD عملکرد پلتفرم CAMX">
  <img src="./assets/camx-walkthrough.gif" width="100%" alt="ویدیوی عملکرد پلتفرم CAMX — نوسان مرز تصمیم، Class-Attentive Mixup، انجماد پویا لایه‌ها، تابع خطای IGCE-Loss و رکورد جهانی ۹۳٫۴۳٪" />
</a>

<p>
  <sub>🎬 ویدیوی کامل HD 1280×720 با فرمت H.264: <a href="./assets/camx-walkthrough.mp4"><strong>مشاهده / دانلود <code>assets/camx-walkthrough.mp4</code></strong></a> &nbsp;·&nbsp; تشریح ۶ مرحله‌ای معماری و نتایج</sub>
</p>

</div>

---

## ۱. مسئله علمی و انگیزه پژوهش

شبکه‌های عصبی عمیق در بینایی ماشین روی نمونه‌های واضح و با اطمینان بالا عملکرد بسیار خوبی دارند، اما هنگام مواجهه با **نمونه‌های مرزی و دارای ویژگی‌های هم‌پوشان بین کلاس‌ها** دچار **نوسان برچسب (Label Fluctuation)** و ناپایداری پیش‌بینی می‌شوند.

در بنچمارک‌های صحنه‌های طبیعی مانند **Intel Image Classification** (شامل ۶ کلاس: *Buildings، Forest، Glacier، Mountain، Sea، Street*) این چالش از سه عامل کلیدی ناشی می‌شود:

1. **هم‌پوشانی فضای ویژگی بین کلاس‌ها:** کلاس‌های مجاور از نظر بصری — به‌ویژه **یخچال و کوهستان (*Glacier ↔ Mountain*)** و **ساختمان و خیابان (*Buildings ↔ Street*)** — بافت‌ها و الگوهای نوری مشترک زیادی دارند که باعث تداخل در مرز تصمیم می‌شود.
2. **رقیق‌سازی ویژگی در روش‌های Mixup استاندارد:** روش‌های مرسوم Mixup با ترکیب خطی و یکنواخت کل پیکسل‌های تصویر ($\tilde{x} = \tau x_i + (1 - \tau) x_j$) بدون توجه به اهمیت نواحی، بافت‌های غیرمرتبط پس‌زمینه را وارد ساختارهای کلیدی شیء می‌کنند و گرادیان آموزش را در نمونه‌های مرزی منحرف می‌سازند.
3. **ناپایداری گرادیان در عمق شبکه:** به‌روزرسانی هم‌زمان و بدون کنترل تمام لایه‌های اولیه و عمیق در اپوک‌های پایانی، حساسیت به ابرپارامترها و واریانس پیش‌بینی را افزایش می‌دهد.

**پلتفرم CAMX (*Class Activation Map Mixup Attention*)** نقشه‌های فعال‌سازی کلاس (CAM) را از یک ابزار صرفاً تفسیری پس از آموزش، به یک **مکانیزم کنترلی فعال در حین آموزش** تبدیل می‌کند.

---

## ۲. اثبات تجربی رکورد جهانی (`۹۳٫۴۳٪`)

<div align="center">
  <img src="./assets/camx-benchmark-proof.png" width="100%" alt="نمودار اثبات تجربی رکورد جهانی CAMX v2 با دقت ۹۳٫۴۳٪ در برابر رکورد قبلی ۹۲٫۴۰٪" />
</div>

### روند کنترل‌شده پیشرفت آزمایش‌ها

| مرحله / سیستم | نوآوری معماری محوری | دقت روی Intel Image Classification | اختلاف نسبت به رکورد قبلی |
| :--- | :--- | :---: | :---: |
| **آموزش پایه (Base)** | شبکه CNN استاندارد با داده‌افزایی مرسوم | خط پایه (Baseline) | — |
| **CAMX v1** | پیاده‌سازی اولیه **Class-Attentive Mixup** روی نواحی متمایز | بهبود معنادار نسبت به پایه | نسخه میانی |
| **رکورد جهانی قبلی** | بالاترین نتیجه گزارش‌شده قبلی (Prior SOTA) | **۹۲٫۴۰٪** | `0.00%` (مرجع) |
| **CAMX v2 (پیشنهادی)** | **Class-Attentive Mixup + انجماد پویا لایه‌ها + تابع خطای IGCE-Loss** | **`۹۳٫۴۳٪`** | **`+۱٫۰۳٪` (رکورد جهانی جدید)** |

علاوه بر ارتقای دقت (Accuracy) به **۹۳٫۴۳٪**، این معماری دوگانه به‌طور هم‌زمان معیارهای **Precision**، **Recall** و **F1-Score** را بهبود داده، واریانس پیش‌بینی را در نمونه‌های مبهم کاهش می‌دهد و نقشه‌های توجه بصری دقیق‌تری تولید می‌کند.

---

## ۳. معماری مفهومی پلتفرم CAMX

<div align="center">
  <img src="./assets/camx-architecture-blueprint.png" width="100%" alt="معماری مفهومی پلتفرم CAMX: ترکیب Class-Attentive Mixup، انجماد پویا لایه‌ها و تابع خطای IGCE-Loss" />
</div>

### مرحله اول — Class-Attentive Mixup (ترکیب هوشمند مبتنی بر نواحی متمایز)
به‌جای ترکیب کورکورانه تمام تصویر، CAMX در حین آموزش دو گام کلیدی اجرا می‌کند:
1. **استخراج آنلاین ویژگی‌های محوری کلاس:** شناسایی نواحی تعیین‌کننده هر کلاس از طریق نقشه‌های فعال‌سازی کلاس (CAM).
2. **اعمال انتخابی Mixup:** ترکیب ویژگی‌ها صرفاً روی نواحی متمایز و حذف تداخل پس‌زمینه — که تمرکز مدل را دقیقاً بر هندسه جداکننده کلاس‌ها متمرکز می‌سازد.

### مرحله دوم — Dynamic Layer Freezing (انجماد پویا و هوشمند لایه‌ها)
لایه‌های ابتدایی شبکه خیلی زودتر از لایه‌های عمیق روی الگوهای عمومی (لبه‌ها و بافت‌ها) همگرا می‌شوند. CAMX با یک **پیش‌بینی‌کننده مبتنی بر مکانیزم توجه (Attention-Based Freeze Predictor)** وضعیت لایه‌ها را در طول گام‌های زمانی ($t_1 \rightarrow t_n$) پایش کرده و لایه‌های همگراشده‌ی ابتدایی را به‌صورت پویا منجمد می‌کند تا کل ظرفیت گرادیان صرف تخصص‌یافتگی لایه‌های عمیق در مرز تصمیم شود.

### مقایسه علمی با روش‌های رایج داده‌افزایی

| روش | آگاهی از نواحی متمایز (Saliency) | حذف نویز پس‌زمینه | انجماد پویا لایه‌ها | تابع خطای ترکیبی Margin + CAM | برتری کلیدی |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Mixup استاندارد** | ندارد (یکنواخت) | پایین | ندارد | ندارد | ترکیب پس‌زمینه غیرمرتبط در نمونه‌های مرزی |
| **CutMix** | کادر تصادفی | نسبی | ندارد | ندارد | احتمال حذف بخش اصلی شیء در برش تصادفی |
| **PuzzleMix** | آفلاین | متوسط | ندارد | ندارد | سربار محاسباتی بالا و نبود کنترل لایه‌ها |
| **CAMX v2 (پیشنهادی)** | **آنلاین مبتنی بر CAM** | **بسیار بالا (صرفاً نواحی کلیدی)** | **دارد (پیش‌بینی‌کننده توجه)** | **دارد (IGCE-Loss چهاربخشی)** | **مهار نوسان مرز تصمیم و ثبت رکورد ۹۳٫۴۳٪** |

---

## ۴. شواهد بصری CAM و مقایسه چندمعماری

<table>
  <tr>
    <td width="52%" align="center" valign="middle">
      <img src="./assets/cam-salient-focus-2.jpg" width="100%" alt="تصویر ورودی در کنار نقشه توجه CAM" />
      <br />
      <sub><strong>استخراج ویژگی‌های محوری:</strong> جداسازی دقیق نواحی متمایز کلاس از پس‌زمینه پیش از اعمال Mixup انتخابی.</sub>
    </td>
    <td width="48%" align="center" valign="middle">
      <img src="./assets/cam-salient-focus-1.jpg" width="100%" alt="نقشه حرارتی متمرکز Class-Attentive" />
      <br />
      <sub><strong>تمرکز دقیق روی ساختار هدف:</strong> جلوگیری از پخش شدن توجه مدل روی نواحی غیرمرتبط تصویر.</sub>
    </td>
  </tr>
</table>

<div align="center">
  <img src="./assets/cam-multi-backbone-grid.jpg" width="100%" alt="مقایسه نقشه‌های فعال‌سازی کلاس روی معماری‌های ResNet50 و InceptionV3 و DenseNet121" />
  <br />
  <sub><strong>تحلیل تبیین‌پذیری در چند معماری:</strong> مقایسه دقت مکانی نقشه‌های فعال‌سازی روی بک‌بون‌های <code>ResNet50</code>، <code>InceptionV3</code> و <code>DenseNet121</code>.</sub>
</div>

---

## ۵. مبانی ریاضی — تحلیل گرادیان تابع خطای چهاربخشی IGCE-Loss

<div align="center">
  <img src="./assets/igce-loss-manifold.png" width="100%" alt="تشریح ریاضی و هندسی تابع خطای چهاربخشی IGCE-Loss" />
</div>

برای تضمین همگرایی پایدار، افزایش اطمینان پیش‌بینی، ایجاد حاشیه امن میان کلاس‌ها و حفظ تبیین‌پذیری ویژگی‌های درونی، تابع خطای **Information-Guided Cross-Entropy (`IGCE-Loss`)** با چهار جمله مکمل تعریف شده است:

$$L = \text{CE}(y, p) + \lambda \cdot H(p)^{\alpha} + \beta \cdot \max\big(0,\, \gamma - \text{Margin}(y, p)\big) + \mu \cdot D_{\text{CAM}}(x, y)$$

*(ابرپارامترهای $\lambda, \alpha, \beta, \gamma, \mu$ جهت حفظ مالکیت فکری صرفاً به‌صورت نمادین ارائه شده‌اند.)*

* **جمله اول — آنتروپی متقاطع (`CE`):** هم‌ترازی احتمالات خروجی با برچسب واقعی با گرادیان $\frac{\partial \text{CE}}{\partial z_i} = p_i - y_i$.
* **جمله دوم — تنظیم‌کننده توان آنتروپی ($H(p)^\alpha$):** جریمه کردن عدم‌قطعیت بالا برای افزایش اعتماد پیش‌بینی روی نمونه‌های سخت با گرادیان $\frac{\partial H^{\alpha}}{\partial z_i} = \alpha H^{\alpha - 1} p_i (H(p) - \log p_i)$.
* **جمله سوم — حاشیه مرز تصمیم (`Margin`):** تعریف حاشیه $M = p_y - \max_{j \neq y} p_j$ و اعمال نیروی دافعه هر زمان که $\gamma - M > 0$ باشد تا کلاس واقعی از نزدیک‌ترین رقیب خود جدا شود.
* **جمله چهارم — فاصله مقابله‌ای CAM ($D_{\text{CAM}}$):** نزدیک کردن بردارهای CAM زوج‌های هم‌کلاس ($P$) و دور کردن زوج‌های غیرهم‌کلاس ($N$) در فضای ویژگی:

$$D_{\text{CAM}} = \frac{1}{|P|}\sum_{(i,j)\in P}\|c_i - c_j\|^2 - \frac{1}{|N|}\sum_{(i,j)\in N}\|c_i - c_j\|^2$$

* **گرادیان کل یکپارچه نسبت به لاجیت $z_i$:**

$$\frac{\partial L}{\partial z_i} = (p_i - y_i) + \lambda \alpha H^{\alpha - 1} p_i \big(H - \log(p_i)\big) + \beta \cdot \nabla_{z_i}(\text{Margin}) + \mu \cdot \nabla_{z_i}(D_{\text{CAM}})$$

---

## ۶. تاریخچه و اصالت دوساله پژوهش (آغاز از ۲۳ دسامبر ۲۰۲۴)

تاریخچه اصلی Git این مخزن از **۲۳ دسامبر ۲۰۲۴ (۳ دی ۱۴۰۳)** دست‌نخورده حفظ شده تا سیر تکامل این پژوهش مستند باشد:

| نقطه عطف | تاریخ / بازه | دستاورد علمی |
| :--- | :---: | :--- |
| **کامیت آغازین (`700a005`)** | **۲۳ دسامبر ۲۰۲۴** | رونمایی اولیه مسیر پژوهشی *Extraction Masterpiece* در حوزه استخراج ویژگی روی گیت‌هاب. |
| **استخراج تحلیلی IGCE-Loss** | **۲۰۲۵** | اثبات و تحلیل گرادیان تابع خطای چهاربخشی (`CE + Entropy + Margin + D_CAM`). |
| **رکورد CAMX v1 → v2** | **۲۰۲۵ – ۲۰۲۶** | یکپارچه‌سازی Class-Attentive Mixup و Dynamic Layer Freezing و ثبت رکورد جهانی **۹۳٫۴۳٪** روی Intel Image Classification (`+۱٫۰۳٪` بالاتر از `۹۲٫۴۰٪`). |

<details>
<summary><strong>آرشیو تاریخی: یادداشت اولیه پژوهشگر در ۲۳ دسامبر ۲۰۲۴</strong></summary>

<br />

<div align="center">
  <img src="https://github.com/user-attachments/assets/73095b15-5664-469a-9523-03121cb46709" width="82%" alt="کاور اولیه مخزن Extraction Masterpiece در ۲۳ دسامبر ۲۰۲۴" />
</div>

> *«سلام پژوهشگران، به‌عنوان نخستین تلاش پژوهشی خود، مقاله‌ای در حوزه استخراج ویژگی نگاشته‌ام که رکوردهای جهانی جدیدی ثبت می‌کند و زیرساخت نوینی برای پژوهش ویژگی‌ها معرفی می‌نماید.»* — **عرشیا سیدجلیلی، ۲۳ دسامبر ۲۰۲۴**

</details>

---

## ۷. تیم پژوهش

<div align="center">

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./assets/team/arshia-seyedjalili.jpg" width="150" alt="عرشیا سیدجلیلی — توسعه‌دهنده هوش مصنوعی و بنیان‌گذار پژوهش" />
      <br /><br />
      <strong>عرشیا سیدجلیلی</strong><br />
      <sub>توسعه‌دهنده هوش مصنوعی و آغازگر پژوهش</sub><br />
      <sub><a href="https://github.com/arshiaseyedjalili">@arshiaseyedjalili</a></sub>
    </td>
    <td align="center" width="33%">
      <img src="./assets/team/dr-mohammad-saber-iraji.jpg" width="150" alt="دکتر محمدصابر ایرجی — راهبر فنی" />
      <br /><br />
      <strong>دکتر محمدصابر ایرجی</strong><br />
      <sub>راهبر فنی (Technical Lead)</sub>
    </td>
    <td align="center" width="33%">
      <img src="./assets/team/dr-pouriya-khodaverdi.jpg" width="150" alt="دکتر پوریا خداوردی — پژوهشگر هوش مصنوعی" />
      <br /><br />
      <strong>دکتر پوریا خداوردی</strong><br />
      <sub>پژوهشگر هوش مصنوعی (AI Researcher)</sub>
    </td>
  </tr>
</table>

</div>

---

## ۸. حفظ مالکیت فکری و همکاری علمی

> **توجه به مالکیت فکری (IP):** این مخزن صرفاً ویترین علمی رسمی، مرجع مبانی ریاضی و سند زمان‌دار آغاز پژوهش (**۲۳ دسامبر ۲۰۲۴**) برای چارچوب **CAMX / Extraction Masterpiece** است. کدهای خط لوله آموزش، پیاده‌سازی پیش‌بینی‌کننده انجماد لایه‌ها، مقادیر دقیق ابرپارامترها و وزن‌های مدل به‌صورت اختصاصی محفوظ مانده‌اند.

برای داوری علمی، انتشار مقاله مشترک یا همکاری‌های پژوهشی و صنعتی:
* **ایمیل:** [seyedjalili.ai@gmail.com](mailto:seyedjalili.ai@gmail.com)
* **لینکدین:** [linkedin.com/in/arshia-seyedjalili-11b867339](https://www.linkedin.com/in/arshia-seyedjalili-11b867339)
* **پورتفولیو سه‌بعدی:** [https://arshiaseyedjalili.github.io/](https://arshiaseyedjalili.github.io/)

</div>
