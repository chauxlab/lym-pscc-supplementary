# Supplementary Table S1. Search strategy, equations and counts

Review: *Lymphovascular Invasion and Lymphatic Remodeling in Penile Squamous Cell Carcinoma: What Has Been Measured?* (critical narrative review). All searches used public interfaces and were not restricted by language unless stated. We did not search Embase, Scopus or Web of Science. The search date of the review is 1 December 2026.

## S1.1. Overview

| Step | Date | Source and layer | Records |
|---|---|---|---|
| Europe PMC, channel A | 27 Oct 2026 | A1 penile (direct) and A2 other squamous carcinomas (mechanistic) | A1 252; A2 229 |
| PubMed/MEDLINE, channel B | 27 Oct 2026 | One equation split in two sub-blocks (B1, B2), united by PMID | B1 67; B2 191; union 250 |
| OpenAlex by keywords, channel D | 27 Oct 2026 | D1 direct (penile) and D2 mechanistic | D1 338; D2 393; 728 unique; 352 new after de-duplication against A and B |
| Backward citation search, channel C | 9 Nov 2026 | OpenAlex references of one systematic review of PD-L1, PCR and NLR in penile cancer | 34 references; 7 already in the corpus; 27 not |
| PubMed complementary search, channel E | 9 Nov 2026 | E1 penis and nodal terms; E2 plus biomarker or predictor terms; E3 E2 plus MeSH | E1 1088; E2 480; E3 561 hits (counts only; E2 is the complementary search reported in the Methods) |
| Searches for previous reviews (F1-01 to F1-06) | 1 Dec 2026 | PubMed, Europe PMC and Scite; see S1.7 | F1-01 125; F1-02 74 (180 unique PMIDs together); F1-03 49; F1-04 8; F1-05 not counted; F1-06 20 retrieved |
| PubMed layers A1–A5, B1, B2 (phase 2) | 1 Dec 2026 | Layered searches below | 507 unique records |
| Europe PMC layer A1e (phase 2) | 1 Dec 2026 | Penile lymphatic search | 124 hits; 3 additional records |
| Pooled candidates reserve | 1 Dec 2026 | After de-duplication of all sources | 420 |
| Core set proposed by title and abstract | 1 Dec 2026 | Reasoned, not exhaustive | 98 |
| Core set with full text or approved abstract-only | Dec 2026 | 85 of 98 (13 could not be obtained) | 83 full text; 2 abstract only |
| Cited in the review | | | 79 |

Channel B note: the PubMed equation exceeded 20 Boolean operators and was split in two sub-blocks; the literal text of those two sub-blocks was not saved, and the retrieved PMIDs are provided in `search/channel-b/`.

## S1.2. PubMed (MEDLINE), layered searches of 1 December 2026

| ID | Description | Total | Retrieved |
|---|---|---|---|
| A1 | penile carcinoma: lymphatic vessels and the VEGF-C/D–VEGFR-3 axis | 30 | 30 |
| A2 | penile carcinoma: lymphovascular or vascular invasion | 166 | 166 |
| A3 | penile carcinoma: tissue or molecular biomarkers of nodal metastasis | 180 | 180 |
| A4 | penile carcinoma: nodal risk models | 82 | 82 |
| A5 | penile carcinoma: broad update since the previous cut-off (database entry 1 Oct–1 Dec 2026) | 29 | 29 |
| B1 | other squamous carcinomas: mechanisms of lymphangiogenesis and spread (cap 80) | 43 | 43 |
| B2 | measurement: LVI and vessels by immunohistochemistry, reproducibility (cap 60) | 42 | 42 |

**A1.** `(penile[tiab] OR penis[tiab] OR "Penile Neoplasms"[mh]) AND (carcinoma[tiab] OR cancer[tiab] OR "Penile Neoplasms"[mh]) AND (lymphangiogen*[tiab] OR "lymphatic vessel*"[tiab] OR "lymph vessel*"[tiab] OR D2-40[tiab] OR podoplanin[tiab] OR LYVE-1[tiab] OR PROX1[tiab] OR VEGF-C[tiab] OR VEGF-D[tiab] OR VEGFR-3[tiab])`

**A2.** `("Penile Neoplasms"[mh] OR ((penile[tiab] OR penis[tiab]) AND (carcinoma[tiab] OR cancer[tiab]))) AND ("lymphovascular"[tiab] OR "lymphatic invasion"[tiab] OR "vascular invasion"[tiab] OR "angiolymphatic"[tiab] OR "lymph-vascular"[tiab] OR "venous invasion"[tiab])`

**A3.** `("Penile Neoplasms"[mh] OR ((penile[tiab] OR penis[tiab]) AND (carcinoma[tiab] OR cancer[tiab]))) AND ("lymph node*"[tiab] OR nodal[tiab]) AND (immunohistochem*[tiab] OR expression[tiab] OR mutation*[tiab] OR "digital pathology"[tiab] OR "tumor budding"[tiab])`

**A4.** `("Penile Neoplasms"[mh] OR ((penile[tiab] OR penis[tiab]) AND (carcinoma[tiab] OR cancer[tiab]))) AND (nomogram*[tiab] OR "risk model"[tiab] OR "prediction model"[tiab] OR "risk stratification"[tiab]) AND ("lymph node*"[tiab] OR nodal[tiab])`

**A5.** `("Penile Neoplasms"[mh] OR ((penile[tiab] OR penis[tiab]) AND (carcinoma[tiab] OR cancer[tiab]))) AND (lymph*[tiab] OR nodal[tiab]) AND 2026/10/01:2026/12/01[edat]`

**B1.** `("squamous cell carcinoma"[ti] OR "Carcinoma, Squamous Cell"[majr]) AND (lymphangiogenesis[ti] OR "lymphatic metastasis"[ti] OR "lymphatic endothelial"[ti]) AND (VEGF-C[tiab] OR VEGF-D[tiab] OR VEGFR-3[tiab] OR "lymphatic endothelial"[tiab]) AND 2016:2026[dp] AND english[la]`

**B2.** `("lymphovascular invasion"[ti] OR "lymphatic invasion"[ti] OR "lymph vessel density"[ti] OR "lymphatic vessel density"[ti]) AND (D2-40[tiab] OR podoplanin[tiab]) AND (interobserver[tiab] OR reproducib*[tiab] OR "H&E"[tiab] OR "hematoxylin"[tiab]) AND english[la]`

## S1.3. Europe PMC

**Layer A1e (1 December 2026).** `(TITLE_ABS:"penile" OR TITLE_ABS:"penis") AND (TITLE_ABS:"carcinoma" OR TITLE_ABS:"cancer") AND (TITLE_ABS:"lymphangiogenesis" OR TITLE_ABS:"lymphatic vessel" OR TITLE_ABS:"lymphovascular" OR TITLE_ABS:"lymphatic invasion" OR TITLE_ABS:"D2-40" OR TITLE_ABS:"podoplanin" OR TITLE_ABS:"VEGF-C")`

**Channel A1 (27 October 2026, direct, penile).** `TITLE_ABS:((penile OR penis) AND (carcinoma OR cancer OR "squamous cell") AND (lymphang* OR "lymphatic vessel" OR "lymphatic vessels" OR "lymph vessel" OR "lymph vessels" OR "lymphatic density" OR "lymphatic microvessel" OR "lymphatic microvessels" OR "peritumoral lymphatic" OR "intratumoral lymphatic" OR "lymphatic invasion" OR "lymphatic permeation" OR "lymphatic embolization" OR "lymphatic spread" OR "lymphatic dissemination" OR lymphovascular OR "lymph-vascular" OR "lymphatic-vascular" OR angiolymphatic OR "vascular invasion" OR D2-40 OR podoplanin OR LYVE-1 OR Prox1 OR "VEGF-C" OR "VEGF-D" OR "VEGFR-3"))`

**Channel A2 (27 October 2026, other squamous carcinomas, mechanistic).** `TITLE_ABS:(("squamous cell carcinoma" OR "squamous cell cancer") AND NOT (penile OR penis) AND (lymphangiogenesis OR "lymphatic vessel density" OR "lymphatic remodeling" OR "lymphatic remodelling" OR "tumor-lymphatic" OR "tumour-lymphatic") AND (VEGF-C OR VEGF-D OR VEGFR-3 OR podoplanin OR "lymph node metastasis" OR "lymph node metastases" OR "lymphovascular invasion"))`

## S1.4. OpenAlex (27 October 2026, keywords)

**D1_directa.** `(penile OR penis) AND (carcinoma OR cancer OR "squamous cell") AND (lymphangiogenesis OR lymphangiogenic OR "lymphatic vessel" OR "lymphatic density" OR "lymphovascular invasion" OR "lymphatic invasion" OR "lymphatic metastasis" OR "lymphatic spread" OR D2-40 OR podoplanin OR LYVE-1 OR Prox1 OR "VEGF-C" OR "VEGFR-3")`

**D2_mecanistica.** `"squamous cell carcinoma" AND (lymphangiogenesis OR "lymphatic vessel density" OR "lymphatic remodeling") AND ("VEGF-C" OR "VEGF-D" OR "VEGFR-3" OR podoplanin OR "lymph node metastasis" OR "lymphovascular invasion")`

## S1.5. PubMed complementary search (9 November 2026)

**E1_penis_y_ganglios.** `((penile[tiab] OR penis[tiab]) AND (carcinoma[tiab] OR cancer[tiab] OR "squamous cell"[tiab] OR neoplasm*[tiab])) AND ("lymph node metastasis"[tiab] OR "lymph node metastases"[tiab] OR "nodal metastasis"[tiab] OR "nodal metastases"[tiab] OR "lymph node involvement"[tiab] OR "nodal involvement"[tiab] OR "nodal status"[tiab] OR "nodal disease"[tiab] OR "lymph node status"[tiab] OR "inguinal lymph node"[tiab] OR "inguinal node"[tiab] OR "lymphatic metastasis"[tiab] OR "regional lymph node"[tiab])`

**E2_penis_ganglios_biomarcador.** `((penile[tiab] OR penis[tiab]) AND (carcinoma[tiab] OR cancer[tiab] OR "squamous cell"[tiab] OR neoplasm*[tiab])) AND ("lymph node metastasis"[tiab] OR "lymph node metastases"[tiab] OR "nodal metastasis"[tiab] OR "nodal metastases"[tiab] OR "lymph node involvement"[tiab] OR "nodal involvement"[tiab] OR "nodal status"[tiab] OR "nodal disease"[tiab] OR "lymph node status"[tiab] OR "inguinal lymph node"[tiab] OR "inguinal node"[tiab] OR "lymphatic metastasis"[tiab] OR "regional lymph node"[tiab]) AND (biomarker*[tiab] OR marker*[tiab] OR immunohistochemi*[tiab] OR expression[tiab] OR serum[tiab] OR predict*[tiab] OR nomogram[tiab] OR prognostic[tiab] OR microRNA[tiab] OR mutation*[tiab] OR "tumor microenvironment"[tiab])`

**E3_con_MeSH_biomarcador.** `(("Penile Neoplasms"[MeSH]) OR ((penile[tiab] OR penis[tiab]) AND (carcinoma[tiab] OR cancer[tiab] OR "squamous cell"[tiab] OR neoplasm*[tiab]))) AND ("Lymphatic Metastasis"[MeSH] OR ("lymph node metastasis"[tiab] OR "lymph node metastases"[tiab] OR "nodal metastasis"[tiab] OR "nodal metastases"[tiab] OR "lymph node involvement"[tiab] OR "nodal involvement"[tiab] OR "nodal status"[tiab] OR "nodal disease"[tiab] OR "lymph node status"[tiab] OR "inguinal lymph node"[tiab] OR "inguinal node"[tiab] OR "lymphatic metastasis"[tiab] OR "regional lymph node"[tiab])) AND (biomarker*[tiab] OR marker*[tiab] OR immunohistochemi*[tiab] OR expression[tiab] OR serum[tiab] OR predict*[tiab] OR nomogram[tiab] OR prognostic[tiab] OR microRNA[tiab] OR mutation*[tiab] OR "tumor microenvironment"[tiab])`

## S1.6. Limits

Searches for mechanisms in other squamous carcinomas and for measurement were limited to English. Counts for channels C and E come from read-only runs and were not screened as such; the core set was proposed from the pooled reserve. OpenAlex applies word stemming and returned many conference abstracts and records without DOI, which were removed by the selection criteria. The selection is reasoned and is declared as not exhaustive.

## S1.7. Searches for previous reviews (1 December 2026)

These searches checked whether a review on lymphatic vessels in penile carcinoma already existed and identified the reviews and meta-analyses read in Section 1. They were run before the layered searches of S1.2 and are not part of the layers that produced the pooled candidates; the reviews and meta-analyses they found were added to the pool and 7 of them are in the core set.

| ID | Source | Equation | Limits | Records |
|---|---|---|---|---|
| F1-01 | PubMed | `("Penile Neoplasms"[mh] OR ((penile[tiab] OR penis[tiab]) AND (carcinoma[tiab] OR cancer[tiab]))) AND (lymphangiogen*[tiab] OR "lymphatic vessel*"[tiab] OR lymphovascular[tiab] OR "lymph node metasta*"[tiab] OR "nodal metasta*"[tiab]) AND (review[pt] OR systematic review[pt] OR meta-analysis[pt])` | cap 200 | 125 |
| F1-02 | PubMed | `("Penile Neoplasms"[mh] OR ((penile[ti] OR penis[ti]) AND (carcinoma[ti] OR cancer[ti]))) AND (biomarker*[tiab] OR "prognostic factor*"[tiab] OR "risk stratification"[tiab] OR "molecular pathology"[tiab]) AND (review[pt] OR systematic review[pt] OR meta-analysis[pt]) AND 2015:2026[dp]` | 2015–2026; cap 200 | 74 (180 unique PMIDs with F1-01) |
| F1-03 | Europe PMC | `(TITLE:"penile" OR TITLE:"penis") AND (TITLE_ABS:"lymphangiogenesis" OR TITLE_ABS:"lymphovascular" OR TITLE_ABS:"lymphatic vessel" OR TITLE_ABS:"lymph node metastasis" OR TITLE_ABS:"nodal metastasis") AND (PUB_TYPE:"review" OR PUB_TYPE:"systematic review" OR PUB_TYPE:"meta-analysis")` | cap 200 | 49 |
| F1-04 | PubMed | `(penile[tiab] OR penis[tiab]) AND (lymphangiogen*[tiab] OR "lymphatic vessel density"[tiab] OR D2-40[tiab] OR podoplanin[tiab])` | none; all document types | 8; no review on the topic |
| F1-05 | PubMed | `(penile[ti] OR penis[ti]) AND (meta-analysis[ti] OR meta-analysis[pt]) AND (lymph*[tiab] OR lymphovascular[tiab])` | none | not counted |
| F1-06 | Scite `search_literature` | review penile squamous cell carcinoma lymphangiogenesis lymphovascular invasion lymph node metastasis | 2015 onward; first 20 | 20; lexical search, no new review on lymphatic vessels |

F1-02 and F1-06 were the only searches of this step limited by date.

## S1.8. Update searches (9 December 2026)

| Source | Equation | Limits | Records |
|---|---|---|---|
| PubMed | `("Penile Neoplasms"[mh] OR ((penile[tiab] OR penis[tiab]) AND (carcinoma[tiab] OR cancer[tiab]))) AND (lymph*[tiab] OR nodal[tiab])` | entry date 1 to 9 December 2026 | 2; neither concerns lymphatic vessels or LVI (a systematic review of a hybrid sentinel-node tracer across tumor types and a scoping review of nodal imaging criteria) |
| PubMed | `(penile[tiab] OR penis[tiab] OR "Penile Neoplasms"[mh]) AND (lymphangiogen*[tiab] OR "lymphatic vessel*"[tiab] OR lymphovascular[tiab] OR D2-40[tiab] OR podoplanin[tiab] OR VEGF-C[tiab] OR "vascular invasion"[tiab])` | entry date 1 to 9 December 2026 | 0 |
| Europe PMC | `(TITLE_ABS:"penile" OR TITLE_ABS:"penis") AND (TITLE_ABS:"carcinoma" OR TITLE_ABS:"cancer") AND (TITLE_ABS:"lymphangiogenesis" OR TITLE_ABS:"lymphatic vessel" OR TITLE_ABS:"lymphovascular" OR TITLE_ABS:"lymphatic invasion" OR TITLE_ABS:"lymph node metastasis" OR TITLE_ABS:"nodal metastasis")` | creation date 1 to 9 December 2026 | 0 |

Corrections and retractions were checked again on 9 December 2026 through Crossref for the cited studies with a DOI recorded there; no correction or retraction was added since 1 December. Three records are not in Crossref or have no DOI (one DOI of the cited set, one study without DOI, and the study in Chinese).

