<div align="center">

<img src="assets/profile-hero.svg" alt="Haidar Labib Izzakif — Full-Stack &amp; Applied AI Engineer" width="100%" />

<br/>

```
📍 Indonesia  •  ⚡ Offline-First Systems  •  🧠 Generative AI  •  📊 Applied Econometrics & ML
```

[![Portfolio](https://img.shields.io/badge/Live_Portfolio-haidarlabibizzakif.my.id-0284C7?style=flat-square&logo=vercel&logoColor=white)](https://haidarlabibizzakif.my.id)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-haidar--labib--izzakif-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/haidar-labib-izzakif)
[![Email](https://img.shields.io/badge/Email-haidarizzakif1%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:haidarizzakif1@gmail.com)
[![GitHub Repos](https://img.shields.io/badge/Public_Repos-16_Repositories-10B981?style=flat-square&logo=github&logoColor=white)](https://github.com/haidarlabib?tab=repositories)

---

### [ `01. Core Pillars` ](#-core-engineering-pillars) &nbsp;•&nbsp; [ `02. Featured Case Studies` ](#-featured-case-studies) &nbsp;•&nbsp; [ `03. Technical Arsenal` ](#-technical-arsenal) &nbsp;•&nbsp; [ `04. Engineering Principles` ](#-engineering-principles) &nbsp;•&nbsp; [ `05. Connect` ](#-get-in-touch)

---

</div>

<br/>

# 🏛️ Core Engineering Pillars

```
+---------------------------------------------------------------------------------------------------+
|                                  THREE SPECIALIZATION PILLARS                                     |
+-----------------------------+-------------------------------------+-------------------------------+
| 01. OFFLINE-FIRST SYSTEMS   | 02. GENERATIVE AI & VISION          | 03. APPLIED ML & DATA         |
| Flutter • Riverpod • Isar   | PyTorch • StyleGAN2 • DCGAN         | Scikit-learn • Statsmodels    |
| Atomic FIFO sync outbox,    | Unsupervised image synthesis, FID   | Econometric double-log models,|
| 3-way conflict resolution,  | evaluation, spectral normalization, | odds-ratio interpretability,  |
| and serverless cloud sync.  | and anti-leakage dataset audits.    | and interactive ML studios.   |
+-----------------------------+-------------------------------------+-------------------------------+
```

<br/>

---

# 🚀 Featured Case Studies

The following projects represent end-to-end architectures designed, engineered, and evaluated with production-level discipline.

<br/>

## 01. Haidar Plastik Inventory — Enterprise Offline-First Mobile System
> **Core Focus:** Mobile Architecture • Embedded NoSQL Persistence • Resilient Cloud Synchronization • Data Integrity

<div align="center">
  <img src="assets/haidar-plastik-arch.svg" alt="Haidar Plastik Architecture Pipeline" width="100%" />
</div>

<br/>

**Haidar Plastik** is an enterprise-grade mobile inventory management, multi-store stock opname, and cloud synchronization platform engineered to solve physical distribution challenges in retail markets where internet connectivity is intermittent or unavailable.

### Key Architectural Decisions:
* **Strict 100% Offline-First Persistence:** Master product catalogs, multi-tier pricing structures, and stock audit logs are written atomically to local high-performance **Isar Embedded NoSQL Database** (`< 5ms` write latency), guaranteeing instantaneous responsiveness without cloud dependency.
* **FIFO Outbox Synchronization Engine:** Local mutations (`CREATE`, `UPDATE`, `DELETE`) are committed locally and enqueued into a strict `SyncQueue` with deterministic state transitions (`PENDING` ➔ `PROCESSING` ➔ `SYNCED` / `FAILED` + exponential backoff with jitter).
* **Visual 3-Way Conflict Engine:** Automatically isolates and resolves data discrepancies across 3 distinct conflict states: `conflictDiff` (field divergence), `missingFromCloud` (local additions), and `missingFromLocal` (remote additions) via an interactive modal with 4 resolution strategies.
* **$0 Serverless Cloud Backend:** Interfaces with Google Sheets via custom **Google Apps Script Web App** endpoints, providing free, serverless, real-time visibility to business stakeholders.
* **Multi-Tier Unit Pricing & Price Versioning:** Incremental version tracking (`versiHarga`) with an immutable, append-only historical audit trail stored in `RiwayatHarga`.
* **Enterprise Reporting & Backup Portability:** Vector-rendered A4 PDF reports with official letterheads and timestamps, multi-sheet `.xlsx` workbooks, and encrypted local JSON database backup exports secured with **SHA-256 checksum verification**.
* **Automated Test Coverage:** Includes unit, repository, and integration test suites covering price versioning, outbox queues, multi-tenant isolation, and conflict resolution (`test/`).

<br/>

<div align="center">

```
Framework: Flutter | State: Riverpod 2.0 | DB: Isar Embedded NoSQL | Cloud: Google Apps Script + Sheets
```

**[ ➔ Explore Haidar Plastik Repository ](https://github.com/haidarlabib/haidar-plastik-inventory)** &nbsp;•&nbsp; **[ ➔ Read System Architecture Document (PDF) ](https://github.com/haidarlabib/haidar-plastik-inventory/blob/main/DOKUMENTASI_ARSITEKTUR_SISTEM_HAIDAR_PLASTIK.pdf)**

</div>

<br/>

<details>
<summary><b>🔍 View Haidar Plastik Entity Relationship &amp; Data Flow</b></summary>

<br/>

```
[ User Action ] ──► [ Isar NoSQL (Local ACID Write < 5ms) ]
                           │
                           ▼
                 [ SyncQueue (FIFO Outbox) ]
                           │
            (Background SyncWorker Batching)
                           ▼
          [ Google Apps Script REST Endpoint ]
                           │
                           ▼
          [ Google Sheets Central Master Data ]
                           │
          (Discrepancy Detected? ──► Trigger 3-Way Conflict Resolution UI)
```

</details>

<br/>
<hr/>
<br/>

## 02. Batik-Gan — Generative AI Studio & Model Quality Improvement
> **Core Focus:** Deep Learning • Unsupervised Generative Modeling • Computer Vision • Empirical Evaluation

<div align="center">
  <img src="assets/batik-gan-arch.svg" alt="Batik-Gan Deep Learning Pipeline" width="100%" />
</div>

<br/>

**Batik AI Generator** is an unsupervised Generative Artificial Intelligence (GenAI) research and deployment studio built with **PyTorch** and **Streamlit** to synthesize high-resolution ($128 	imes 128$ px) Indonesian batik patterns from an unlabeled dataset of **1,216 authentic images**.

### Mathematical & Experimental Rigor:
* **Anti-Leakage Group Split:** Dataset was audited with zero corrupt files, 0 binary duplicates, and partitioned into an **80% Training Set (972 images)** and a **20% Held-Out Test Set (244 images)** based on grouped Base IDs to ensure strictly fair, leakage-free Fréchet Inception Distance (FID) evaluation.
* **Spectral Normalization & LeakyReLU:** Applied Spectral Normalization on Discriminator convolutional layers to enforce Lipschitz continuity and prevent gradient vanishing.
* **StyleGAN2-ADA (Adaptive Discriminator Augmentation):** Implemented dynamic heuristic augmentation probability control ($r_t = \mathbb{E}[	ext{sign}(D_{	ext{real}} - 0.5)]$) to stabilize adversarial training on limited dataset sizes.
* **Safe Dihedral $D_4$ Augmentation:** Enforced geometric symmetry transformations (*Horizontal Flip, Vertical Flip, 90°/180°/270° Rotations*) without distorting cultural pattern contours.

### Empirical Evaluation Benchmark:

| Experiment | Model Architecture | Resolution | FID Score ↓ | Pairwise $L_2$ Diversity ↑ | Mode Collapse Status |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **E1 (Baseline)** | Standard DCGAN | $64 	imes 64$ | **2020.60** | 13.94 | No (Severely Blurred) |
| **E2 (Champion 🏆)** | **Improved DCGAN 128** | $128 	imes 128$ | **2.95** | **16.21** | **100% Free of Mode Collapse** |
| **E3 (Comparative)** | StyleGAN2-ADA 128 | $128 	imes 128$ | **3.98** | 1.01 | Partial (Short Training Window) |

* **Interactive Streamlit Studio:** Multi-model generator (Improved DCGAN, StyleGAN2-ADA, Baseline), random seed controller for deterministic motif reproduction, batch ZIP exports, and live comparative metrics dashboards.

<br/>

<div align="center">

```
Deep Learning: PyTorch • Torchvision | Studio: Streamlit | Metric: FID 2.95 (Best Model)
```

**[ ➔ Explore Batik-Gan Repository ](https://github.com/haidarlabib/Batik-Gan)** &nbsp;•&nbsp; **[ ➔ Inspect Research Notebook ](https://github.com/haidarlabib/Batik-Gan/blob/main/notebooks/batik_gan_improvement.ipynb)**

</div>

<br/>
<hr/>
<br/>

## 03. Wine Quality Intelligence — Machine Learning Decision Platform
> **Core Focus:** Predictive Modeling • Interpretability & Odds Ratios • Quality Control Screening • Interactive Analytics

<div align="center">
  <img src="assets/wine-quality-arch.svg" alt="Wine Quality Machine Learning Pipeline" width="100%" />
</div>

<br/>

An analytical Machine Learning web platform deployed using **Streamlit** that transforms 11 physicochemical laboratory measurements of Portuguese *"Vinho Verde"* white wines into actionable quality classifications, enabling laboratory technicians to prioritize high-potential batches before conducting formal sensory tasting panels.

### Methodology & Technical Execution:
* **9-Stage Structured ML Framework:** End-to-end pipeline covering data audit, deduplication (3,961 clean unique observations), outlier assessment, standardized feature scaling (`StandardScaler`), and stratified 80/20 train-test splitting.
* **Standardized Odds Ratio Interpretability ($eta$ Coefficients):**
  * `residual sugar` ($eta = +1.0000$, $	ext{OR} = 2.7183$): **+171.8% higher odds** of superior quality per 1 SD.
  * `density` ($eta = -1.3981$, $	ext{OR} = 0.2471$): **-75.3% lower odds** per 1 SD (lighter, fully fermented wines favored).
  * `pH` ($eta = +0.5251$, $	ext{OR} = 1.6906$) & `alcohol` ($eta = +0.4753$, $	ext{OR} = 1.6085$): Key positive drivers.
* **Quantitative Performance Validation (Test Set = 793 samples):**
  * **Accuracy:** **82.47%** (outperforming majority class baseline of 79.19%).
  * **ROC-AUC:** **82.36%** probability ranking capability.
  * **True Negative Specificity:** **94.6%** accuracy on standard table wines with low false alarm rates (34 samples).
* **Streamlit Production Features:** Single-sample prediction form with radar profile charts, batch CSV file upload with automated schema validation, confusion matrix visualization, and interactive dataset explorer.

<br/>

<div align="center">

```
Machine Learning: Scikit-learn • Python | Analytics: Plotly • Streamlit | Metric: 82.36% ROC-AUC
```

**[ ➔ Explore Wine Quality Repository ](https://github.com/haidarlabib/wine-quality)** &nbsp;•&nbsp; **[ ➔ View ML Pipeline Code ](https://github.com/haidarlabib/wine-quality/blob/main/model/train_and_export_model.py)**

</div>

<br/>
<hr/>
<br/>

## 04. Modern Developer Portfolio & Analytics Hub
> **Core Focus:** Frontend Craftsmanship • Responsive Architecture • Performance • Component Design

```
+---------------------------------------------------------------------------------------------------+
| Next.js 15 (App Router)  •  TypeScript  •  Tailwind CSS  •  Framer Motion  •  Recharts  •  Vercel |
+---------------------------------------------------------------------------------------------------+
```

A modern, responsive personal portfolio website engineered with **Next.js 15**, **TypeScript**, and **Tailwind CSS**. Features interactive skill competency radar charts with Recharts, animated project case study showcases with Framer Motion, and Web3Forms contact integration.

<br/>

<div align="center">

**[ ➔ Live Deployment: haidarlabibizzakif.my.id ](https://haidarlabibizzakif.my.id)** &nbsp;•&nbsp; **[ ➔ Explore Portfolio Source Code ](https://github.com/haidarlabib/portofolio)**

</div>

<br/>

---

# 📦 Secondary Research & Supporting Codebases

| Repository | Focus Domain | Key Technologies | Architectural Role |
|:---|:---|:---|:---|
| **[`Elasticity-DoubleLog`](https://github.com/haidarlabib/Elasticity-with-DoubleLog-Regression)** | Econometrics & Demand | Python, Statsmodels, OLS, Log-Log | Price elasticity of demand regression modeling (Skripsi research). |
| **[`haidarplastik`](https://github.com/haidarlabib/haidarplastik)** | Web & Master Data | Next.js, JavaScript, Tailwind, Supabase | Web portal companion and relational SQL catalog. |
| **[`batik-pix2pix`](https://github.com/haidarlabib/batik-pix2pix)** | Conditional GenAI | PyTorch, Pix2Pix, U-Net, PatchGAN | Paired image-to-image translation for batik pattern synthesis. |

<br/>

---

# 🛠️ Technical Arsenal

A categorized breakdown of verified programming languages, frameworks, and system tools:

```
+---------------------------------------------------------------------------------------------------+
|                                      TECHNICAL TOOLKIT MATRIX                                     |
+--------------------------+------------------------------------------------------------------------+
| CATEGORY                 | TECHNOLOGIES & TOOLS                                                   |
+--------------------------+------------------------------------------------------------------------+
| Core Languages           | Dart • Python • TypeScript • JavaScript • SQL • PHP                    |
| Mobile & Systems         | Flutter • Riverpod 2.0 • Isar Embedded NoSQL • GoRouter                |
| AI & Machine Learning    | PyTorch • Torchvision • Scikit-learn • Statsmodels • DCGAN • StyleGAN2 |
| Data & Analytics         | Pandas • NumPy • Plotly • Matplotlib • Jupyter Notebook                |
| Web & Backend            | Next.js 15 • React • Tailwind CSS • Google Apps Script • Supabase      |
| Architecture & Protocols | Offline-First Sync • FIFO Outbox Queues • 3-Way Conflict Engine        |
| DevOps & Environment     | Git • GitHub • Vercel • Docker Basics • VS Code • Android Studio       |
+--------------------------+------------------------------------------------------------------------+
```

<br/>

---

# 📐 Engineering Principles

```
+---------------------------------------------------------------------------------------------------+
| 01. BUILD FOR NETWORK FAILURE                                                                     |
| Applications must remain fully operational without connectivity. Offline-first local writes       |
| with deterministic FIFO synchronization queues always take precedence over cloud dependencies.    |
+---------------------------------------------------------------------------------------------------+
| 02. MEASURE EMPIRICALLY, DON'T GUESS                                                              |
| AI and ML architectures must be evaluated against objective mathematical benchmarks (FID,         |
| Pairwise L2 diversity, ROC-AUC) using strictly separated anti-leakage test partitions.            |
+---------------------------------------------------------------------------------------------------+
| 03. MAINTAIN STRICT DOMAIN BOUNDARIES                                                             |
| Employ Feature-First Clean Architecture, separating presentation, reactive state management,      |
| domain repositories, and storage adapters for long-term maintainability and testability.          |
+---------------------------------------------------------------------------------------------------+
| 04. PRAGMATIC INFRASTRUCTURE AT SCALE                                                             |
| Choose infrastructure that precisely matches the problem constraint. Leveraging serverless Apps   |
| Script & Google Sheets endpoints delivers enterprise value at $0 hosting overhead for SMBs.       |
+---------------------------------------------------------------------------------------------------+
```

<br/>

---

# 📬 Get In Touch

Whether you have an engineering opportunity, an applied AI research initiative, or a systems collaboration in mind, feel free to reach out:

<div align="center">

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-haidarlabibizzakif.my.id-0284C7?style=for-the-badge&logo=vercel&logoColor=white)](https://haidarlabibizzakif.my.id)
&nbsp;
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/haidar-labib-izzakif)
&nbsp;
[![Email](https://img.shields.io/badge/Email-Direct_Message-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:haidarizzakif1@gmail.com)
&nbsp;
[![GitHub](https://img.shields.io/badge/GitHub-Follow_@haidarlabib-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/haidarlabib)

<br/><br/>

```
© 2026 Haidar Labib Izzakif • Built with precision, verified data, and offline-first principles.
```

</div>
