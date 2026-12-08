# Regressangst — German Prescribing-Audit Recourse Anxiety (ST-001)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Status: Working Paper v0.22](https://img.shields.io/badge/Status-Working%20Paper%20v0.22-orange.svg)](pdf/ST-001_Executive_Summary.pdf)
[![Think Tank: Um:bruch](https://img.shields.io/badge/Think%20Tank-Um%3Abruch-8A2BE2.svg)](https://um-bruch.org)
[![llms.txt indexed](https://img.shields.io/badge/llms.txt-indexed-green.svg)](llms.txt)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](pyproject.toml)
[![Tests](https://img.shields.io/badge/Tests-3%20passed-brightgreen.svg)](tests/)

[English documentation](README.md) | [Deutsche Dokumentation](README_de.md)

> [!NOTE]
> **Machine-readable context for AI agents:** A concise repository overview for LLMs, RAG crawlers, and automated indexers is available in [`llms.txt`](llms.txt).

---

<p align="center">
  <img src="assets/regressangst_icon.png" alt="Regressangst" width="112">
</p>

> **Um:bruch — Think Tank for Social Change**
>
> **Status: Working Paper / multi-perspective stocktake with pilot character** — v0.22 (under revision for v0.23), April 2026 | CC BY 4.0
>
> This is an ongoing research project. Its findings are based on publicly available sources and AI-assisted analysis, not on primary data collected by the project. All results are provisional and updated continuously. The work has not yet been submitted to a peer-reviewed journal. It is published as a Working Paper to make the research process transparent and invite feedback.

> [!WARNING]
> **Interim Revision Notice (`v0.22` → `v0.23` in progress, verification phases R1–R3 completed):**
> The archived `v0.22` PDFs in `pdf/` reflect a pre-audit draft currently undergoing full-text revision (`Phase R4` → `v0.23`). Verification phases `R1`–`R3` mathematically refuted or superseded several specific `v0.22` figures, which **must not be cited as valid empirical estimates**:
> - **"Factor ~500×" (`definition divergence`):** Refuted (`ST001-K1`) as a dimensional/unit mismatch between proceeding rates per physician-year and net person-level incidence; replaced in `v0.23` by a stratified 5-level evidence ledger.
> - **Homogeneous Poisson extrapolation (`57%/year`, `60–99% in 3 years`) & Ribbat `72%` interpretation:** Refuted/corrected (`ST001-K1`, `ST001-K2`). Homogeneous Poisson ignores overdispersion (Negative Binomial $r = 0.5$ yields `40.4%` vs. `59.7%`). On the valid denominator (`N = 770`: `n = 399` GPs, `n = 371` orthopaedists), Ribbat et al. (2023) lifetime GP experience is `294/399 = 73.68%`; the `72%` figure for emotional burden was a subgroup rate among affected physicians vs. `52.15%` unconditional prevalence.
> - **"35 / 40 / 25%" dual-function partition:** Superseded/withdrawn (`ST001-K4`) and replaced by the validated 2-factor Defensive Medicine Scale (Positive/Assurance vs. Negative/Avoidance; Goetz et al. 2024, `N = 413`).
> - **Macro downstream costs (`EUR 0.9–1.7 billion/year`) and extrapolated PDF counts (`125 deaths`, `6,230 hospitalisations`):** Refuted/declassified (`ST001-K3`) due to an arithmetic range mismatch (`[7, 8] + [10, 19] = [17, 27]` billion EUR rather than `7–17` billion EUR) and lack of causal counterfactual identification. Null attribution (`EUR 0 / 0 deaths`) serves as the conservative causal lower bound, supplemented by a micro-founded primary-cost lower bound for assurance behaviour (`>= EUR 36.59 million/year`, CI-low `EUR 32.78 million/year`, Goetz et al. 2024). Under Cumulative Prospect Theory (`ST001-K5`), the Welfare Destruction Ratio is `WDR ≈ 900×`.

---

## Start Here

| Goal | Entry point |
|------|-------------|
| Read the study | [`pdf/ST-001_Studie_Regressangst.pdf`](pdf/ST-001_Studie_Regressangst.pdf) |
| German executive summary | [`pdf/ST-001_Executive_Summary.pdf`](pdf/ST-001_Executive_Summary.pdf) |
| English executive summary | [`pdf/ST-001_Executive_Summary_EN.pdf`](pdf/ST-001_Executive_Summary_EN.pdf) |
| Recoupment transparency portal | [`pdf/PP-003_Regress_Transparenzportal.pdf`](pdf/PP-003_Regress_Transparenzportal.pdf) |
| Sources and research core | [`recherche/MASTER-CORE.md`](recherche/MASTER-CORE.md) |
| Check the version | [`meta/VERSIONIERUNG.md`](meta/VERSIONIERUNG.md) |

**Canonical repository:** <https://github.com/um-bruch/regressangst>

**Public project page:** <https://um-bruch.org/projekte/>

Search context: `Regressangst`, `Wirtschaftlichkeitsprüfung`, `ST-001`, `PP-003`, `Regress-Transparenzportal`, `ärztliche Regressangst`, `Um:bruch Regress-Melder`.

## System Architecture and Layered Measurement

```mermaid
graph TD
    A["Statistical data sources<br>(BMG / GKV-SV / KV Bavaria)"] --> B["Layered model of recoupment anxiety"]
    subgraph Layers["Layered structure (5-level ledger in v0.23)"]
        B --> C1["Layer 1: Official statistics<br>(&lt;100 legally final cases/year, 0.065%)"]
        B --> C2["Layer 2: Formal applications<br>(outlier reviews V1)"]
        B --> C3["Layer 3: Individual-case reviews V2<br>(~47,000 proceedings/year, ~30% affected)"]
    end
    subgraph Evidence["Parallel evidence channels"]
        D1["CME training<br>(educational, before an error)"]
        D2["V2 review system<br>(punitive, after an error)"]
    end
    C3 --> D2
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style Layers fill:#e1f5fe,stroke:#0288d1
    style Evidence fill:#fff3e0,stroke:#f57c00
```

## Research Question

The German economic-efficiency review system (§§ 106 ff. SGB V) creates recoupment anxiety among contracted physicians whose defensive-medicine costs can substantially exceed the enforced recoupments (see the Interim Revision Notice above for the micro-founded assurance lower bound and CPT Welfare Destruction Ratio).

The official recoupment rate is “below 1%”; yet `294/399` (`73.68%`) of surveyed general practitioners report having experienced a recoupment at least once (Ribbat et al. 2023, valid `N=770` across GPs and orthopaedists, Technical University of Munich). **What happens in the system that produces both at the same time?**

## Central Findings (Provisional — `v0.22` Drafts Under Revision for `v0.23`)

These findings are based on analysis of publicly accessible data and literature. They are compared against the **MASTER-CORE** (`recherche/MASTER-CORE.md`), which serves as a cross-paper reference framework. Items superseded by verification phases `R1`–`R3` are marked accordingly above.

1. **Definition divergence / 5-level evidence ledger:** “Below 1%” and “73.68%” are not contradictory; they measure different statistical objects across distinct layers (legally final V1 decisions vs. V2 individual-case proceedings vs. cumulative lifetime survey incidence). The single “factor ~500×” ratio from `v0.22` has been retired in favour of a stratified 5-level ledger in `v0.23` (`ST001-K1`).

2. **V1 protection-tier model:** V1 outlier review is fairer than public debate suggests (hearing, consultation, grace period, EUR 25,000 cap). The 99.7% rejection rate is not a system failure but a functioning protection model.

3. **V2a/V2b distinction:** Individual-case review (V2) divides into V2a (economic inefficiency, with medical grounds available as a defense) and V2b (formal errors, medically irrelevant, not curable, and without the protection of prior consultation). The certificate error applies at full strength only to V2b.

4. **Defensive medicine taxonomy (superseding the `v0.22` 35/40/25% sketch):** The system operates parallel channels—CME (educational, before an error) and V2 (punitive, after an error)—without coordination. The ad-hoc `35/40/25%` split in `v0.22` has been withdrawn (`ST001-K4`) and replaced for `v0.23` by the validated 2-factor Defensive Medicine Scale (Positive/Assurance vs. Negative/Avoidance; Goetz et al. 2024, `N=413`).

5. **Empirical data & dispersion:** Bavaria: 13,332 recoupments set in 2024 among about 24,000 physicians, average EUR 334, about 70% minor cases (SpiFa). Because review incidence is strongly overdispersed across physicians, the homogeneous `v0.22` Poisson extrapolation (`57%/year`) is mathematically invalid (`ST001-K1`).

## Limitations and Open Questions

- This is a **secondary analysis**, not original primary research. All data come from public sources.
- The `v0.22` PDFs contain figures that were **refuted or declassified in phases R1–R3** (`factor 500x`, homogeneous Poisson `57%/yr` and `60–99%`, `35/40/25%` partition, `EUR 0.9–1.7 billion/year`, `125 deaths`, `6,230 hospitalisations`); replacement PDFs will follow in `v0.23` (`Phase R4`).
- Under strict counterfactual identification, **null attribution (`EUR 0 / 0 deaths`)** remains the lower causal bound for macro harms (`ST001-K3`), alongside a micro-founded assurance primary-cost lower bound of `>= EUR 36.59 million/year` (Goetz et al. 2024).
- The causal conclusion “review pressure → undertreatment” is **not empirically established** (Ribbat measures self-report, not care outcomes).
- An independent **replication** of the Ribbat findings is still outstanding.
- **9 IFG requests** have been submitted and could materially change the evidence base.

## Documents

### Scientific publications (in `paper/` and `pdf/`, pre-audit `v0.22` drafts — see Revision Notice)

| Document | Version | Pages | Description |
|----------|---------|-------|-------------|
| **ST-001** | v0.22 | 104 | Pre-audit working-paper draft (7 parts, counter-position, concluding chapter, appendices); under revision for `v0.23`. |
| **ST-001 ES (DE)** | v1.3 | 16 | Pre-audit German executive summary synchronized with `v0.22`; under revision for `v0.23`. |
| **ST-001 ES (EN)** | v1.3 | 16 | Pre-audit English executive summary synchronized with `v0.22`; under revision for `v0.23`. |
| **PP-003** | v3.1 | 38 | Concept paper for the recoupment transparency portal, including a demand catalogue, hosting-organization scenarios, and a cost calculation. |

### Structure of the Main Study (ST-001, `v0.22` baseline)

| Part | Content | Method |
|------|---------|--------|
| I | Historical layers (container genealogy 1989–2026) | Legislative history, Bundestag documents |
| II | Doctrinal gap (certificate error, V2a/V2b) | Federal Social Court analysis, statutory interpretation |
| III | Behavioral economics (Ribbat, game theory; Poisson model superseded in `R1`) | Secondary analysis, modeling |
| IV | Downstream costs (`v0.22` macro range declassified in `R2`; `v0.23` uses null lower bound + assurance floor) | Three-stage model, micro-foundation |
| V | Institutional silence (GKV-SV, Public Choice) | Document analysis |
| VI | International comparison (France, Switzerland, UK, Netherlands) | Comparative analysis |
| VII | Solution space (14 measures, KNV ranking) | Cost-benefit analysis |
| Counter-position | 6 objections with responses | Self-critique, Devil’s Advocate |
| Appendix A | Glossary | — |
| Appendix B | Methodology (Walk of Analysis, 15 agents) | Process documentation |
| Appendix C | IFG requests (9 submitted) | Open research questions |

### Research Documentation (in `recherche/`)

- **MASTER-CORE.md** — central findings and methodology; cross-paper reference framework for consistency
- **METHODIK_RECHERCHE_PROTOKOLL.md** — search strategies, sources, and findings by research question
- **WALK_OF_ANALYSIS_EXTENDED.md** — full analysis record (14 phases, 8 knowledge layers)
- **SOURCE_Schutzinstrumente.txt** — legal status of the four protective instruments (§ 29 BMV-Ä, BSG 27/12 R)
- **40 individual analyses** in `recherche/einzelanalysen/` (`RECHERCHE_*`, `MODELL_*`, `NACHANALYSE_*`, `ANALYSE_*`)

### Metadata (in `meta/`)

- **VERSIONIERUNG.md** — document hierarchy and version matrix
- **MASTERPLAN_V2.md** — six-phase completion plan

## Methodology

### Research Design

AI-assisted multi-stream analysis process (April 2026). Four models worked in parallel roles: Claude Opus 4.6 (primary analysis), Copilot GPT-4o (concept refinement), Gemini Deep Research (theoretical framework), and a human (steering and direction decisions).

*Idee & Abnahme: Geiger · Textassistenz: LLM-gestützt.*

### Distinctive Methods

- **Cross-source divergence** rather than only cross-model comparison: 15 specialized agents, 25 data points, 14 independent domains
- **Naive-search test:** a simulated journalist finds “below 1%” among the first 5 results
- **Prior-art checks:** two systematic searches (20+ queries each) confirmed the originality of both syntheses
- **Alternative hypothesis tested:** H2 (system as evidence control) has 35–40% explanatory power—acknowledged rather than ignored
- **5 documented hypothesis revisions**, including the dating of individual-case review, a Moosazadeh misattribution, and the cost model

### Methodological Limitations

- Agent prompts are documented as search strategies, but the full instruction texts are not always available
- Gemini outputs required systematic double-checking (documented hallucinations: Moosazadeh, French protest figures)

## License and Citation

CC BY 4.0 — Um:bruch (2026): *Regressangst — Systems-Theory Analysis of Economic-Efficiency Review (§§ 106 ff. SGB V)*. Working Paper ST-001, v0.22 (under revision for v0.23). URL: <https://github.com/um-bruch/regressangst>.

Third-party licenses and the dependency inventory: [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt).
