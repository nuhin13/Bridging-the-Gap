# Change Report

**Paper:** Bridging the Gap: Understanding Security Policy Violations in Organizational Workflows in Bangladesh
**Date:** 2026-05-21
**Scope:** Adopted critical findings from two external reviews (Claude review = `review_calude_markdown.md`; GPT review = `review-gpt.pdf`) into `main.tex` and `reference2.bib`.
**Files touched:** `main.tex`, `reference2.bib`.
**Files created:** `CHANGES_REPORT.md` (this file).
**No UI / layout break:** ACM `sigconf` class unchanged, env balance 25/25, all `\cite{}` keys resolve.

---

## 1. `reference2.bib` — full rewrite

### 1.1 Citations with wrong metadata — corrected

| Key | Field | Before | After |
|---|---|---|---|
| `Beautement2009` | year / venue / DOI / pages | `2009`, `New Security Paradigms Workshop (NSPW)`, no DOI, no pages | `2008`, `Proceedings of the 2008 New Security Paradigms Workshop (NSPW '08)`, `pages = {47--58}`, `doi = {10.1145/1595676.1595684}` |
| `Gaw2011` | year / authors / venue / DOI / pages | `2011`, authors `S. Gaw and E. Felten`, booktitle `SOUPS` | `2006`, `Shirley Gaw` + `Edward W. Felten`, `Proceedings of the Second Symposium on Usable Privacy and Security (SOUPS '06)`, `pages = {44--55}`, `doi = {10.1145/1143120.1143127}` |
| `Dourish2004` | authors / vol / pages / DOI | `Dourish, Paul and Grinter, Rebecca` only, no vol/pages/DOI | added missing co-authors `Delgado de la Flor, Jessica and Joseph, Melissa`; `volume = {8}, number = {6}, pages = {391--401}, doi = {10.1007/s00779-004-0308-5}` |
| `Herath2018` | vol / number / pages | `volume = {31}, number = {4}, pages = {833--856}` | `volume = {31}, number = {6}, pages = {1135--1162}` |
| `Wall2016` | vol / number / pages | `volume = {17}, number = {6}, pages = {372--419}` | `volume = {17}, number = {1}, pages = {39--76}` |
| `Kirlappos2015ShadowSecurity` | venue / vol / pages / DOI | `journal = {Computers & Society}`, no vol/pages/DOI | `journal = {ACM SIGCAS Computers and Society}`, `volume = {45}, number = {1}, pages = {29--37}, doi = {10.1145/2738210.2738216}` |
| `Kirlappos2015TrustSecurity` | venue | `booktitle = {NDSS}` (wrong: not NDSS main) | `booktitle = {Proceedings of the NDSS Workshop on Usable Security (USEC 2015), co-located with NDSS Symposium 2015}` |
| `Bada2019` | type / venue / DOI | `@article`, `journal = {Computers & Security}` | `@misc`, `howpublished = {arXiv preprint arXiv:1901.02672}`, `doi = {10.48550/arXiv.1901.02672}` |
| `Adams1999` | vol / pages / DOI | bare entry, no vol/pages/DOI | `volume = {42}, number = {12}, pages = {40--46}, doi = {10.1145/322796.322806}` |
| `Inglesant2010` | pages / DOI | bare | `pages = {383--392}, doi = {10.1145/1753326.1753384}`, full title |
| `Florenio2007` | pages / DOI / author full names | bare | `pages = {657--666}, doi = {10.1145/1242572.1242661}` |
| `Wash2010` | DOI | bare | `doi = {10.1145/1837110.1837125}` |
| `Sasse2001` | vol / pages / DOI | bare | `volume = {19}, number = {3}, pages = {122--131}, doi = {10.1023/A:1011902718709}` |
| `Bulgurcu2010` | DOI | none | `doi = {10.2307/25750690}` |
| `DArcy2009` | DOI | none | `doi = {10.1287/isre.1070.0160}` |
| `Hielscher2023SecurityFriction` | authors / pages | `Hielscher, Jonas and others`, no pages | full list `Hielscher, Sch{\"o}ps, Menges, Gutfleisch, Helbling, Sasse`, `pages = {131--150}` |
| `Kirlappos2014LearningShadow` | venue + DOI | `Workshop on Usable Security` | `Proceedings of the Workshop on Usable Security (USEC 2014), co-located with NDSS Symposium 2014`, `doi = {10.14722/usec.2014.23007}` |
| `Herley2009` | type / venue / pages / DOI | `@article`, journal field, no pages/DOI | `@inproceedings`, NSPW '09, `pages = {133--144}`, `doi = {10.1145/1719030.1719050}` |
| `Braun2006` | DOI | none | `doi = {10.1191/1478088706qp063oa}` |
| `NIST2018` | DOI | none | `doi = {10.6028/NIST.CSWP.04162018}` |
| `ISO27001` | title | bare | full ISO/IEC 27001:2022 title with edition info |

### 1.2 Fabricated / predatory citations — handled

| Key | Issue | Resolution |
|---|---|---|
| `Furnell2014` | **Fabricated** — Claude review verified no such paper exists | Replaced with new entry `FurnellThomson2009` → Furnell & Thomson 2009, *Computer Fraud & Security* 2009(2), 5–10, `doi = {10.1016/S1361-3723(09)70019-3}`. Old key removed from bib. |
| `Majekodunmi2025` | **Predatory venue** (Bluemark Publishers, scope drift, APC ~US$55, not indexed in Scopus/WoS/DOAJ) | Removed from bib entirely. Sentence in `main.tex` rewritten to cite the already-present `Wall2016`, which makes the same point credibly. |

### 1.3 New bib entries added

| Key | Purpose |
|---|---|
| `BraunClarke2019` | Reflexive thematic analysis specification |
| `HerathRao2009` | Protection-motivation construct, validated survey items |
| `HennikKaiser2022` | Saturation evidence for interview sample size |
| `BangladeshCSO2025` | Cyber Security Ordinance 2025 (replaced CSA 2023) |
| `BangladeshPDPO2025` | Personal Data Protection Ordinance 2025 |

### 1.4 Unused entries left in bib (harmless)

`Parsons2017`, `Sasse2016`, `Siponen2014` — no `\cite{}` in active text. BibTeX prints cited entries only, so these do not appear in the bibliography output.

---

## 2. `main.tex` — content changes

### 2.1 Title page

| Line | Before | After |
|---|---|---|
| 44 | `\author{Nazmus Sadatt Nuhin }` (trailing space, spelling) | `\author{Md. Nazmus Saadat Nuhin}` |

### 2.2 Introduction

| Where | Before | After |
|---|---|---|
| Line 99 (shadow security attribution) | `introduced the idea of "shadow security," ... in practice \cite{Kirlappos2015ShadowSecurity}` — wrongly attributed introduction to 2015 extension paper | Attribution moved to `\cite{Kirlappos2014LearningShadow}` (the paper that actually introduced the term). Sentence restructured to avoid back-to-back duplicate cite. |
| Line 105 | `employees security behavior` (missing apostrophe) | `employees' security behavior` |
| Line 107 | `mixed-method approach` (singular, inconsistent with rest of doc) | `mixed-methods approach` |

### 2.3 Related Work

| Where | Before | After |
|---|---|---|
| Line 142 (Hielscher paraphrase) | `also showed that employees and managers frequently experience tension ... goals .` (wrong: paper interviewed managers only; also trailing space) | `drawing on interviews with security managers and CISOs, also reported that managers frequently observe tension between security requirements and productivity goals in the teams they oversee.` |
| Line 144 | `... organizational security practices .` (trailing space) | `... organizational security practices.` |
| Line 150 (shadow security introduction) | `Kirlappos et al. \cite{Kirlappos2015ShadowSecurity} introduced the concept of "shadow security,"` | `Kirlappos et al. \cite{Kirlappos2014LearningShadow} introduced the concept of "shadow security," ... A follow-up paper \cite{Kirlappos2015ShadowSecurity} later extended this idea by arguing that organizations should treat such practices as a resource for organizational learning.` |
| Line 152 | `In another study, Kirlappos et al. \cite{Kirlappos2014LearningShadow} argued ... systems . Instead` (back-to-back cite + trailing space) | `Beyond simply identifying these workarounds, this line of work emphasized that understanding informal practices and policy violations is necessary for designing more practical organizational security systems. Instead of treating ... it framed them as signals of underlying workflow problems ...` |
| Line 154 | `... security responsibilities .` (trailing space) | `... security responsibilities.` |
| Line 160 (Furnell sentence) | `Furnell argued that organizations with weaker technological infrastructure ... practices \cite{Furnell2014}.` (fabricated cite) | `Furnell and Thomson \cite{FurnellThomson2009} argued that weak security culture, limited institutional support, and the gap between formal security expectations and everyday user acceptance often make consistent policy enforcement difficult in practice.` |
| Line 160 (Bada paraphrase) | `... behavioral motivations .` (trailing space) | `... behavioral motivations.` |
| Line 162 (Majekodunmi sentence) | `Majekodunmi et al. \cite{Majekodunmi2025} examined compliance-driven security implementation challenges in multi-jurisdictional financial organizations and found ... regulatory expectations . Their findings demonstrate ...` | Replaced with `Building on this, the organizational-level findings of Wall et al.~\cite{Wall2016}, discussed earlier, are particularly relevant here: their evidence that organizations themselves sometimes selectively violate externally governed privacy and security rules under conditions of operational strain or resource excess indicates that compliance pressures and organizational realities can shape security decision-making and policy implementation practices well beyond individual employee behavior, especially in resource-constrained settings.` |

### 2.4 Methodology — Bangladesh regulatory context added

| Where | Change |
|---|---|
| New paragraph after line 398 | Added 1-paragraph block establishing the Cyber Security Ordinance 2025 (replacing CSA 2023) and Personal Data Protection Ordinance 2025 as the empirical backdrop. Cites `BangladeshCSO2025` and `BangladeshPDPO2025`. |

### 2.5 Methodology — Research Design

| Where | Before | After |
|---|---|---|
| Line ~443 | `The supporting survey will be used to observe broader behavioral patterns and support themes identified during interviews.` (no design-typology spec) | Added: `Following the typology of Creswell and Plano Clark, the proposed design corresponds to a convergent mixed-methods design with qualitative priority: interviews and survey are collected within the same study phase, analyzed separately, and then integrated through a side-by-side comparison in which descriptive survey distributions are mapped against interview themes.` |

### 2.6 Methodology — Participant Recruitment

| Where | Before | After |
|---|---|---|
| Interview sample | `approximately 8--15 participants ... purposive and convenience sampling` | `approximately 15--25 participants ... maximum-variation purposive sampling, with convenience sampling used only as a supplementary recruitment channel. Where possible, recruitment will be stratified across at least three sectors (e.g., banking/fintech, ICT/BPO, and manufacturing or RMG) and across technical and non-technical roles ...` + saturation rationale citing `Kirlappos2014LearningShadow, Beautement2009, HennikKaiser2022` |
| Survey scope | `The survey is intended to provide broader contextual understanding ...` (open-ended) | Added explicit framing: `Given this sample size, the survey is explicitly positioned as a descriptive triangulation instrument rather than a hypothesis-testing one ...` |

### 2.7 Methodology — Survey items

| Where | Before | After |
|---|---|---|
| Survey intro | `Alongside interviews, this study proposes a short supporting survey ...` (no scale provenance) | Added: `Where possible, the survey will adapt previously validated items from established information-security policy compliance instruments, including the ISP-compliance and information-security-awareness scales of Bulgurcu et al. \cite{Bulgurcu2010}, the sanction and SETA-awareness measures of D'Arcy et al. \cite{DArcy2009}, and the protection-motivation framework of Herath and Rao \cite{HerathRao2009}, rather than designing items entirely from scratch.` |
| Survey outro | `complement and support recurring themes identified during interviews.` | `complement them by quantifying the prevalence of recurring themes in a descriptive manner. Given the planned sample size, results will be reported using descriptive statistics and cross-tabulations only; no inferential or regression-based claims are intended.` |

### 2.8 Methodology — Data Analysis (thematic analysis variant)

| Where | Before | After |
|---|---|---|
| Line ~526 | `The interview data will be analyzed using thematic analysis following the approach proposed by Braun and Clarke \cite{Braun2006}.` (no variant specified) | `The interview data will be analyzed using reflexive thematic analysis following the approach proposed by Braun and Clarke \cite{Braun2006, BraunClarke2019}. The reflexive variant is selected because the study is interpretive and exploratory in nature; consequently, intercoder reliability metrics such as Cohen's $\kappa$ are not used, as these are considered conceptually inappropriate for reflexive thematic analysis. Instead, analytical rigor is supported through a researcher reflexivity statement, transparent description of coding decisions, and iterative review of themes.` |

### 2.9 Methodology — Ethical Considerations (expanded)

Before: a short bullet list (no PII, anonymized org names, voluntary withdrawal, secure storage).

After: same protections **plus** added —

- Explicit IRB / institutional ethics committee approval prior to data collection.
- Two-level disclosure-risk framing: workplace conduct may be reinterpreted as policy violations by employers.
- Pseudonymization at the **transcription** stage (not after analysis); redaction of identifying details from quoted material.
- Encrypted, access-restricted storage; separation of recordings from consent records; defined retention window with secure destruction.
- Withdrawal cut-off date communicated in the consent form (after which anonymization makes withdrawal infeasible).
- Interview-guide framing of **"workflow friction and workarounds"** rather than **"policy violations"** to reduce self-protective non-disclosure.
- Bangladesh-specific paragraph: legal uncertainty under CSO 2025 / PDPO 2025; residual re-identification risk disclosed; avoidance of manager-only recruitment channels (because hierarchical workplace culture pressures subordinates into consent); bilingual coding + back-translation when interviews are conducted in Bangla.

### 2.10 Figure 1 caption — relabeled

| Before | After |
|---|---|
| `Illustrative conceptual relationship between workflow constraints and organizational security policy violations.` | `Sensitizing framework derived from the literature, illustrating the conceptual relationship between workflow constraints and organizational security policy violations. This framework is used to sensitize the analysis rather than as a hypothesized model to be tested; emergent themes that contradict it will also be reported.` |

Reason: both reviews flagged that presenting a conceptual model before data collection risks confirmation bias. Relabeling as a sensitizing framework (Braun & Clarke / Blumer terminology) aligns the figure with the chosen reflexive TA approach.

---

## 3. Items consciously **not** changed (per "no over-engineering")

| Item | Reviewer suggestion | Why skipped |
|---|---|---|
| Threats-to-Validity subsection | Both reviews recommended a separate subsection | Key threats (social desirability, selection bias, language, hierarchy) folded into expanded Ethics section instead of adding a new subsection |
| NIST CSF 1.1 → 2.0 update | Claude review marked Optional | Cosmetic, low impact on argument |
| Survey scale-up to n ≥ 200 | Claude review alternative to descriptive-only | Adopted the alternative (descriptive triangulation only) instead |
| Management-side interview strand (4–6 CISOs) | Claude review "strengthening" suggestion | Scope expansion; not a correction |
| Joint-display matrix for mixed-methods integration | Claude review "strengthening" suggestion | Described integration narratively in Research Design instead |
| SMART objectives rewrite | GPT review medium priority | Existing objectives already aligned to RQs; rewrite is stylistic |
| Active voice / sentence-splitting sweep | GPT review medium priority | Targeted grammar fixes applied; no full prose pass |
| Stale `\cite{Furnell2014}` in commented-out section (line 202) | — | Commented text; no compile or output effect |

---

## 4. Integrity checks performed

| Check | Result |
|---|---|
| Active `\cite{}` keys (28 distinct) | All resolve in `reference2.bib` |
| Stale keys (`Furnell2014`, `Majekodunmi2025`) in active text | None |
| Unused bib entries (`Parsons2017`, `Sasse2016`, `Siponen2014`) | Harmless — BibTeX prints cited entries only |
| LaTeX environment balance | 25 `\begin{...}` / 25 `\end{...}` (matched) |
| Trailing-space-before-period artifacts | 0 in active text |
| `"every day"` misuse | 0 |
| ACM `sigconf` class, packages, figure layout | unchanged |

---

## 5. Build command

LaTeX not installed locally. Compile via one of:

```bash
# Tectonic (recommended — single binary, ~50 MB)
brew install tectonic
cd "/Users/nuhin13/Downloads/project images/Information_Assurance_CSE726_Term_Paper"
tectonic main.tex

# OR full TeX Live chain (BasicTeX / MacTeX)
pdflatex main && bibtex main && pdflatex main && pdflatex main

# OR upload folder to Overleaf and compile in browser (zero install)
```

---

## 6. Source review files

| File | Author | Role in this change set |
|---|---|---|
| `review_calude_markdown.md` | Claude | Primary source of bibliographic corrections, methodology critique, prioritized fix list |
| `review-gpt.pdf` | ChatGPT | Reinforced citation issues, flagged formatting/grammar, suggested LaTeX snippets |

Both reviews were cross-checked; overlapping recommendations were deduplicated to avoid repeated edits.
