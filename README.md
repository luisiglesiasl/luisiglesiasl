<p align="center">
  <img src="assets/profile-banner.svg" alt="Luis Iglesias — Strategy, Operations, Data Analytics & FinTech Builder" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/luisiglesias2026/">
    <img src="https://img.shields.io/badge/LinkedIn-luisiglesias2026-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://shieldorder-b2b-portal.onrender.com">
    <img src="https://img.shields.io/badge/Live%20Portal-ShieldOrder%20v5.1-059669?style=for-the-badge&logo=render&logoColor=white" alt="Live Portal" />
  </a>
  <a href="https://luisiglesiasl.github.io/smartlimitsorders/">
    <img src="https://img.shields.io/badge/Interactive%20Demo-3--Zone%20Simulator-1d4ed8?style=for-the-badge&logo=github&logoColor=white" alt="Interactive Demo" />
  </a>
  <a href="https://github.com/luisiglesiasl?tab=projects">
    <img src="https://img.shields.io/badge/GitHub%20Projects-Product%20Roadmap-0f172a?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Projects" />
  </a>
  <a href="mailto:luisiglesiaslinzoainusa@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-334155?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

### About Me

I combine an **Industrial & Energy Engineering** foundation (**M.Eng. Illinois Institute of Technology**, **M.S. Technical University of Madrid (UPM)**, **FE Passed**, **CFA Level I Candidate**) with **enterprise financial-services analytics, LLM-assisted data workflows, and zero-to-one FinTech product engineering**.

Currently working in **Financial Services Data Analytics, Lineage & AI** in New York and relocating to **San Francisco, CA** for **Strategy & Operations, BizOps, AI & FinTech Product, and Quantitative Analytics** roles.

---

### Flagship Open-Source Project · [ShieldOrder v5.1 (`smartlimitsorders`)](https://github.com/luisiglesiasl/smartlimitsorders)

> **Deterministic (`0.10 ms` mean · `0.17 ms` p99) B2B Pre-Trade Smart Limit Order Engine for Modern Brokerages**  
> [Repository](https://github.com/luisiglesiasl/smartlimitsorders) &nbsp;&middot;&nbsp; [Live Portal (Render)](https://shieldorder-b2b-portal.onrender.com) &nbsp;&middot;&nbsp; [Instant Interactive Showcase](https://luisiglesiasl.github.io/smartlimitsorders/) &nbsp;&middot;&nbsp; [Swagger OMS API](https://shieldorder-b2b-portal.onrender.com/docs) &nbsp;&middot;&nbsp; [Project Board](https://github.com/luisiglesiasl?tab=projects)

Standard retail limit orders execute blindly into institutional crashes and earnings gaps (`ASML -16%`, `NVDA DeepSeek -17%`, `INTC -26%`), causing immediate client blowups and margin bad-debt—while naive cancel-only shields miss healthy rebounds and hurt broker volume.

**ShieldOrder** solves both problems via a **Tail-Precision 3-Zone Adaptive Engine** validated causally across **45,376 real US equity limit orders (Alpaca Consolidated SIP, 2021–2026)**:

<p align="center">
  <a href="https://github.com/luisiglesiasl/smartlimitsorders">
    <img src="https://raw.githubusercontent.com/luisiglesiasl/smartlimitsorders/main/docs/assets/architecture-3zone.svg" alt="ShieldOrder 3-Zone Adaptive Architecture" width="100%" />
  </a>
</p>

| Metric | Verified Result | Validation Basis |
| :--- | :--- | :--- |
| **Global Broker Volume Preserved** | **`99.64%`** (`-0.36%` static drag) | `92% Healthy × 100% + 8% Toxic × 95.5%` |
| **20-Day Alpha on Severe Crashes (`Tox ≥ 85`)** | **`+1.17%`** (`t = +4.31`, `p < 0.0001`) | Flips `-0.50%` blind limit return to `+0.66%` |
| **Worst-Case Tail Risk Cut (CVaR 5%)** | **`+7.1 pp`** (`-28.89% → -21.82%`) | Causal Metric-Gated Tranches (`30/35/35`) |
| **Pre-Trade Sidecar Latency** | **`0.10 ms` mean · `0.17 ms` p99** | `9,627 evals/sec` single-thread · Docker VPC |
| **Brokerage P&L Unit Economics** | **`+$2.62M+ / yr`** net uplift | 250K-account broker (LTV + margin + Pro ARR) |
| **Live Out-of-Sample Forward Lab** | **Alpaca Paper Autopilot Active** | Automated daily baskets, `30/35/35` fills & SHA-256 |

<p align="center">
  <a href="https://shieldorder-b2b-portal.onrender.com/?case=nvda_deepseek">
    <img src="https://raw.githubusercontent.com/luisiglesiasl/smartlimitsorders/main/docs/assets/screen-trade-nvda-crash.png" alt="ShieldOrder Live Portal NVDA DeepSeek Replay" width="49%" />
  </a>
  <a href="https://shieldorder-b2b-portal.onrender.com/?view=executive">
    <img src="https://raw.githubusercontent.com/luisiglesiasl/smartlimitsorders/main/docs/assets/screen-b2b-executive.png" alt="ShieldOrder B2B Executive ROI Console" width="49%" />
  </a>
</p>

---

### Selected Enterprise, Strategy & Engineering Track Record

| Domain | Organization / Initiative | Quantified Impact |
| :--- | :--- | :--- |
| **Banking AI, Data Lineage & Regulatory Ops** | **Management Solutions** (New York, NY) | Own end-to-end lineage & validation across **60+ Databricks & T-SQL tables** for two U.S. regional banks (`$82B+` deposits, `$105B+` derivatives, FDIC/AxiomSL). Built **Python + LLM (Gemini, Claude)** context-aware SQL validation workflows, cutting turnaround by **34%**. |
| **Operations & Strategy Consulting** | **Accenture** (Madrid, Spain) | Delivered **`+$12.4M` profit increase** on a `$300M` aerospace program via scenario modeling and production scheduling; cut operational lead times by **14.7%** through automated portfolio analytics. |
| **Financial Operations & ETL** | **Auxiliar Carrocera Inc.** (Spain) | Cut working capital pressure & operating costs by **18.2%** and lifted net profit by **`+$126K`** via SAP cash-flow regression workflows, vendor CEA, and Power BI / SQL ETL dashboards. |
| **Product & Venture Building** | **Healife App** (Founder · Chicago, IL) | Led an 8-person team through 60+ Lean Startup interviews, financial modeling, and MVP execution to the final investor stage of the **Kaplan Pitch Tank (`$50K` prize)**. |
| **Energy Systems & Economic Optimization** | **Ingenia Competition** (1st Place · Madrid) | Won 1st place by achieving the highest economic return via optimization modeling, reducing active power consumption by **68.2%** integrating Solar + Battery DER systems. |

---

### Core Technical & Quantitative Stack

| Layer | Technologies & Frameworks |
| :--- | :--- |
| **Languages & APIs** | `Python 3.12` · `FastAPI` · `T-SQL` · `SQL` · `JavaScript` · `HTML/CSS` · `VBA` |
| **Data, Cloud & AI** | `Databricks` · `SQLite` · `ETL Pipelines` · `LLMs (Gemini / Claude)` · `Power BI` · `Tableau` · `Docker` · `GitHub Actions CI` |
| **Quant, Finance & Ops** | `Market Microstructure` · `Monte Carlo Bootstrap` · `VaR / CVaR` · `Alpaca SIP & Paper API` · `MiFID II / FDIC / AxiomSL` · `Unit Economics` · `SAP` |
| **Education & Credentials** | `M.Eng. Energy Systems & Economics (IIT)` · `B.S. & M.S. Industrial Engineering (UPM)` · `FE Exam Passed (NCEES)` · `CFA Level I Candidate` |
