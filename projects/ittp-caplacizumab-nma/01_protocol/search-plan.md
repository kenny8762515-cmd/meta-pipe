# Search plan — ittp-caplacizumab-nma

## Databases (user decision 2026-12-19)
| Source | Role |
|---|---|
| PubMed/MEDLINE | Mandatory |
| Scopus | Mandatory |
| ClinicalTrials.gov | Supplementary: completed/unpublished trials, ROB-MEN |
| Reference lists of included studies and recent SR/MA (e.g. PMID 41478741, 38874905) | Backward citation |

Embase and Cochrane CENTRAL: **not searched** (to be reported as a limitation).

## Limits
- Publication date: 2005-01-01 to search date.
- No language limit; no study-design filter (observational studies eligible).
- Exclude case reports/editorials/comments only by publication type.

## PubMed
```
("Purpura, Thrombotic Thrombocytopenic"[Mesh] OR "thrombotic thrombocytopenic purpura"[tiab]
  OR "thrombotic thrombocytopaenic purpura"[tiab] OR iTTP[tiab] OR aTTP[tiab] OR "immune TTP"[tiab]
  OR "acquired TTP"[tiab] OR "ADAMTS13 deficiency"[tiab])
AND
(caplacizumab[tiab] OR "ALX-0081"[tiab] OR "ALX 0081"[tiab] OR Cablivi[tiab] OR "anti-von Willebrand"[tiab]
  OR "anti-VWF"[tiab] OR nanobod*[tiab] OR "Single-Domain Antibodies"[Mesh]
  OR rituximab[tiab] OR "Rituximab"[Mesh] OR "anti-CD20"[tiab]
  OR "Plasma Exchange"[Mesh] OR "plasma exchange"[tiab] OR plasmapheresis[tiab] OR "Plasmapheresis"[Mesh]
  OR "Adrenal Cortex Hormones"[Mesh] OR corticosteroid*[tiab] OR glucocorticoid*[tiab] OR steroid*[tiab]
  OR methylprednisolone[tiab] OR prednisone[tiab] OR prednisolone[tiab]
  OR immunosuppress*[tiab] OR "Immunosuppressive Agents"[Mesh] OR treatment*[ti] OR therap*[ti] OR management[ti] OR outcome*[ti])
AND ("2005/01/01"[dp] : "3000"[dp])
NOT (case reports[pt] OR editorial[pt] OR comment[pt])
NOT (animals[mh] NOT humans[mh])
```

## Scopus
```
TITLE-ABS-KEY ( "thrombotic thrombocytopenic purpura" OR "thrombotic thrombocytopaenic purpura" OR ittp OR attp
  OR "immune TTP" OR "acquired TTP" OR "ADAMTS13 deficiency" )
AND TITLE-ABS-KEY ( caplacizumab OR "ALX-0081" OR cablivi OR "anti-von Willebrand" OR "anti-VWF" OR nanobod*
  OR rituximab OR "anti-CD20" OR "plasma exchange" OR plasmapheresis OR corticosteroid* OR glucocorticoid*
  OR steroid* OR methylprednisolone OR prednisone OR prednisolone OR immunosuppress* )
AND PUBYEAR > 2004
AND NOT DOCTYPE ( le OR ed OR no )
```

## Known-item check (verified 2026-12-19: PubMed string = 1,401 records, all 7 retrieved)
TITAN PMID 26863353; HERCULES 30625070; Coppo 2021 Blood 33150928; real-world caplacizumab vs SOC (Blood Adv 2022)
35930694; Capla cohort (EClinicalMedicine 2025) 40235949; pre-emptive/front-line rituximab (Blood 2018) 30201758;
rituximab first-line (J Int Med Res 2017) 28639502. A missed known item triggers revision before screening.

## Peer review of strategy
PRESS 2015 checklist (McGowan et al., J Clin Epidemiol 2016;75:40-46) self-check recorded in `02_search/`.
