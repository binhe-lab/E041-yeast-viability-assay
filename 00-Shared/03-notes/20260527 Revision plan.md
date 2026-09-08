---
type: project_notes
project: E041
tags:
  - AI_chat
---
[[E041 SYTO9 + PI notes]]
Below is a structured revision plan based on:

* The **GENETICS decision letter and Reviewer \#1/#2 reports** 
* The **Obsidian revision notes and experimental summaries** 
* The current manuscript and figures 

The plan reframes the manuscript away from “method optimization of a commercial kit” and toward a microbiology-centered conceptual contribution: distinguishing membrane integrity, proliferative capacity, and stress-induced non-proliferative states.

---

# I. Significance: Reframed for a Microbiology Audience

## Core Problem in Microbial Stress Biology

Microbial geneticists routinely equate **viability with CFU formation**, yet CFU measures *proliferative capacity*, not immediate survival or membrane integrity. Dye-based assays measure membrane permeability, but are frequently treated as interchangeable with CFU without systematic validation in yeasts.

Reviewer #1’s critique that CFU is simple and sufficient highlights the central issue: **the manuscript currently reads as attempting to replace CFU.** 

That is not the strongest framing.

## Stronger Microbiology-Centered Pitch

The revised significance should emphasize:

1. **CFU and membrane-integrity assays measure distinct phenotypes.**

   * CFU → ability to resume proliferation.
   * PI/SYTO9 → plasma membrane integrity at a defined timepoint.
   * These are not equivalent under oxidative or antifungal stress.

2. **Oxidative stress uncouples membrane integrity from proliferative capacity.**

   * At 100 mM H₂O₂ in *C. glabrata*, CFU survival drops sharply while PI+ frequency remains low immediately after treatment.
   * This reveals a large population of **membrane-intact but non-proliferative cells**.

3. **The “intermediate/damaged” population is biologically informative.**

   * Not a staining artifact (buffer artifact was separately identified and corrected).
   * Consistent with oxidatively damaged but membrane-intact cells.
   * Not explained by secondary necrosis (time-course data in notes ).
   * Reveals stress-induced heterogeneity invisible to CFU.

4. **Cautionary message for microbiologists:**

   * A low PI+ fraction does not imply high survival.
   * CFU-based survival normalized to mock growth can mislead interpretation.
   * Standardization and clear analytical definitions are needed in yeast systems.

## Revised Significance Statement (Conceptual)

This study demonstrates that membrane integrity and proliferative capacity become uncoupled under oxidative and antifungal stress in yeast, revealing a substantial population of membrane-intact but non-proliferative cells. By systematically characterizing SYTO9/PI staining behavior and its relationship to CFU across species and stressors, we establish that dye-based and colony-based viability assays measure distinct cellular states. These findings provide both a practical framework for quantitative flow-based survival analysis and a caution against interpreting membrane-integrity assays as direct proxies for reproductive survival in microbial systems.

This framing directly addresses:

* Reviewer #1’s concern about lack of novelty 
* Reviewer #1’s physiological relevance critique
* Reviewer #2’s recognition of the intermediate population as meaningful 

---

# II. Overall Revision Strategy

## Overview

The revision should:

1. **Shift the central narrative**

   * From: “Optimized FungaLight assay”
   * To: “Membrane integrity and proliferative survival are distinct under stress”

2. **De-emphasize branding (“FungaLight”)**

   * Use “SYTO9/PI flow cytometry assay”
   * Introduce a distinct name only if necessary (e.g., SYTO9/PI-flow)

3. **Resolve major methodological criticisms**

   * Clarify CFU denominator issue (mock vs pre-treatment) 
   * Reconcile PI vs CFU discrepancies explicitly
   * Justify high H₂O₂ doses as dead-cell controls
   * Add milder doses and/or catalase-deficient strains if feasible

4. **Strengthen biological interpretation of the intermediate population**

   * Incorporate kinetic PI data
   * Incorporate FUN-1 data
   * Clarify buffer artifact vs oxidative-damage population

5. **Improve structural clarity**

   * Fix figure referencing issues
   * Add protocol schematic
   * Standardize terminology (“damaged” vs “dead-like”)

---

# III. Detailed Revision Plan by Manuscript Section

---

## 1. Title

**Current issue:** Reads as kit optimization.

**Proposed direction:**

“Membrane Integrity and Proliferative Survival Diverge After Oxidative and Antifungal Stress in Yeasts Revealed by SYTO9/Propidium Iodide Flow Cytometry”

Remove “FungaLight” from title (addresses PLOS and GENETICS concerns ).

---

## 2. Abstract

Revise to:

* Emphasize uncoupling of CFU and membrane integrity.
* Highlight discovery/characterization of membrane-intact non-proliferative cells.
* State explicitly that the assay is complementary, not a replacement.
* Mention cross-species validation and antifungal application.

---

## 3. Introduction

### A. Correct Overstatements (Reviewer #1, point 4) 

Revise claim that dye-based assays are mainly microscopy-based.

Add:

* Acknowledgment that quantitative mammalian AO/PI systems exist.
* Explicit statement that yeast systems lack standardization and systematic validation.

### B. Add Clear Conceptual Framing

Add subsection:

**“Membrane integrity is not equivalent to reproductive survival.”**

Cite:

* VBNC literature
* Stress-induced growth arrest
* Apoptosis-like phenotypes in yeast

Position your study as resolving this confusion experimentally.

---

## 4. Results

Reorganize for logical flow.

---

### Section 1: Spectral Properties and Baseline Gating

* Explicitly state buffer used in Fig. 1 (Reviewer #1 point 7) 
* Reference figures sequentially (fix non-sequential citations; Reviewer #1 point 5).
* Clarify gating rationale in text.

---

### Section 2: Buffer Effects and Artifact Removal

Reframe Fig. 2 as:

**“Staining buffer strongly influences apparent dead-like events.”**

Clarify:

* “Dead-like” population in mock = buffer artifact.
* 0.85% saline minimizes artifacts.
* CFU confirms buffer does not reduce viability.

This directly addresses confusion about “dead-like” terminology .

---

### Section 3: Identification of a Distinct Damaged Population Under Oxidative Stress

Rename consistently:

Use “damaged (intermediate)” throughout. Remove alternating terminology (Reviewer #1 point 6).

Clarify:

* Enhanced SYTO9 signal, not PI uptake.
* Show PI-only staining data.
* Explicitly address possibility of impaired PI uptake (Reviewer #1 point 3) .

Add:

* Microscopy validation (even limited).
* Clarify that 1 M H₂O₂-treated cells are fully PI+ (control condition).

---

### Section 4: Reconciling CFU and PI Discrepancy

This must be expanded and clarified.

#### A. Correct CFU Normalization

Explain explicitly (from notes ):

* Original denominator was mock-after-2h.
* This reflects growth potential, not baseline survival.
* Provide recalculated survival using pre-treatment CFU.
* Show mock growth factor (~2–3 fold).

Do not multiply by arbitrary factor without showing raw data; instead:

* Present both calculations transparently.

#### B. Direct Comparison

Create panel:

* CFU (pre vs post)
* %PI+
* %Damaged
* %Live

Interpret:

* At 100 mM: large PI− fraction but low CFU → non-proliferative, membrane-intact cells.
* Time course shows no major delayed PI uptake → argues against “secondary necrosis” hypothesis (notes ).

This addresses Reviewer #1 point 3 directly.

---

### Section 5: Cross-Species Validation

Clarify:

* Physiological ranges for each species.
* Explicitly state that high-dose H₂O₂ used as dead-cell control (addresses “non-physiological” critique).

If feasible:

Add catalase-deficient mutant (Reviewer #1 point 2) :

* Show shift in damaged population at lower H₂O₂.
* This would significantly strengthen biological relevance.

---

### Section 6: Amphotericin B Application

Emphasize:

* Strong correlation with CFU.
* Intermediate population appears under drug stress.
* Demonstrates generalizability beyond peroxide.

---

## 5. Discussion

Reframe completely.

### A. Not a Replacement for CFU

State clearly:

* CFU measures reproductive capacity.
* SYTO9/PI measures membrane integrity.
* These phenotypes diverge under stress.

### B. Biological Interpretation of Damaged Cells

Based on notes :

Propose:

* Oxidatively damaged but membrane-intact.
* Possibly senescent or metabolically impaired.
* Distinct from immediate necrosis.

Support with:

* Time-course PI data.
* FUN-1 staining (metabolic activity proxy).
* Absence of delayed PI increase.

### C. Practical Guidance

Include subsection:

**Recommendations for using SYTO9/PI in yeast**

* Use saline buffer.
* Use lethal-dose control.
* Report gating coordinates.
* Report CFU normalization method.
* Do not interpret PI− as fully viable.

This transforms the paper into a standards-setting resource.

---

## 6. Methods

### A. Add Protocol Flow Diagram (Reviewer #1 point 9) 

Include:

* Treatment
* Washing
* Staining buffer
* Incubation time
* Cytometer settings
* Gating workflow

### B. Clarify:

* Exact voltages
* Compensation settings
* Dead-cell controls
* CFU normalization formulae

---

## 7. Terminology Standardization

Use:

* Live = PI−, low SYTO9 shift
* Dead = PI+
* Damaged = PI−, high SYTO9 shift

Reserve “dead-like” only when referring to buffer artifact (and then eliminate after revision).

---

# IV. Optional but High-Impact Additions

If feasible before resubmission:

1. Catalase mutant (low-dose H₂O₂ shift).
2. Oxonol or membrane potential dye.
3. FUN-1 quantification by flow.
4. Explicit ROS staining correlation.

These would directly counter “limited novelty” concerns  Journal Strategy

Given prior rejections :

More appropriate venues:

* mSphere (ASM)
* Journal of Fungi
* FEMS Yeast Research
* Microbiology (Society for General Microbiology)

The manuscript will be substantially stronger if reframed around stress biology rather than kit optimization.

---

# VI. Summary of Core Changes

1. Reframe around biological uncoupling of membrane integrity and proliferation.
2. Clarify CFU normalization and resolve discrepancy.
3. Standardize terminology and improve figure logic.
4. Strengthen evidence for damaged population.
5. Add protocol schematic and methodological transparency.
6. Remove emphasis on kit branding.

This approach converts the manuscript from a “methods optimization” paper into a mechanistically informative study with methodological guidance for microbial stress biology.
