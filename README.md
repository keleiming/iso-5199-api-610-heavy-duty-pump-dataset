---
license: cc-by-4.0
task_categories:
  - tabular-classification
language:
  - en
tags:
  - industrial-engineering
  - centrifugal-pumps
  - asme-b73-1
  - iso-5199
  - api-610
  - chemical-engineering
  - metallurgy
  - corrosion
pretty_name: Industrial Process Pump Engineering Dataset — ASME B73.1, ISO 5199, API 610, 223 OEM SKUs & 10 ASTM Cast Alloys (2026 Rev-A)
---

# Industrial Process Pump Engineering Reference Dataset & HTML5 Calculators (2026 Rev-A)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25122077.svg)](https://doi.org/10.5281/zenodo.25122077)

Open-access mechanical, hydraulic, and foundry metallurgy reference dataset compiled by **[YSM Pumps Engineering (Jinan Yingsiman Machinery Co., Ltd.)](https://ysmpumps.com/)** (`Wikidata: Q141305637` · **Zenodo DOI: [`10.5281/zenodo.25122077`](https://zenodo.org/records/25122077)**) for chemical process engineers, refinery rotating-equipment specialists, pulp & paper reliability teams, and university fluid-mechanics laboratories.

## Included Machine-Readable Engineering Tables, Vector Manuals & Interactive Tools

1. **`ASME_B73_1_75_Pump_Size_Envelopes_2026.csv` (75 ASME B73.1 Sizes)**:
   Standardized overall length (`CP`), centerline height (`D`), discharge height (`X`), suction-to-discharge offset (`Y`), baseplate numbers, and power-frame cross-walk across **42 Goulds 3196 (`STX/MTX/LTX/XLTX`)** and **33 Flowserve Durco Mark 3 (`1K/2K/3K`, Lo-Flo & Self-Priming)** models -> **[Live 75-Size ASME B73.1 Directory](https://ysmpumps.com/pumps/)**.
2. **`ASME_B73_1_223_OEM_Replacement_Part_SKUs_2026.csv` (223 OEM Part Numbers)**:
   Complete wet-end and power-end ANSI item cross-reference (`100` Volute Casing, `101` Impeller, `184` Seal Chamber/Cover, `122` Shaft, `126` Hook Sleeve, `228A` Bearing Frame) including Durco root casting codes -> **[Interactive 223-SKU OEM Part Lookup & BOM Builder](https://ysmpumps.com/ansi-pump-part-cross-reference/)** | **[223 Individual Part Pages](https://ysmpumps.com/parts/)**.
3. **`ISO_5199_API_610_G3175_G171_242_Pump_Models_2026.csv` (242 Heavy-Duty, Metric & Cross-Brand Models)**:
   Full nozzle, frame, hydraulic envelope, and metallurgy dataset covering:
   - **[YSM G3175 / 3180 / 3185 Heavy-Duty Paper Stock Pumps (39 Sizes)](https://ysmpumps.com/heavy-duty-pumps/g3175-paper-stock/)** (up to 6% pulp consistency)
   - **[YSM AC / DW / DN ISO 5199 & ISO 2858 Metric Process Pumps (78 Sizes)](https://ysmpumps.com/iso-pumps/)**
   - **[YSM KZ API 610 (12th Ed.) OH2 Centerline Refinery Pumps (32 Sizes)](https://ysmpumps.com/api-610-pumps/kz-oh2/)**
   - **[YSM G171 Vertical Chemical Sump & KVT VS1/VS6 Vertical Turbine Pumps (35 Sizes)](https://ysmpumps.com/vertical-pumps/)**
   - **[YSM KM Horizontal High-Pressure Ring-Section Multistage Pumps (18 Sizes)](https://ysmpumps.com/multistage-pumps/km-series/)**
   - **[Cross-Brand ASME B73.1 Drop-In Replacements (40 Sizes: Summit 2196, Peerless 8196, Griswold 811, Aurora 3550, PumpWorks, Goulds 3796)](https://ysmpumps.com/replacements/)**
4. **`ASTM_10_Cast_Alloys_40_Corrosive_Chemical_Duties_2026.csv` (10 Foundry Alloys × 40 Severe Chemical Duties)**:
   Concentration and temperature windows across `WCB`, `CF8M (316SS)`, `CF3M (316L)`, `CD4MCu Duplex`, `CN7M (Alloy 20)`, `Monel M-35-1`, `Cast Nickel CZ-100`, `Hastelloy B-2`, `Hastelloy C-276`, `Titanium Gr.2`, and `Zirconium 702C` -> **[40 Chemical Metallurgy Datasheets](https://ysmpumps.com/alloys/)** | **[Master ASTM Pump Materials Compatibility Guide](https://ysmpumps.com/resources/materials-compatibility/)**.
5. **Three Print-Ready Vector Engineering PDF Manuals (`Rev-A 2026`)**:
   - `YSM-G196-Goulds-3196-Parts-List-Interchangeability-Manual-RevA-2026.pdf`
   - `YSM-D-Mark-III-Durco-Mark-3-Parts-List-Root-Alloy-Manual-RevA-2026.pdf`
   - `YSM-ISO-5199-API-610-G3175-G171-Master-Engineering-Catalog-RevA-2026.pdf`
6. **`index.html` — Zero-Dependency Offline/Browser Centrifugal Pump Engineering Calculators**:
   Standalone HTML5/JS implementation of the **[5 Free Online Pump Engineering Calculators](https://ysmpumps.com/tools/)**:
   - [Pump Affinity Laws & Impeller Trim Diameter Calculator](https://ysmpumps.com/tools/pump-affinity-laws-impeller-trim-calculator/)
   - [NPSHa Altitude, Vapor Pressure & Cavitation Margin Calculator](https://ysmpumps.com/tools/npsha-cavitation-margin-calculator/)
   - [ASTM Cast Alloy Chemical Corrosion Selector](https://ysmpumps.com/tools/chemical-pump-alloy-corrosion-selector/)
   - [ASME B73.1 Envelope (AA–A120) & Cross-Brand Frame Matcher](https://ysmpumps.com/tools/ansi-b73-1-dimensional-envelope-frame-matcher/)
   - [223-SKU OEM Part Cross-Reference & BOM Builder](https://ysmpumps.com/tools/ansi-b73-1-oem-part-cross-reference-bom-builder/)

## First-Party Zibo Foundry & CNC Verification Videos (`@ysmpumps`)

- [41s ANSI B73.1 Parts Warehouse & CAK5085 CNC Machining Tour](https://youtu.be/xPSRO2XMOYw)
- [48-Hour Dispatch Stock: Goulds 3196 & Durco Mark 3 Casings and Covers](https://youtu.be/KGBB5fQAt6M)
- [Korean DN Solutions Horizontal CNC Boring of Alloy Volutes](https://youtu.be/zS-43qGaTvY)
- [CK5225B 2.5m Vertical Turret Lathe Machining Large ISO 5199 & Paper Stock Casings](https://youtu.be/J7Y478NLllw)
- [From CNC Alloy Machining to ANSI Bare-Shaft Assembly & ISPM-15 Crating](https://youtu.be/lxN4eXpV4SU)

## Citation (BibTeX)

```bibtex
@dataset{ysm_pumps_industrial_engineering_2026,
  author       = {{YSM Pumps Technical Editorial Team}},
  title        = {{Industrial Process Pump Engineering Dataset: ASME B73.1, ISO 5199, API 610, 223 OEM SKUs and 10 ASTM Cast Alloys (Rev-A 2026)}},
  year         = {2026},
  publisher    = {Zenodo / Jinan Yingsiman Machinery Co., Ltd. (YSM Pumps)},
  doi          = {10.5281/zenodo.25122077},
  url          = {https://doi.org/10.5281/zenodo.25122077}
}
```

## Official Technical Documentation Mirrors, Engineering Handbooks & Slide Atlases

- **Read the Docs (6-Chapter Engineering Reference)**: [ASME B73.1, EN ISO 5199 & API 610 Engineering Documentation](https://asme-b73-1-pump-engineering.readthedocs.io/en/latest/) | [GitHub Source Repository](https://github.com/keleiming/asme-b73-1-pump-engineering)
- **Field MRO & Clearance Handbook Repository**: [Chemical Process Pump Field MRO, Durco Mark 3 .002" Axial Clearance, Seal Concentricity & Missing Nameplate Handbook](https://github.com/keleiming/chemical-pump-mro-handbook)
- **Hashnode Engineering Blog**: [YSM Pumps Engineering Blog](https://ysmpumps.hashnode.dev/)
  - [Implementing Centrifugal Pump Affinity Laws, Impeller Trim Limits & Altitude NPSHa Corrections in Zero-Dependency JavaScript](https://ysmpumps.hashnode.dev/implementing-centrifugal-pump-affinity-laws-impeller-trim-limits-altitude-npsha-corrections-in-zero-dependency-javascript)
  - [Structuring Machine-Readable Industrial Engineering Catalogs: Sharded llms.txt, Markdown Negotiation & Schema.org PropertyValue](https://ysmpumps.hashnode.dev/structuring-machine-readable-industrial-engineering-catalogs-sharded-llms-txt-markdown-negotiation-schema-org-propertyvalue)
- **HackMD Quick Reference Cheat Sheets**:
  - [ASME B73.1, EN ISO 5199 & API 610 Pump Dimensional & OEM Crosswalk Cheat Sheet](https://hackmd.io/@ysmpumps/rJRFuzdbmg)
  - [ASTM Cast Pump Alloy Selection & Chemical Corrosion Limits Quick Reference](https://hackmd.io/@ysmpumps/SJgiktfOZXe)
- **Speaker Deck (3 Vector Engineering Slide Atlases)**: [keleiming on Speaker Deck](https://speakerdeck.com/keleiming)
  - [ASTM Cast Alloy Selection Atlas for Sulfuric, Phosphoric, Halide & Slurry Process Pumps (10 Alloys x 40 Duties)](https://speakerdeck.com/keleiming/ysm-astm-10-cast-alloys-chemical-pump-selection-atlas-16x9-deck-2026)
  - [ASME B73.1 vs. EN ISO 5199 vs. API 610 (12th Ed. OH2) Centrifugal Process Pump Selection Benchmark](https://speakerdeck.com/keleiming/ysm-asme-b73-1-vs-iso-5199-vs-api-610-oh2-selection-benchmark-16x9-deck-2026)
  - [EN ISO 5199, API 610 OH2, G3175 Paper Stock & G171 Vertical Sump Process Pumps Master Engineering Catalog](https://speakerdeck.com/keleiming/ysm-iso-5199-api-610-g3175-g171-master-engineering-catalog-reva-2026)
- **GitLab Open Process Pump Standards Benchmark Repository (`DR 92`)**: [https://gitlab.com/ysmpumps/pump-standards-benchmark](https://gitlab.com/ysmpumps/pump-standards-benchmark)
- **SlideShare Official Engineering Manuals & Vector Slide Atlases (`DR 92`)**: Profile: [https://www.slideshare.net/YSMPumpsBombasIndust/slideshows](https://www.slideshare.net/YSMPumpsBombasIndust/slideshows)
  - [ASTM Cast Alloy Selection Atlas for Sulfuric, Phosphoric, Halide & Slurry Process Pumps (10 Alloys x 40 Duties)](https://www.slideshare.net/slideshow/astm-cast-alloy-selection-atlas-for-sulfuric-phosphoric-halide-slurry-process-pumps-10-alloys-x-40-duties/289661915)
  - [ASME B73.1 vs. EN ISO 5199 vs. API 610 (12th Ed. OH2) Centrifugal Process Pump Selection Benchmark](https://www.slideshare.net/slideshow/asme-b73-1-vs-en-iso-5199-vs-api-610-12th-ed-oh2-centrifugal-process-pump-selection-benchmark/289661920)
  - [Goulds 3196 Replacement Parts List, Item Numbers & ASME B73.1 Dimensional Interchangeability Manual (YSM G196 Rev-A)](https://www.slideshare.net/slideshow/goulds-3196-replacement-parts-list-item-numbers-asme-b73-1-dimensional-interchangeability-manual-ysm-g196-rev-a/289661925)
  - [Flowserve Durco Mark 3 Replacement Parts List, Root Casting Numbers & .002" Reverse-Vane Clearance Manual (YSM D Mark III)](https://www.slideshare.net/slideshow/flowserve-durco-mark-3-replacement-parts-list-root-casting-numbers-002-reverse-vane-clearance-manual-ysm-d-mark-iii/289661928)
- **Google Blogger — Zibo Alloy Pump Foundry & QA Log (`DR 94`)**: [https://zibo-pump-foundry.blogspot.com/](https://zibo-pump-foundry.blogspot.com/)
  - [Unitized One-Piece Cast CF3M (316L) Self-Priming ANSI Pumps — 6x4SP-13 & 206 kg Export Dispatch](https://zibo-pump-foundry.blogspot.com/2026/12/unitized-one-piece-cast-cf3m-316l-self.html)
  - [WCB Carbon Steel 1.5x1-82 & Goulds 3196 2x3-10 Bare-Shaft Process Pumps for Thermal Oil & Tank Farms](https://zibo-pump-foundry.blogspot.com/2026/12/wcb-carbon-steel-15x1-82-goulds-3196.html)
  - [Inside Zibo Stocked Exotic Castings (CD4MCu & Hastelloy C-276) & Regional Pump Repair Shop Partner Program](https://zibo-pump-foundry.blogspot.com/2026/12/inside-zibo-stocked-exotic-castings.html)
- **Substack — Process Pump Metallurgy & Reliability Notes (`DR 94`)**: [https://ysmpumps.substack.com/](https://ysmpumps.substack.com/)
  - [Why CF8M (316SS) Impellers Wash Out in Wet-Process Phosphoric Acid—and How Solution-Annealed CD4MCuN Duplex (≥250 HBW) Triples MTBF](https://ysmpumps.substack.com/p/why-cf8m-316ss-impellers-wash-out)
  - [Preventing Mechanical Seal Premature Failure on Back-Pull-Out ANSI Pumps: Horizontal CNC Boring & Rabbet Concentricity](https://ysmpumps.substack.com/p/preventing-mechanical-seal-premature)
- **GitBook — Chemical Process Pump Field MRO & .002" Clearance Handbook (`DR 92`)**: [https://ysm-pumps.gitbook.io/ysm-pumps-docs/](https://ysm-pumps.gitbook.io/ysm-pumps-docs/)
  - [1. Durco Mark 3 Reverse-Vane .002" Axial Clearance Calibration](https://ysm-pumps.gitbook.io/ysm-pumps-docs/1.-durco-mark-3-reverse-vane-.002-axial-clearance-calibration)
  - [2. Seal-Chamber Rabbet Concentricity & API 682 Flush Plans](https://ysm-pumps.gitbook.io/ysm-pumps-docs/2.-seal-chamber-rabbet-concentricity-and-api-682-flush-plans)
  - [3. Corroded or Missing Pump Nameplate 6-Step Caliper ID](https://ysm-pumps.gitbook.io/ysm-pumps-docs/3.-corroded-or-missing-pump-nameplate-6-step-caliper-id)
  - [4. Cross-Brand ASME B73.1 Baseplate Drop-In Verification](https://ysm-pumps.gitbook.io/ysm-pumps-docs/4.-cross-brand-asme-b73.1-baseplate-drop-in-verification)
- **Gravatar Verified Foundry Engineering Profile (`DR 97`)**: [https://gravatar.com/ysmpumps](https://gravatar.com/ysmpumps)
- **Medium Engineering Guides (`DR 94`)**: [https://medium.com/@keleiming3](https://medium.com/@keleiming3)
  - [How to Cross-Reference Goulds 3196 & Flowserve Durco Mark 3 Wet-End Castings Without OEM Assembly Drawings](https://medium.com/@keleiming3/how-to-cross-reference-goulds-3196-flowserve-durco-mark-3-wet-end-castings-without-oem-assembly-439e7ad907bd)
  - [Selecting Heavy-Duty Paper Stock & Liquor Pumps (3175 Pattern vs. EN ISO 5199) for Pulp Mills](https://medium.com/@keleiming3/selecting-heavy-duty-paper-stock-liquor-pumps-3175-pattern-vs-en-iso-5199-for-pulp-mills-a3bc54bee481)
