---
team:
  - Hanxi Tang
tags:
  - E041
  - manuscript
---
Link to [[Grad, Hanxi Tang (2022-2024)]]
Link to [E041 ELN notes compiled](https://docs.google.com/document/d/1OLUhLkXcrMcboFZ30TCx9xegfTyam9uMfaBHf-tnnbA/edit?usp=sharing)

# 2026-08-31, planning revision order
_reference_
[[20260527 Revision plan, ChatGPT]]

_todo_
- **Abstract**
- **Introduction**
- **Results**
	- [ ] 1. Manufacturer's protocol present issues
		- Fig. 1, dye properties, advantage over PI alone, yet following the manufacturer's protocol resulted in large sample-to-sample variability and an apparent "dead cell" population in the mock sample.
	- [ ] 2. Buffer and other staining condition optimization
		- Fig. 2, saline buffer
		- Fig. S?, Dye concentration and staining time
	- [ ] 3. Damaged population revealed by dye under sublethal doses
		- Fig. 3, SYTO 9 marks damaged cells, PI only for dead
	- [ ] 4. Reconcile CFU and Dye discrepancy
		- Fig. 4, CFU vs Dye discrepancy
		- Fig. S?, microscopy for PI and FUN-1 confirms damaged but not red
	- [ ] 5. Cross-species validation
		- Fig. 5, SYTO 9/PI protocol works for two other model yeast species
	- [ ] 6. Method works for quantifying antifungal stress survival
		- Fig. 6, 
- **Discussion**
# 2026-08-27, summer progress and plan
> [!abstract] Summer 2027
> During the summer of 2027, specifically in July, I did a few more experiments aimed at getting credible results for how %PI-positive compares with CFU, using either pre-treatment CFU or mock-treated CFU as the denominator; I also collected microscopy images to help validate the flow data

- **Theoretical derivation clarifies relationship between CFU and PI+**
	- note that %PI+ is the number of PI+ cells divided by the total number of cells in the _same population_ and _at the same time_
	- the two common ways of using CFU to measure survival both differ from the PI+ metric in the denominator choice
		- when survival by CFU is measured by dividing post-treatment CFU by **pre-treatment CFU**, this doesn't account for newly reproduced cells during the treatment. while this may be negligible at high stress levels, at low stress, the difference could be significant
		- when the denominator in the CFU-based survival estimate is the **CFU of the mock-treated sample**, that includes the new growth in the mock sample during the treatment timeframe, which amounts to approximately 3 fold. this will then result in an estimate that is lower than the %PI+. this CFU-based estimate is better described as the percent of realized growth potential, as the comparator is how much the population would have grown had there been no stress.
	- to make the CFU-based estimate most comparable with %PI+, we could have **counted** the number of cells in the post treatment CFU sample being plated. this will allow us to obtain a direct estimate of the % survival. while this is feasible, in practice few labs do that and itself is subject to errors.
- 
# 2026-06-10, reanalyze dye concentration data
- turns out I've copied over the 20231120, 21, 22 data when analyzing the SYTO 9 permeability at different H2O2 doses.
- my question when reanalyzing the dye concentration experiment is this: in Fig. S2, we showed that for the mock-treated sample, there were practically 0% PI+ cells regardless of the PI dye concentration (from 250x to 2000x). However, I suspected that at 100 mM H2O2, PI+ percentage may actually depend on PI dye concentration. And that turns out to be true.
  ![[20260610-E041-PI-dye-on-100mM-H2O2-treated-Cg.png]]
	- we can see that at increasing concentrations of PI (decreasing dilutions), the %PI+ increases from 1.9% to 10.5%
- 
# 2026-05-28, revision checklist
Based on [[20260527 Revision plan, ChatGPT]]

> [!important] Keypoints
> 1. Optimized two-dye viability assay for flow cytometry
> 2. STYO 9/PI identifies a damaged cell population. SYTO 9 is more sensitive in picking up this subpopulation, which is not identified by PI alone.

https://academic.oup.com/lambio/article/55/5/338/6699466, letters in applied microbiology

## 1. Title
A Flow Cytometry-Based Viability Assay Reveals a Damaged Cell State in Yeasts After Oxidative Stress and Antifungal Treatment

## 2. Abstract
Leave until the end
- viability staining allows for rapid assessment of survival; when coupled with flow cytometry, it provides quantitative information and is amenable to high throughput screening
- application of viability dye assays in yeast is sporadic; both method and result reporting lack consistent standards, impeding reproducibility; often done as an alternative to CFU with no systematic comparison to prove that their results are directly comparable.
- we systematically tested and optimized SYTO9 + PI assay for quantifying post stress survival in diverse yeast species using flow cytometry; we found
	- buffer choice is critical for minimizing staining artifacts
	- %PI positive cells can be much lower than CFU estimates of non-proliferative cells, cautioning against treating their results as being interchaneable
	- SYTO9 + PI staining revealed a novel damaged cell state not visible to the binary CFU assay, hence complementing the latter by providing more nuanced survival data
## 3. Introduction
- viability quantification is crucial for microbiology, including yeast research
- traditionally this is done via CFU, which is still the gold standard; but CFU is time- and labor-intensive, and limited in throughput.
- viability staining is fast and when coupled with flow cytometry is scalable and provides quantitative rather than binary information.
	- [ ] well-established in mammalian studies but not in yeast research
- current problems with viability staining in yeasts
	- lack method and result reporting standards, hindering reproducibility and the ability to compare results across studies
	- literature often reports either CFU or viability staining-based estimates for viability but rarely both, raising questions about whether their results can be directly compared.
	- [ ] briefly note that membrane integrity is not equivalent with proliferative survival: cite VBNC, stress-induced growth arrest, apoptosis-like phenotypes in yeast (leave details to discussion)
- what we did
	- systematically tested a LIVE/DEAD assay (SYTO9+PI) coupled with flow cytometry for yeast research, generating an optimized and standard protocol.
	- show that viability staining based estimates of non-viable cells diverge from the CFU-based estimates of non-proliferative cells
	- SYTO9 + PI flow cytometry assay revealed a subpopulation of damaged cells, demonstrating the ability of the assay to provide quantitative, more nuanced survival information than CFU.

## 4. Results
### Dye vs CFU
- measure distinct quantities
	- Two CFU based estimates:
		1) fraction of growth potential (%GP)
		2) ratio of final over original (F/O)
	- Dye-based estimates:
		- fraction of cells with compromised plasma membrane
		- denominator are all the assayed cell events at the end of treatment
		- numerator is strictly a subset of the events in the denominator
		- a true fraction measurement
		- doesn't 

# 2026-05-26, revision notes
- **What's the main point of the paper?**
	- PI + SYTO9 staining coupled with flow cytometry provides a highly quantitative, fast, and scalable method for measuring the impact of stress and drug treatment on yeast cell viability. We show that its results are consistent in rank order with the Colony Forming Units (CFU) assay, but at the same time, the two methods measure different cellular phenotypes and are not directly comparable. This raises an important warning against interpreting PI and other dye based viability estimates as direct replacement for CFU.
- **Important results**
	- Choice of staining buffer can have significant impact on the results. 0.83% saline buffer results in the least staining artifacts in our test of several commonly used buffer solutions.
	- PI and SYTO9 co-staining reveals a novel subpopulation with distinct staining patterns compared with the live and dead cells. Additional results suggest they  represent oxidatively damaged cells. This shows PI+SYTO9 can provide more nuanced population survival states than the binary outcomes by CFU.
	- 

> [!summary] What are the main results?



# 2026-04-01, summary and plan

> [!summary] Executive Summary
> - **PI staining**: 0.1 M treated sample shows three subpopulations -- dead, severely damaged and lightly damaged (2025-08-11)
> - **FUN1 staining**: 0.1 M treated samples show ~43% dead (2025-12-12)

_todo_
- [ ] FUN1 microscopy results
- [ ] PI staining microscopy vs flow cytometry
- [ ] PI vs CFU, same or different?
# 2026-03-03, Compile results for revision
I copied all #E041 notes from my [ELN](https://docs.google.com/document/d/1eQJYNPLjlV1sPQhpZJZMD4FMvEjib8_ohcUrEai-bIU/edit?usp=sharing) to a separate [gDoc](https://docs.google.com/document/d/1OLUhLkXcrMcboFZ30TCx9xegfTyam9uMfaBHf-tnnbA/edit?usp=sharing) in order to review all the experiments and notes I've compiled since last August. Here are some running notes
## Hypotheses
- Two hypotheses about why we are seeing a low percentage of PI+ cells even when CFU assay reports a high amount of death
	1. timing, takes time for oxidatively-damaged cells to lose plasma membrane integrity
	2. cells are alive but non-viable, entering a senescent state

## Major Results
### PI staining
#### 2025-08-11, PI-stain, 0 min
overlay of 1 M, 0.1 M, 0 M (mock) treated samples, PI-stained, YL2
  ![[20250811-E041-overlay-PI-stained.png]]
- the 0.1 M treated sample display three sub-populations:
	1. dead (overlapping with red)
	2. more severely damaged (middle)
	3. slightly damaged (slightly shifted from green)
- ==note the middle population was never observed before or after this experiment.==
#### 2025-08-27, SYTO 9/PI co-stain, 0 min

| Channel | Voltage (mV) | Signal range | Background\*               |
| :------ | :----------- | :----------- | :------------------------- |
| FSC     | 360          | 100-500      |                            |
| SSC     | 400          | 50-400       |                            |
| BL1     | 300          | 102\-106     | 18% above 100, median 116  |
| BL3     | 300          | 50 \- 106    | 3.2% above 100, median 111 |
![[20250827-E041-SYTO9-PI-stained.png]]
- If we look at BL3, the distribution of yellow (0.1 M treated) is consistent with the previous PI-stained sample.

![[20250827-E041-FGL-stained-PI-histogram.png|600]]

#### 2025-08-29, PI-stained, time course by flow or microscopy
- Didn't see any obvious increase in % PI+ by either method
### FUN1 staining
#### Basics of FUN1 staining
*Reference*

- “Probes for Yeast Viability,” [https://www.thermofisher.com/order/catalog/product/F7030](https://www.thermofisher.com/order/catalog/product/F7030), [manual PDF link](https://documents.thermofisher.com/TFS-Assets/LSG/manuals/mp07009.pdf)

*Notes*

- Expected  
	- Live cells: fluorescent intravacuolar structures  
	- Dead cells: exhibit extremely bright, diffuse, green-yellow fluorescence.  
	- Cells with intact membranes but with little or no metabolic activity:   
    diffuse green cytoplasmic fluorescence and lack fluorescent intravacuolar bodies  
- Live cells   
	- convert the dye from a diffusely green to a compact orange-red color
	   ![[20260403-FUN1-spectra.png|600]]
	- Formation of Cylindrical IntraVacuolar Structures (CIVS) occurs within 30 min for metabolically active, live yeast cells.
	- CIVS formation will be affected by cell growth states. For example, stationary phase cells and cells exposed to stressors would require a “recovery” phase in order to form the structure.  
	- Dye concentration and cell density also affect the dye patterns  
- Dead cells  
	- With a compromised plasma membrane, dead cells accumulate more dye than live cells.  

- Usage:  
	- At the typical reagent dilutions and volumes, this kit contains sufficient material to perform at least 1000 individual tests on yeast in 96-well assay plates and many more preparations for analysis by fluorescence microscopy.  
  - Optical filter settings  
	- To get total intensity: use longpass filter, Ex/Em 480 nm / \> 530 nm  
	- To get ratiometric analysis (R/G): use bandwidth filter  
		- G: 480 nm / 530±15 nm  
		- R: 480 nm / \~600 nm (max emission \~590 nm. Manual also recommends the TexasRed setting near 620 nm)  
  - Basic staining protocol  
    - For 50 μl cells (0.05-0.5 OD), add FUN-1 to a final concentration of 10 μM (5-20 μM). Stock \= 300 μl of 10 mM in DMSO, 1000x dilution, 50 nL (prepare a 2x dilution from the stock in 2% D-(+)-glucose and 10 mM Na-HEPES (pH7.2) buffer. (GH)  
    - Mix thoroughly and incubate at 30C in the dark for 30 minutes.  
    - Use 5 μl for microscopy (enough for 10 samples)  
    - Or take 10 μl (\~2E5 cells) and dilute with water or PBS to 100 μl, use for flow.  
    - Used this way, 300 μl is good for 300 mL / 50 μl \= 6000 stains. Even if we scale this up to 100 μl per sample, we can still get 3000 stains  
  - Microscopy experiment  
    - Prepare \~ 1E7 of mid-log and heat-killed cells, for 1-2 species (0.5 ODml or so).  
    - Resuspend in 100 μl of 10 μM of FUN-1 diluted in GH solution (500 μl total, needs 0.5 μl, could prepare 1 mL, with 1uL of the dye, and will be good for 10 samples)  
    - Prepare slides at 5 min, 15 min, 30 min, 60 min, 2hr, 4 hr and 24 hr.  
    - Take image on SP8 at Em/Ex 480/560-610 (R) and 480/510-560 (G). Use the settings that allowed for the 30 min sample to be just below saturation.  
    - Analyze the image by quantifying total fluorescence in both channels for \> 20 cells and calculate both the distribution of R and G as well as R/G over time.  
  - Optimizing cell number and dye concentration  
    - Prepare 100 μl 200 uM FUN-1 in GH (2 μl of the stock)  
    - Prepare serial twofold dilutions of the above dye to yield 100 μl of 100, 50, 25, 12.5, 6.3, 3.1 and 1.6 μm FUN 1 dye solutions


#### FUN1 first staining results (2022-12-12)
_treatment_
- 2h of mock, heat-killed, 10M H2O2 or 100 mM H2O2
- stained for 30m, imaged by SP8, Ex 485 nm; Em 530 nm for green and 620 nm for red

_replot Hanxi data_
See ELN entry on 2026-04-03. Image pasted below for reference
![[20260403-E041-FUN1-staining-result-20251212-data.png]]
- ~50% of the 0.1 M H2O2-treated *C. glabrata* appear to be dead. This is higher than PI-stained?  
- Next, go through Hanxi’s and my PI-stained H2O2 treated cells and compare

### CFU method discrepancy

> [!summary]
> - Hanxi calculated CFU-based survival as the ratio between the peroxide-treated sample and the ==mock-treated== sample, which experienced the same amount of time (2h) in the SC media.
> - This changes the meaning of the CFU-based estimate: rather than survival, it measures the fraction of realized growth potential, since the denominator estimate the population size that the sample could have achieved if it didn't experience peroxide stress.
> - It also makes the CFU-based estimate not directly comparable to the PI+% metric, since the latter quantifies the percent of dead cells in the population and should be compared with the ratio of post-peroxide CFU vs pre-treatment CFU (# of live cells after and before the treatment)
> - In two experiments where I tracked both the pre-treatment CFU and post-mock-treatment CFU, I found that in 2h incubated in SC, the population grew by 2-3 fold, consistent with a ~70 min doubling time of the _C. glabrata_ strain in SC media.
> - When presenting our main results, I think it is best to transform the CFU based estimate by multiplying them by a fixed value, e.g., 2.67, to account for the fact that the denominator in that estimate is from the mock sample and not from the pre-treatment value. This will make the values more comparable.
> 	- in the text and materials and methods section, I can explain how this transformation works and why it is needed.
> 	- I can include the data below to support the choice of the value
> 	- Even after accounting for the 2h growth in SC, the adjusted CFU based survival would still be a lot lower than the PI+% based estimate (~50% vs 90%)

_Background_
- After talking with Jinye and Hanxi, I realized they measured survival by dividing CFU post treatment to the CFU of the mock sample after the 2h incubation.

_Results_
#### 2026-01-04
- CFU was measured before the treatment (O1, O2) and after (A, B, C)
- 'C' is for the mock treatment, i.e., cells were incubated in SC for the same 2h duration as the peroxide-treated samples (1 M for A and 0.1 M for B)
- we can see that after 2h, the mock sample multiplied by approximately 3 fold

| ID  | Treatment   | Dilution | Plate (mL) | CFU\_raw | CFU\_calc | Survival |
| :-- | :---------- | -------- | ---------- | -------- | --------- | -------- |
| O1a | Pre         | 1E-04    | 0.1        | 205      | 2.05E+07  |          |
| O1b | Pre         | 1E-04    | 0.01       | 22       | 2.20E+07  |          |
| O2a | Pre         | 1E-04    | 0.1        | 218      | 2.18E+07  |          |
| O2b | Pre         | 1E-04    | 0.01       | 25       | 2.50E+07  |          |
| A1  | 1M H2O2     | 1E+00    | 0.5        | 0        | 0.00E+00  | 0.00     |
| A2  | 1M H2O2     | 1E+00    | 0.5        | 0        | 0.00E+00  |          |
| A3  | 1M H2O2     | 1E+00    | 0.5        | 0        | 0.00E+00  |          |
| B1b | 100 mM H2O2 | 1E-04    | 0.1        | 136      | 1.36E+07  | 0.61     |
| B2b | 100 mM H2O2 | 1E-04    | 0.1        | 143      | 1.43E+07  | 0.64     |
| B3b | 100 mM H2O2 | 1E-04    | 0.1        | 141      | 1.41E+07  | 0.63     |
| C1  | Mock        | 1E-04    | 0.01       | 61       | 6.10E+07  | ==2.87== |
| C2  | Mock        | 1E-04    | 0.01       | 75       | 7.50E+07  | ==3.21== |

#### 2026-01-23
- I repeated the experiment above. This time, I got roughly 2-3 fold increase.

| ID  | Treatment      | Dilution | Plate (mL) | CFU_raw | CFU_calc | Survival | S'    |
| :-- | :------------- | -------- | ---------- | ------- | -------- | -------- | ----- |
| O1a | Pre            | 1E+04    | 0.1        | 166     | 1.7E+7   |          |       |
| O2a | Pre            | 1E+04    | 0.1        | 183     | 1.8E+7   |          |       |
| O3a | Pre            | 1E+04    | 0.1        | 202     | 2.0E+7   |          |       |
| B1  | 0.1 M          | 2E+02    | 0.01       | 227     | 4.5E+6   | 0.25     | 0.107 |
| B2  | 0.1 M          | 2E+02    | 0.01       | 328     | 6.6E+6   | 0.36     | 0.154 |
| B3  | 0.1 M          | 2E+02    | 0.01       | 271     | 5.4E+6   | 0.30     | 0.128 |
| A1  | 1 M            | 1E+00    | 0.25       | 0       | 0.0E+0   | 0.00     | 0     |
| A2  | 1 M            | 1E+00    | 0.25       | 532     | 2.1E+3   | 0.00     | 0     |
| M1  | Mock           | 1E+04    | 0.04       | 145     | 3.6E+7   | ==1.97== |       |
| M2  | Mock           | 1E+04    | 0.04       | 0       | 0.0E+0   | 0.00     |       |
| M3  | Mock           | 1E+04    | 0.04       | 195     | 4.9E+7   | ==2.65== |       |
| P1  | 0.1 M \+ 4h SC | 2E+02    | 0.01       | 77      | 1.5E+6   | 0.08     | 0.036 |
| P2  | 0.1 M \+ 4h SC | 2E+02    | 0.01       | 163     | 3.3E+6   | 0.18     | 0.077 |
| P3  | 0.1 M \+ 4h SC | 2E+02    | 0.01       | 145     | 2.9E+6   | 0.16     | 0.068 |

### PI time course
_Goal_
- Test the "secondary necrosis" hypothesis proposed in (Rego et al. 2022, PMID: 35796799)

_Summary table_

| Date       | Time | H2O2   | %PI+  | 1-%PI+ | CFU   |
| ---------- | ---- | ------ | ----- | ------ | ----- |
| 2025-09-03 | 0h   | 1 M    | 0.973 | 0.027  | 6E-6  |
| 2025-09-03 | 0h   | 0.1 M  | 0.069 | 0.931  | 0.48  |
| 2026-01-12 | 0h   | 1 M    | 0.990 | 0.010  | 0     |
| 2026-01-12 | 0h   | 0.12 M | 0.218 | 0.782  | 0.096 |
| 2026-01-12 | 24h  | 1 M    | 1     | 0      | 0     |
| 2026-01-12 | 24h  | 0.12 M | 0.094 | 0.906  | 0.096 |

#### 2025-09-03
- at 0 min (before treatment) and immediately after the treatment, I plated cells for CFU (note that this is different from the mock CFU Hanxi used)
- Survival after 2h is estimated to be 
	- <1E-5 for 1 M H2O2
	- **48%** for 0.1 M H2O2
- Didn't see much increase in %PI+ over time (immediately after treatment vs 15h and 48h later)

#### 2026-01-12
- mock, 1 M and 0.12 M
- did 0h and 24h %PI+ quantification; CFU only at 0h
- CFU based survival: 0.096 for 0.12 M and 0 for 1 M
- 1-%PI+ (live) 
	- **0h after the treatment**: 0.782 for 0.12 M and 0.01 for 1 M
	- **24h after the treatment**: 0.906 for 0.12 M and 0 for 1 M
	- There is an ==increase== in % live by PI over 24h, likely due to a small % of cells that survive and recover from the oxidative damage and start to reproduce
	- in summary, this experiment didn't provide evidence for secondary necrosis after the initial oxidative stress treatment.
- PI-stain microscopy
	- image quality not desirable - BF has high background.
	- 1 M treated are nearly all PI+
	  ![[20260112-1M-H2O2-Cg-PI-stain-A2-3-20x-cropped.png]]
	- 



# 2025-11-13, CERT and lab meeting feedback
- [ ] Continue revising the ms📅 2025-11-27
- [ ] Do the kinetic PI staining assay, recovery in media instead of saline 🛫 2025-12-19
- Try FUN-1 (lab)
- If using ROS reporter, try DHEA instead of or in addition to DCHF-DA, which is widely criticized. other methods include antibodies against oxidatively damaged proteins and nucleic acids
- Miles
	- Using acridine orange and PI followed by automated cell fluorescence counting is standard in mammalian culture. make sure to mention that in the intro and cover letter and point out the lack of standardized methods, despite the potential, in microbial genetics.
- Sarit and Yikong Rong
	- editor is the third reviewer and he agrees with the more critical reviewer. the short review could be from a junior researcher, and since it is not substantiated, it may carry less weight.
	- since the editor has spoken, even though Sarit and Yikong both think this would be a fine paper for G3, it is better to submit to one of the journals Aaron suggested
	- in the cover letter, highlight 
		1. cautionary tale about not misinterpreting a low PI+ % for inviable / dead
		2. "Punch-up" the significance of the finding of the intermediate population (provide support for that with the kinetic assay and FUN-1 stain)
		3. include the ASR result as a "sexy" application.

Yikang follow-up email
> Bin: 
> I actually like your story, in particular that you showed the intermediate population. Personally, I feel that the editor was not doing a good job. This would have been a good fit for G3. May I suggest that you change the focus to the finding of those cells instead of a new method, with a title like “Alternative viability assay reveals a novel “intermediate” cell population in the response to xxx stress”. Just a thought. Good luck with the paper.
> Best, Yikang
# 2025-10-28, restart revision
- Pitch
	- SYTO 9/PI as a complementary assay to CFU - measures plasma membrane integrity immediately after stress or at a delayed time point, rapid and high throughput, but requires access to a flow cytometer and knowledge of using it.
	- 
# 2025-08-15, experimental planning
*Questions*
* Why such a large discrepancy between PI+% and CFU for the 100 mM H2O2 treated?  
* Does H2O2 interfere with PI staining?  
* Why use 100 mM H2O2? Not physiological?  
* Application of the method?

*Results*
- 1 M H2O2 kills all cells after 1 hour (possibly upon contact) and make them PI+  
- 100 mM H2O2 for 1 hour leaves \~50% of *C. glabrata* cells viable and very few (\<1%?) are PI+  
  - I tried saving a 1.5 hr 100 mM H2O2 treated culture (treatment stopped and cells resuspended in 0.85% saline at 4C) o/n, then stained with PI. I didn’t see obvious increases in PI+ cell fractions. Didn’t quantify.  
- Viability is actually equivalent to being alive. So, it’s not wrong to call LIVE/DEAD assays “viability assay”  
- My current hypothesis is that a large number of cells irreversibly enter a non proliferative state but are not dead. They are PI- but do not contribute to CFU.

*Plan*
1. Obtain publishable microscopy data under 1M, 100 mM and 0 mM treated *C. glabrata*  
   2. Repeat the PI only stain. Goal is to test out the PI \+ BF scan independently. Test the Large Image function.  
   3. Then, test SYTO 9 \+ PI, acquiring both with FRET and independent excitation settings.  
4. Repeat the time course after stopping treatment.  
   5. Apply 2 hours of H2O2 as Hanxi did in the paper.  
   6. Initially test 2, 4, and 16 hours.  
7. Stain with FUN-1 and DCFH-DA (see [DCFH-DA - measure ROS](https://docs.google.com/document/u/0/d/1lFgv7RxPLbm4g58T1zHQOrZXYoyF52ylLYAPsr9y-8c/edit) and [d040523-LM-JY-ROS-staining](https://docs.google.com/presentation/u/0/d/1XZnbq5cwkQMBtsNk0HayUfsmrMNExi7pg3efldeBYdk/edit)  
8. For paper revision, we may not need all these data.  
9. Application: ASR?
# 2025-07-16, discussion with Hanxi, Jinye
_Questions_
- overall novelty of the method is limited
	- our goal is not to proposed a new method, et surtout not claiming that it will replace CFU
- similar or better methods exist in mammalian system
- multiparametric analysis benefits unclear
- hydrogen peroxide concentration used not physiologically relevant
- "intermediate" population due to impaired dye uptake
- including catalase deficient mutant
	- for what purpose?

_Notes_
> [!question] 
> How can we prove that the "intermediate" population represents cells that are oxidatively damaged?

- Our hypothesis to explain this population is that as cells become increasingly damaged by hydrogen peroxide, they accumulate more SYTO 9 dye -- prior literature has shown this in bacterial species -- and thus exhibit enhanced green as well as red fluorescence. The red fluorescence should not be misinterpreted as the cell being PI stained, because we clearly showed that at the end of the 2 hour treatment at 100 mM hydrogen peroxide, _C. glabrata_ cells are not yet permeable to PI. Instead, the enhanced red fluorescence is by SYTO 9, which emits into the red spectral range.
- The challenge is whether and how we can prove the above hypothesis by showing that the intermediate population cells are indeed more oxidatively damaged.
	- Use oxonol ([[Mechanism of Oxonol as a probe for plasma membrane potential]]) as an orthogonal method to assess membrane potential as a proxy for the integrity and health of the plasma membrane


# 2025-07-15, GENETICS rejection, rebuttal?
- the overall novelty of the method is limited, as similar or more advanced viability assays are already well established in mammalian systems
	- we systematically reviewed the literature and revealed that, while viability dyes were used, there is a lack of standardized protocols both in their application and in data analysis.
	- we aimed at our methods at microbial species, especially for yeasts, which our literature review revealed a lack of quantitative survival assay methods. if, as the reviewer stated, similar or more advanced viability assays exist for mammalian systems, they don't necessarily apply to the use cases we aim at. moreover, since the reviewer didn't give specifics, it is difficult for us to provide an actual rebuttal.
- Although quantitative methods are valuable, CFU assays remain useful because they are simple, low cost, easy to perform, and CFUs can be easily counted
	- we don't dispute the usefulness of CFU. in fact, we emphasized that the method we describe is not meant to be a replacement for CFU, but a useful alternative that, depending on the goal of an experiment, can be used either in place or in addition to CFU to increase the throughput, reduce the time to result, or provide complementary information (distinguish various sublethal doses for which CFU has poor resolutions for).
	- many of the reviewers' criticism can be summarized as defending the utility of CFU ("standard assays"). we don't dispute the usefulness of CFU at all. rather, our study is motivated by our observation that while dye-based methods have advantages in common applications, a lack of systematic characterization limits their adoption and makes their results difficult to compare across studies. this is the problem our study aims to address.
- Nor does it offer new biological insights that would enhance the overall impact or utility of the study.
	- the goal and value of our current study lies in our comprehensive test and optimization of a dye based survival assay. we believe this will enable broader application of the methods, which will lead to novel biological insights. that being said, we discovered in this study that the staining pattern is far from the simple live/dead populations as illustrated in the manual. not only did this more accurately depict the likely outcomes of the assay and hence help potential users interpret the results, it also reveals a new phenomenon not described about this assay, that is, the damaged cells form a different subpopulation on the multiparametric density plot than either live or dead cells. (this also addressed the reviewer's criticism that the multiparametric nature of the flow cytometry assay doesn't demonstrate a clear benefit over CFU).
- "Dead-like", "intermediate" population
	- the reviewer confused the two phenomena, and also confused the doses at which each is observed.
	- the "dead-like" population was observed in _mock treated_ samples, where we don't expect any dead cells. we later found that this observation is tied to the buffer used for staining. switching from deionized water to 0.85% saline buffer mostly got rid of those events, suggesting that they are a staining artifact (CFU results confirmed that buffer choices don't affect cell viability).
	- the reviewer criticized the use of the "non-physiological dose" of hydrogen peroxide. is it?  for _C. glabrata_ and _S. cerevisiae_ as a "dead cell control" so that we can confidently identify the dead cells in the flow cytometry results. In our initial experiments, we used heat-killed cells instead and indeed they show indistinguishable patterns from the lethal dose of hydrogen peroxide treated ones.
- "Including catalase-deficient strains may enhance the interpretability of the assay."
	- how? regardless, this would be easily doable.
- 
# 2025-05-22, PLOS Genetics rejection
## journal decision
> [!quote] PGENETICS-D-25-00524  
> An Optimized FungaLight LIVE/DEAD Assay Quantifies Post-Stress and Antifungal-Treatment Survival in Diverse Yeasts Using Flow Cytometry  
> PLOS Genetics  
>   
> Dear Dr. He,  
>   
> Thank you for submitting your manuscript to PLOS Genetics. As with all papers, your manuscript was reviewed by members of the editorial board. Based on our assessment, we have decided that the work does not meet our criteria for publication and will therefore be rejected.   
>   
> We are sorry that we cannot be more positive on this occasion. We very much appreciate your wish to present your work in one of PLOS's Open Access publications. Thank you for your support, and we hope that you will consider PLOS Genetics for other submissions in the future.  
>   
> Yours sincerely,
> 
> Audrey P. Gasch  
> Guest Editor  
> PLOS Genetics
> 
> Geraldine Butler  
> Section Editor  
> PLOS Genetics
> 
> Aimée Dudley  
> Editor-in-Chief  
> PLOS Genetics
> 
> Anne Goriely  
> Editor-in-Chief  
> PLOS Genetics
> 
>   
> **Additional Editor Comments (if provided):**  
>   
> ==Although you have done a thorough investigation to optimize protocols, the manuscript optimizes conditions for a published live/dead kit that is already used for both S. cerevisiae and C. albicans studies. Therefore, the manuscript is not enough of an advance on methods to meet the broad scope of the journal.==

## Notes
- The editor emphasizes the fact that the kit is already "published" and already in use in _S. cerevisiae_ and _C. albicans_, hence the lack of advance in methods.
- In response, I think we should remove "FungaLight" from the title and de-emphasize it in the manuscript.
	- FungaLight is just a repackaged BacLight. Calling it "published" is a bit ambiguous. BacLight was originally designed by Molecular Probes. Later it was shown by academic labs (Zhang and Fang 2004) that this dye combo is also applicable in yeast species.
	- Neither the company (based on the details in the manual) nor other academic labs systematically studied and optimized this assay for yeasts
	- Its use in the literature is largely restricted to qualitative imaging analysis to visually show the amount of live or dead cells. This makes sense for biofilm studies but there is a missed opportunity for high-throughput survival quantification using this reagent coupled with flow cytometry. Such applications are incredibly rare. The few studies that attempted it provided little method and analysis details, making it difficult for future studies to build on them and to compare their results.
- Our novelty:
	- systematically characterized and optimized the SYTO 9 and PI co-staining assay for quantifying survival in planktonic yeast culture.
	- showed for the first time that the staining pattern reveals more nuanced information about the population survival states: in addition to live/dead, the staining pattern identifies a transitional "damaged" population, therefore providing more information not accessible by other methods like CFU.
	- tested the assay across diverse yeast species and against different stressors.
- Literature survey
	- I compiled results from two sources: google scholar citations of the (Zhang and Fang 2004) (collected by Hanxi) and a ChatGPT deep research answer to the question (and answers below)
	- Based on a review of the results there, I found most studies only use FungaLight as a qualitative assay to visually demonstrate the effect of some drug on cell survival, often applied to biofilms.
	- Only two attempted to quantify percent survival by flow cytometry, but with scant method details and no systematic comparison and optimization.


### ChatGPT questions and answers
> [!question]
> can you do a comprehensive literature search to identify all research articles that uses the FungaLight LIVE/DEAD staining kit in yeast research. These include articles that directly cite the FungaLight papers (PMID: 10395466 and 15269525) or mention FungaLight in their paper. Please also extract the following information from the identified papers and generate a table like this:
> | organism(s) | dye applied (both PI and SYTO9 or PI alone) | quantification method (microscopy or flow cytometry) | whether the study listed specific staining and quantification parameters | how results were analyzed (if flow cytometry, did the study report % live or other parameters | did the study compare the FungaLight result to CFU | reference, with author-year and PMID |

> [!answer]
> Great. I will conduct a comprehensive literature search for all research articles from 1999 to present that used the FungaLight LIVE/DEAD staining kit in yeast studies. This includes studies that cite the original FungaLight papers (PMID: 10395466 and 15269525) or mention FungaLight directly.


#### FungaLight LIVE/DEAD Kit Usage in Yeast Studies (1999–2025)

| Organism(s)                                                                        | Dye applied                   | Quantification method            | Staining/quant. params provided         | Results analysis                     | CFU comparison                 | Reference                       |
| ---------------------------------------------------------------------------------- | ----------------------------- | -------------------------------- | --------------------------------------- | ------------------------------------ | ------------------------------ | ------------------------------- |
| _Saccharomyces cerevisiae_                                                         | SYTO9 + PI                    | CLSM/epifluorescence & flow      | Yes (15–20 min at RT)                   | % viability (by CLSM/flow vs actual) | Yes (compared to plate counts) | Zhang 2004 (PMID:15269525)      |
| _S. cerevisiae_ (xylose-fermenting strain)                                         | SYTO9 + PI                    | Flow cytometry                   | Yes (stain after 4 h treatment)         | % permeabilized (stained) vs intact  | No                             | Duarte 2017 (PMID:29329531)     |
| _Candida albicans_, _C. parapsilosis_, _C. glabrata_, _C. tropicalis_, _C. krusei_ | SYTO9 + PI                    | Confocal microscopy              | –                                       | Imaging (qualitative live/dead)      | No (used XTT viability)        | Roscetto 2018 (PMID:30514888)   |
| _C. albicans_ (planktonic/hyphae)                                                  | SYTO9 + PI                    | Epifluorescence microscopy       | –                                       | Imaging (qualitative)                | Yes (plating viability)        | Ryan 2014 (PMID:24752272)       |
| _C. albicans_ (biofilm)                                                            | SYTO9 + PI                    | Confocal microscopy              | Yes (500 μL stain, 30 min)              | % live/dead by image analysis        | No                             | Xie 2022 (PMID:35937692)        |
| _S. cerevisiae_ (MATa/α knockout strains)                                          | SYTO9 + PI                    | Flow cytometry (BD LSR Fortessa) | Yes (cells to OD600=0.4, stain per kit) | Fraction dead/damaged cells          | No                             | Ponomarova 2017 (PMID:28964698) |
| _C. auris_ (and _C. glabrata_, _C. albicans_)                                      | SYTO9 + PI                    | Fluorescence microscopy          | –                                       | % live by image (area)               | No (XTT used)                  | Biswas 2023 (PMID:37439683)     |
| _Cryptococcus neoformans_                                                          | SYTO9 + PI                    | Confocal microscopy              | Yes (1 µL each dye, 20 min)             | Imaging (qualitative)                | No                             | Li 2022 (PMID:36466672)         |
| _C. neoformans_                                                                    | SYTO9 + PI                    | Confocal microscopy              | Yes (15 min)                            | Imaging (qualitative)                | No                             | Chen 2021 (PMID:34690992)       |
| _C. albicans_                                                                      | SYTO9 + PI (plus SYTOX Green) | (Flow cytometry)*                | –                                       | % permeabilized cells                | No                             | Zhou 2023 (PMID:37162345)       |

*Some studies also added SYTOX Green to assess membrane permeability.

**Sources:** Each entry is drawn from the cited literature (see references). For example, Zhang et al. 2004 used the BacLight kit (SYTO9/PI) on _S. cerevisiae_, with CLSM and flow quantification (15–20 min stain; viability within ~1–2% of CFU counts). Duarte et al. 2017 stained xylose-fermenting _S. cerevisiae_ with FungaLight and analyzed % permeabilized by flow. Roscetto et al. 2018 and Ryan et al. 2014 used the FungaLight kit on various _Candida_ spp. for CLSM/fluorescence imaging. Xie et al. 2022 stained _C. albicans_ biofilms (500 µL, 30 min) and quantified live/dead by confocal image analysis. Ponomarova et al. 2017 applied FungaLight to _S. cerevisiae_ strains for flow cytometry (% dead cells). Biswas et al. 2023 stained _C. auris_, _C. glabrata_ and _C. albicans_ biofilms with FungaLight and quantified % live cells by imaging. Li et al. 2022 and Chen et al. 2021 used FungaLight staining of _C. neoformans_ with CLSM. Zhou et al. 2023 (AAC) combined FungaLight with SYTOX Green to measure _C. albicans_ membrane damage (flow analysis of % permeabilized cells) (PMID:37162345).
# 2025-03-03, ms discussion, journal

## JoVE solicitation
> Dear Bin,
> 
> Thank you very much for your reply, and for your interest in the special collection of the JoVE journal titled [Unraveling Adaptive Mechanisms in Stress Responses: Advances in Microbial and Eukaryotic Systems](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2F61a210af.streaklinks.com%2FCU5c2DDtbcJx9BW0UQ4PORAd%2Fhttp%253A%252F%252Femail.jove.com%252Fls%252Fclick%253Fupn%253Du001.N-2FtrjboqyLiMzzkrO20KQrGv84Hr58hI9Lz5wwd6XZ59yBDbjlfsIWSRfXnFBRVkVMBkqrbmfeDw7f9PNU8fMZXNm02jkg6-2FwX0JcdOL2-2BCgJZD1ZSq8morpIuI3SpvoJzI0rdTppUhEYs9Qg5yM6TW0m6eYX9ELe-2BT68YSzV1kg55pyXLWL5kqOTe9WEOT1jqeFBVKIQpzWoq0iHFd5FA-3D-3DSWg4_YnRWFWGq-2BNgLYiFkaXEocvWiVkUU4eqqNE7DJBtCftWN7gE3-2Bqp-2BJ9QUpIE-2Fowytti2lWGAmPOsYRkEnBdrKqPFqDzrw5mpH0a1Hz5aHlGjnFyWfn1u4SYv2llW2JfnlelBTnQOSUFgsbhY-2BfWCfoMIAjls5ayNETko6IiA6-2BhTFw2EGQrsourUW88z0teedcnnnvmBHQs-2BiFxwcj0nryG2JuFBy4PK4-2FwZGwzUJb4eYjRMElA-2FFa2R-2BRvrysfzV78QKmM6Bhn9V9qSZ7BzvA9ASWz6qQoa3t72BXnHJnrI-2F3I3C7OTVMYUUzt6s2-2BswUeaU8631tTbxQmcX3Fcs1DLtr0u1gdmy75ezVWnrO-2FuoSaj0d-2F6ICKfy9Sin97mfDDE5HGI3LBjfXYvzSq1q3rJNte83JjJtKx2Txij8m2Fl-2BnwpRoRRhsRveB7ZCn1SFfPL5Gqupw5i3zy9AZ12N4BSHnob3SfGg0A4HYpTbPNFl-2F1nwMvsVQMo9tf-2FUlG9awhHiNNnuqCABHYyRwmSogAhg-2Ba1CYexMaoDqU-2FIhQ3-2F9wxrmT51BX5MBwgEyRxL-2FYLMQgESrWyIL2xhEXbJz03capoqf2qIT6o-2BUHH3syFHonWbbi3XaL51TQZjgIQMN4TyyCym7J0e-2Fx858Aqhmkrn0fKRSxzI-2FMUJEq2CLG11D-2BV3HgUDl3Y0O8IX1fSmTAFnNOh1N-2Bd8hC1MKgkwwEWsAdj8X4UE49jxZGuKerqL-2FbHip-2Faw3XLIiH-2FbXWyNBENtKtnj-2BvhWz4GkJ7zS395u1tjyVdwvXhe1nWOSS9BlL1IzpS-2B9Ljp8T3sUObn7QEBqseOu2E2pNWFhKSRG5nuJRN7s-2Bcu-2BKPueuXDPsMP-2FI0IWaJvGQYRShfY65T5TyvRsG-2Bka6XNMYylP7JLPM4-2BqWY0rmRhlzYwGk91pDkE1wsvXNgbCtz0cg-2FpxAlfWBfIe3P-2BPCzAzGnu2D6tnqCw70ejG4HFpk5qFfjPjvDYvPV18hwPKXQLpYTGeMvlD&data=05%7C02%7Cbin-he%40uiowa.edu%7C34f66fd9519b41d9a33a08dd55871b89%7C1bc445959aba4fc3b8ec7b94a5586fdc%7C1%7C0%7C638760760987991582%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=n2%2BnkCfPREYb%2FhNmc6pv9lueLl0%2B0sl4b9vGJ7EdmQI%3D&reserved=0 "Original URL: https://61a210af.streaklinks.com/CU5c2DDtbcJx9BW0UQ4PORAd/http%3A%2F%2Femail.jove.com%2Fls%2Fclick%3Fupn%3Du001.N-2FtrjboqyLiMzzkrO20KQrGv84Hr58hI9Lz5wwd6XZ59yBDbjlfsIWSRfXnFBRVkVMBkqrbmfeDw7f9PNU8fMZXNm02jkg6-2FwX0JcdOL2-2BCgJZD1ZSq8morpIuI3SpvoJzI0rdTppUhEYs9Qg5yM6TW0m6eYX9ELe-2BT68YSzV1kg55pyXLWL5kqOTe9WEOT1jqeFBVKIQpzWoq0iHFd5FA-3D-3DSWg4_YnRWFWGq-2BNgLYiFkaXEocvWiVkUU4eqqNE7DJBtCftWN7gE3-2Bqp-2BJ9QUpIE-2Fowytti2lWGAmPOsYRkEnBdrKqPFqDzrw5mpH0a1Hz5aHlGjnFyWfn1u4SYv2llW2JfnlelBTnQOSUFgsbhY-2BfWCfoMIAjls5ayNETko6IiA6-2BhTFw2EGQrsourUW88z0teedcnnnvmBHQs-2BiFxwcj0nryG2JuFBy4PK4-2FwZGwzUJb4eYjRMElA-2FFa2R-2BRvrysfzV78QKmM6Bhn9V9qSZ7BzvA9ASWz6qQoa3t72BXnHJnrI-2F3I3C7OTVMYUUzt6s2-2BswUeaU8631tTbxQmcX3Fcs1DLtr0u1gdmy75ezVWnrO-2FuoSaj0d-2F6ICKfy9Sin97mfDDE5HGI3LBjfXYvzSq1q3rJNte83JjJtKx2Txij8m2Fl-2BnwpRoRRhsRveB7ZCn1SFfPL5Gqupw5i3zy9AZ12N4BSHnob3SfGg0A4HYpTbPNFl-2F1nwMvsVQMo9tf-2FUlG9awhHiNNnuqCABHYyRwmSogAhg-2Ba1CYexMaoDqU-2FIhQ3-2F9wxrmT51BX5MBwgEyRxL-2FYLMQgESrWyIL2xhEXbJz03capoqf2qIT6o-2BUHH3syFHonWbbi3XaL51TQZjgIQMN4TyyCym7J0e-2Fx858Aqhmkrn0fKRSxzI-2FMUJEq2CLG11D-2BV3HgUDl3Y0O8IX1fSmTAFnNOh1N-2Bd8hC1MKgkwwEWsAdj8X4UE49jxZGuKerqL-2FbHip-2Faw3XLIiH-2FbXWyNBENtKtnj-2BvhWz4GkJ7zS395u1tjyVdwvXhe1nWOSS9BlL1IzpS-2B9Ljp8T3sUObn7QEBqseOu2E2pNWFhKSRG5nuJRN7s-2Bcu-2BKPueuXDPsMP-2FI0IWaJvGQYRShfY65T5TyvRsG-2Bka6XNMYylP7JLPM4-2BqWY0rmRhlzYwGk91pDkE1wsvXNgbCtz0cg-2FpxAlfWBfIe3P-2BPCzAzGnu2D6tnqCw70ejG4HFpk5qFfjPjvDYvPV18hwPKXQLpYTGeMvlD. Click or tap if you trust this link."). It's great to know that you already have a method paper draft ready to be submitted. JoVE would be an excellent platform for showcasing your work!
> 
> I'll provide a quick overview of the publication process in this email for your convenience:
> 
> The first step is just to submit a **short abstract** (100-150 words) briefly describing the method you wish to present in this collection. If accepted, you'll receive an invitation to submit a full-length text manuscript. 
> 
> The manuscript format is concise and **method-focused**. You may present either a novel method or an already published method or a standard technique, or a modification of any standard technique. We do not require novel results, only representative results, showing the effectiveness of the protocol. Moreover, you have the option to use previously published results/figures as long as you cite the source and get copyright permission from the original journal. 
> 
> After you submit the text manuscript, it goes through peer review, and it's published and indexed in PubMed, Scopus, Web of Science, etc., if accepted by peer review. Text articles are usually published within about 2 months of submission.
> 
> After the text article's published, JoVE's team will take care of all the scriptwriting, filming, and video production. We'd send a videographer out to your lab in **Iowa City, IA, USA,** for one day of on-site filming(6-8 hours). Once the video is done, it's associated with the already-published text article and will be released on the website too.
> 
> Since your student Hanxi has graduated, another student/co-author in your paper can demonstrate the protocol on the day of filming on behalf of Hanxi. Alternatively, if possible, Hanxi may visit your lab on the day of filming for protocol demonstration. As another option, if Hanxi is currently working in a different laboratory where the protocol demonstration is feasible, we can carry out the filming there too, if that location is within our videographer network. If you prefer this option, please let me know the location of the lab and I can check if we have a JoVE videographer in that location.
> 
> Please refer to a few of the published JoVE articles **[here](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2F61a210af.streaklinks.com%2FCU5c2DDkpHBUGYOJXQ2NHtG1%2Fhttps%253A%252F%252Fapp.jove.com%252Ft%252F58617%252Fa-rat-methyl-seq-platform-to-identify-epigenetic-changes-associated&data=05%7C02%7Cbin-he%40uiowa.edu%7C34f66fd9519b41d9a33a08dd55871b89%7C1bc445959aba4fc3b8ec7b94a5586fdc%7C1%7C0%7C638760760988012056%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=AJ0F8r2i1oVKh%2BBoAsMgEfWUNDiX4jnKbcZ67tN7hQw%3D&reserved=0 "Original URL: https://61a210af.streaklinks.com/CU5c2DDkpHBUGYOJXQ2NHtG1/https%3A%2F%2Fapp.jove.com%2Ft%2F58617%2Fa-rat-methyl-seq-platform-to-identify-epigenetic-changes-associated. Click or tap if you trust this link.")** and [**here**](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2F61a210af.streaklinks.com%2FCU5c2DDNjVtOUX_V8AErkIYD%2Fhttps%253A%252F%252Fapp.jove.com%252Ft%252F62639%252Frapid-vivo-fixation-isolation-translational-complexes-from-eukaryotic&data=05%7C02%7Cbin-he%40uiowa.edu%7C34f66fd9519b41d9a33a08dd55871b89%7C1bc445959aba4fc3b8ec7b94a5586fdc%7C1%7C0%7C638760760988026174%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=OyDxzQC4nTprC%2FhzvXo1cx1yDomOfIzDBegTnpqo0to%3D&reserved=0 "Original URL: https://61a210af.streaklinks.com/CU5c2DDNjVtOUX_V8AErkIYD/https%3A%2F%2Fapp.jove.com%2Ft%2F62639%2Frapid-vivo-fixation-isolation-translational-complexes-from-eukaryotic. Click or tap if you trust this link."), which will help you understand the format of our video articles.
> 
> There is a publication fee to offset the video production/publication costs; it's **2,400 USD for a standard-access article and 4,200 USD for an open-access article**. This is a flat fee including all the publication and video production costs. Regardless of access type, you'd receive your own copy of the high-quality video that you can **share freely** on your website and use for **presentations, conferences, teaching and training**.  Additional details of the publication and video production process, including fees, can also be found in the [**Authors**](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2F61a210af.streaklinks.com%2FCU5c2DTq6kdxiTJPCw8e3HO9%2Fhttps%253A%252F%252Fwww.jove.com%252Fauthors%252Fpublication&data=05%7C02%7Cbin-he%40uiowa.edu%7C34f66fd9519b41d9a33a08dd55871b89%7C1bc445959aba4fc3b8ec7b94a5586fdc%7C1%7C0%7C638760760988040451%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=zQAebruW8gpY5dzBzWrs7FPXniO6YbVueuao%2Fk0%2B02Q%3D&reserved=0 "Original URL: https://61a210af.streaklinks.com/CU5c2DTq6kdxiTJPCw8e3HO9/https%3A%2F%2Fwww.jove.com%2Fauthors%2Fpublication. Click or tap if you trust this link.") section of the JoVE website. 
> 
> By publishing in this collection, you'll be able to join many researchers who have already seen the benefits of publishing a video article in JoVE, including enhanced visibility, collaborations, and citations!😊  
> 
> Would it be possible to submit your short abstract by **7th March 2025**? Please submit the abstract here: [https://app.jove.com/methods-collections/submit-an-abstract?collection_id=3630](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Fapp.jove.com%2Fmethods-collections%2Fsubmit-an-abstract%3Fcollection_id%3D3630&data=05%7C02%7Cbin-he%40uiowa.edu%7C34f66fd9519b41d9a33a08dd55871b89%7C1bc445959aba4fc3b8ec7b94a5586fdc%7C1%7C0%7C638760760988056303%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=PAo%2BLb%2B9lycxqBEM78HohDyZeZGaMHNs%2BWYNZNs5l2A%3D&reserved=0 "Original URL: https://app.jove.com/methods-collections/submit-an-abstract?collection_id=3630. Click or tap if you trust this link.")
> 
> Thank you for your time and consideration and I look forward to hearing from you soon.
> 
> Best regards,   
> Sourik
# 2024-07-09, journal choice
- Microbiology
	- has transformative agreement with UI
	- publish method type papers
	- 3000 words
- International Journal of Molecular Sciences
	- special issue [link](https://www.mdpi.com/journal/ijms/special_issues/E48I4PCJEC) 
- Journal of Fungi
- mSphere from ASM
	- Matt Anderson and Craig Ellemeier are both senior editors for the journal. Can contact if interested.

## From previous notes (PHO 2023.02.24)

| Journal                                                                                                | Publisher       | Example                                                                            | Comment                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------ | --------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| [Current Protocols in Microbiology](https://currentprotocols.onlinelibrary.wiley.com/journal/19348533) | Wiley           | https://doi.org/10.1002/cpz1.593                                                   | Non open-access. Our university doesn’t subscribe to it                                                                                     |
| FEMS Yeast Research                                                                                    | Oxford Academic | https://doi.org/10.1093/femsyr/foad002                                             | Scope: “New methods and protocols of wide relevance to the yeast community.”                                                                |
| [Bio Protocols](https://bio-protocol.org/)                                                             | Online          |                                                                                    | Their model is for the AEs to identify methods from papers published in other journals and invite authors to submit a more detailed version |
| [Molecular Microbiology](https://onlinelibrary.wiley.com/)                                             | Wiley           | Can’t find, maybe this article type is newly added and none has been published yet |                                                                                                                                             |
# 2024-06-04, editing Hanxi thesis Ch4
## Results, logic
1. Expected vs observed