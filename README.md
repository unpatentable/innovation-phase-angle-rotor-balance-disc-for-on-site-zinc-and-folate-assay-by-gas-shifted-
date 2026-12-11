# Phase-Angle Rotor Balance Disc for On-Site Zinc and Folate Assay by Gas-Shifted Imbalance

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Biosensors & Bioelectronics](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=biosensors-bioelectronics)

---

### Why We Invented This Technology
Docket: open problem #12696 from the problem list (no invention yet). Multi sibling 2/3.

### The Innovation
## Abstract
A sealed spinning disc converts a binding assay into rotor imbalance and reads it as a tone. Four closed cells receive the same food extract; catalytic labels left unbound generate oxygen, which expels liquid into an axisymmetric gutter, removing mass at each cell's angle. One axis carries sample versus analyte-stripped sample; the orthogonal axis carries stripped sample with and without a span spike. A piezo pickup locks onto the spin-frequency tone, and concentration equals span times the tangent of the imbalance phase angle, independent of gain, speed, temperature and turbidity. Target cost is about US$1 per disc (estimate), with an optics-free reader verifiable with a check weight. Nothing here has been built or tested.

## Background & Prior Work
Fortified-flour zinc is verified by AAS/ICP and folic acid by microbiological or HPLC methods. Field options are thin: a dithizone spot test for zinc is qualitative only, a folate lateral-flow device using aptamers is still in development, and the Nu3Px paper/phone platform is validated mainly for iron. An enzyme protein-binding assay for folic acid in cereals exists in laboratory format.

Gas-generating assays are established. The volumetric bar-chart chip (Song et al., 2014) and pressure-meter immunoassays convert catalase or platinum-nanoparticle labels into oxygen, read as ink distance or static pressure. Centrifugal sedimentation immunoassays (Schaff and Sommer, 2011, from recall) separate bound from free label on a disc but read optically. Centrifuge patents (US5800331A, US7055368B2) measure imbalance only for safety or rotor identification. None uses imbalance as the analytical signal.

## Competitive Landscape & Strategic Edge
Photometer kits (BioAnalyt iCheck family), paper/phone colorimetry and lateral flow all depend on optics. Flour extracts are turbid and coloured, and each chemistry needs its own optical calibration. Centrifugal-microfluidic developers treat imbalance as a defect to be designed out. Gas-assay developers read one scalar per channel, statically. The blind spot is that a rotor is a vector balance: a single mechanical sensor resolves two orthogonal differential measurements, so calibration can ride in every run as a phase angle. The second blind spot is metrological. An imbalance reader is verified with a milligram check weight, which national weights-and-measures offices already handle. An optical reader needs optical standards they lack.

## Core Concept
**Principle and its limit.** Strict gyro-acoustic coupling (Coriolis splitting of degenerate ring modes, the Bryan effect) cannot meet the target in a US$1 plastic part. Resolving a split needs Δm > M/Q, about 10 mg for a 1 g ring at Q≈100, whereas the assay moves 0.05–3 mg. The design therefore uses the nearest workable form: the whirl of an unbalanced rotor, transduced into a structure-borne tone at spin frequency whose amplitude and phase encode the size and angular position of a chemically created imbalance. Two inversions follow: imbalance becomes the readout, and the test measures deviation from a calibrator carried in the same matrix.

**Disc.** A 60 mm sealed polystyrene or PMMA disc (about 4 g) has a keyed hub and four identical units at 0°, 90°, 180° and 270°. Each unit has:
- a loading chamber (25 µL) with a pellet pocket at its outer tip and a side outlet through a capillary burst valve opening at about 60–70 Hz;
- a U-channel feeding a closed gas cell from its outer end, trapping about 10 µL of air as an inner headspace;
- a riser from the cell's outer end climbing inward to a weir at r_w≈15 mm, overflowing into an annular gutter.

The cell's free surface sits at r_s≈18–20 mm, in a liquid layer ≤0.6 mm deep radially, with a rough hydrophobic patch to seed bubbles. Liquid in the gutter spreads on an equipotential and contributes no imbalance. Each microlitre of gas formed in a cell drives one microlitre over the weir, so Δu = −ρ·V·r_s along that cell's radius, about 18 mg·mm per µL. All ports are tape-sealed after loading, which stops evaporation and contains blood.

**Chemistry.** One port splits about 120 µL of extract equally into four paths:
- T (0°): untreated sample.
- H (180°): sample passed through an analyte-scavenging frit.
- S (90°): scavenged sample passing over a dried span spike at the regulatory target.
- Z (270°): scavenged sample only.

The scavenger is immobilised folate-binding protein (or dextran-coated charcoal) for folate, and immobilised apo-carbonic anhydrase for zinc. All four chambers then hold identical dried reagents, as follows.

*Folic acid.* Reagents are 3 µm silica beads carrying folate-binding protein at capacity B (about twice span) and a folate–PEG–platinum-nanoparticle label L (about 5 nm), dried downstream so the sample meets the beads first. With sequential saturation and A ≤ B, unbound label equals (L−B)+A, which is linear in analyte.

*Zinc.* The label is apo-carbonic anhydrase conjugated to a weak peroxide-decomposing catalyst, with aryl-sulfonamide beads. Only zinc-loaded enzyme binds sulfonamide, so unbound label equals L−A.

*Separation and gas.* After 3 min of oscillatory mixing at 15 Hz, 30 s at 40 Hz pellets the beads (Stokes velocity about 0.6 mm/s). Ramping to 80 Hz bursts the valves, moving supernatant onto dried urea–hydrogen peroxide (about 100 mM final) in the gas cells. Unbound label then evolves oxygen for 5 min.

*Label gain.* Gain is chosen so the span yields about 2 µL (about 80 nmol O₂):
- zinc: about 40 pmol per cell, about 7 O₂ s⁻¹ per label;
- flour folate: about 5 pmol, about 55 s⁻¹.

*Extraction.* 10 g composite flour is shaken in 100 mL. For folate the extractant is pH 8.5 bicarbonate–ascorbate. For zinc it is dilute acid to dissolve ZnO, then one drop into a 2 mL neutralising vial (about 1:40, about 2 µM).

**Readout.** A brushless spindle with a once-per-revolution index holds speed at 80 Hz ±0.1%. A piezo bender between motor and base senses F = u·ω² (0.25 mN per mg·mm at 80 Hz). Synchronous demodulation against the index gives the vector u(t). Subtracting the post-burst baseline leaves:
- X = g·(V_T − V_H) = ±g·A_T
- Y = g·(V_S − V_Z) = ±g·A_span

The offset (L−B), endogenous catalase, metal-catalysed peroxide decay, viscosity, temperature and gas compression (20–35 kPa above ambient, equal in all cells) cancel within each pair. The result is c_T = c_span·tan φ, with φ = atan2(X, Y). An on-spec batch reads 45°. The design target is 1 mg·mm resolution (about 55 nL; estimate), giving roughly ±5–10% near span. A check disc with a 10.0 mg mass at 20.0 mm (200 mg·mm) verifies gain and phase.

**Decision layer, borrowed from pairs trading.** Each axis is a hedged spread: the stripped-sample cell is the hedge leg that neutralises matrix "market" moves. A small state-space filter tracks X, Y and a random-walk drift term. A sequential probability-ratio test on tan φ is run against two barriers, the legal minimum and maximum, and stops early when a barrier is crossed. The output is mg/kg plus a feeder correction factor c_spec/c_T.

For multi-analyte discs, cell pairs have staggered burst speeds (60, 70, 80, 90 Hz) and release in tranches, like sliced orders. This time-multiplexing is needed because one vector yields only two independent differentials.

**Surveillance embodiment (higher risk).** The same reader runs a fingerstick-plasma disc:
- folate via binding protein at pH 9.3, with catalase or large-nanoparticle labels (about 0.2 pmol, about 1.4×10³ s⁻¹);
- CRP and AGP sandwich pairs in later tranches, for inflammation-adjusted reporting by regression;
- holotranscobalamin as the B12 marker, in a bound-label variant where supernatant drains to the gutter and peroxide buffer floods the pellet cell.

B12 at about 2 fmol per cell needs about 10⁵ s⁻¹ per label, near catalase's limit. The realistic expectation is a deficient/replete classification.

## Physics & Logical Feasibility
Mass balance: 2 µL of oxygen displaces 2 mg from r≈18 mm, about 36 mg·mm, against the 1 mg·mm target. Peroxide supply (2 µmol per cell) exceeds consumption about tenfold, preserving linearity. At 80 Hz and r=20 mm the field is about 500 g. The Bond number in 0.5 mm channels is about 18, so centrifugal head dominates capillary pinning at the weir. Bubbles migrate inward to the headspace. With a pre-existing headspace, Henry partitioning (dimensionless O₂ solubility about 0.03) places over 95% of evolved oxygen in the gas phase at equilibrium. Diffusion across ≤0.6 mm takes about a minute, and the lag is common to both cells of a pair. Free 5 nm labels sediment at about 0.1 µm/s, which is negligible. Assumptions:
- chamber-to-chamber reagent deposition within a few percent;
- stable bearing-synchronous vibration over 5 min;
- binder affinities in the stoichiometric regime.

Phase-only quantitation is exact only for linear response; outside A ≤ B the reader flags saturation.

## Implementation Readiness & Key Constraints
All elements are existing practice: burst valves, pneumatic trapping, dried conjugates, platinum-nanoparticle labels, spindle motors and piezo pickups. A 24-month estimate:
- Months 0–6: machined discs; imbalance-reader noise floor measured with micro-dispensed liquid steps; gas-cell kinetics.
- Months 6–12: folate and zinc chemistries; apo-enzyme conjugate preparation under zinc-clean conditions; dry-down stability at 40 °C.
- Months 12–18: injection-moulded discs; flour comparison against ICP and microbiological/HPLC reference methods across wheat, maize and rice matrices.
- Months 18–24: mill pilots; surveillance-disc feasibility.

Dependencies are folate-binding protein supply (bovine milk source or recombinant), disc-sealing yield and burst-valve tolerance. Estimated development cost is US$8–12M, well under the ceiling.

## Utility & Purpose
A mill technician gets a number in about ten minutes at the gate and an explicit feeder correction the same shift. Inspectors get a screening result in mg/kg with in-run zero and span, so only failing batches go to reference labs. Because the reader has no optics, upkeep reduces to a check-weight verification that existing legal-metrology staff can perform. Health teams can use the same reader for inflammation-annotated folate and B12 status mapping. Beneficiaries are fortification programmes, millers, premix suppliers and populations at risk of neural-tube defects and stunting.

## Potential Applications & Impact
Beyond flour, any binding or enzyme assay that can be expressed as unbound catalytic label fits the disc. Candidates include iodine or iron fortificants, vitamin A in oil after phase transfer, aflatoxin in grain, and water contaminants. The platform decouples detection from sample optics, which matters for milk, blood, soil extracts and sludges.

The broader effect is methodological. Reading chemistry as a vector on a rotor makes ratiometric, matrix-matched calibration a geometric property of the disposable rather than a software or operator task. The in-situ analyte-stripped blank could migrate to optical discs too. If the imbalance noise floor proves as low as estimated, the approach offers nanolitre-scale gas volumetry for enzymology and microbial respiration assays on equally cheap hardware.

## Market/Adoption Feasibility (If Applicable)
All figures are estimates. Disc moulding resembles optical-disc and diagnostic-disc manufacture. At million-unit volumes, moulded part plus seal is about US$0.20–0.30, reagents US$0.20–0.40 (dominated by binding protein) and pouch with desiccant US$0.10, which is consistent with about US$1. Reader bill of materials is about US$20–30 (spindle motor, piezo, microcontroller, battery). Adoption can ride existing fortification QA/QC logs and inspection protocols as a screening tier. The barriers are validation data for regulators, cold-chain-free shelf life and distributor networks. Open publication removes licensing friction for regional manufacturers.

## Risk & Counterarguments
- **Noise floor.** Bearing drift, burst-valve timing scatter or residual liquid creep could exceed 1 mg·mm. Larger gas volumes can compensate at some cost in time.
- **Gas kinetics.** Oxygen supersaturation or erratic nucleation may add lag or noise.
- **Zinc contamination.** Adventitious zinc can pre-load the apo-enzyme label. It cancels between legs but reduces range.
- **Blank mismatch.** Stripping frits may remove matrix components other than analyte.
- **Sampling.** Premix heterogeneity makes sampling error potentially larger than assay error.
- **Performance gap.** An optical disc might simply perform better where extracts are clear.
- **B12.** Sensitivity is marginal.
- **Regulation.** Blood use requires in-vitro-diagnostic approval, and food use needs equivalence studies before enforcement decisions rely on it.

## Open Questions & Future Research Directions
- What imbalance resolution is achievable with commodity spindles, and does a soft supercritical mount beat a rigid force sensor?
- Can speed dithering, which makes the gas pockets "breathe", isolate gas-volume differences from mechanical drift?
- How selective is the apo-carbonic-anhydrase/sulfonamide switch against iron- and copper-fortified matrices?
- Can charcoal replace protein frits without biasing blanks?
- Which catalyst labels give stable, tunable turnover after tropical storage?
- Can a hand-pulled rotor with a phone microphone serve as a zero-electronics variant, given lower g and coast-down?
- For surveillance, which B12 marker and wash scheme reach deficiency cut-offs, and how should inflammation adjustment be validated?

## Novelty Threshold Justification
**Medium Novelty.** Gas-generating labels ([V-Chip](https://pubmed.ncbi.nlm.nih.gov/25044863/); [review](https://pmc.ncbi.nlm.nih.gov/articles/PMC11726966/)), on-disc sedimentation separation and centrifuge imbalance sensing ([US5800331A](https://patents.google.com/patent/US5800331A/en)) each exist. The search found no assay using rotor imbalance as the analytical signal. A balance-weighed displaced-liquid readout may exist; the search neither found nor excluded it. What is new relative to these:
- gas-displaced liquid routed to an axisymmetric gutter, so chemistry writes an imbalance vector;
- orthogonal sample/stripped-sample and span/zero pairs, so concentration is the tangent of a phase angle;
- in-situ analyte-stripped matrix calibrators;
- the zinc-gated apo-enzyme/sulfonamide capture switch with a catalytic label.

## References & Prior Art Checks
- Song et al., Angew. Chem. 2014, platinum nanoparticles with V-Chip: https://pubmed.ncbi.nlm.nih.gov/25044863/
- Overview of gas-generating-reaction-based immunoassays: https://pmc.ncbi.nlm.nih.gov/articles/PMC11726966/
- US5800331A: https://patents.google.com/patent/US5800331A/en
- US7055368B2: https://patents.google.com/patent/US7055368
- Low-cost camera system for centrifugal microfluidics: https://www.sciencedirect.com/science/article/pii/S2468067222000049
- Enzyme protein-binding assay, folic acid in cereals: https://www.sciencedirect.com/science/article/abs/pii/S095671350200018X
- Portable folate assay (in development): https://www.technologynetworks.com/proteomics/product-news/rapid-folate-test-targets-food-fortification-programs-413475
- Nu3Px: https://postharvestinstitute.illinois.edu/developing-low-cost-nutritional-testing-for-fortified-foods/
- From recall, not searched: Schaff and Sommer, Clin. Chem. 2011; Thompson and Fierke, apo-carbonic-anhydrase zinc sensors; Bryan 1890.

**Prior art searched:**
1. "centrifugal microfluidic disc assay readout by rotor imbalance vibration (unbalance signal as detection, accelerometer or microphone)". Used the centrifuge imbalance patents and the camera-imaging paper; no assay-readout hit.
2. "gas-generation bioassay platinum nanoparticle catalase oxygen displaced liquid weight readout electronic balance OR volumetric bar-chart chip OR pressure meter". Used the V-Chip papers and the gas-immunoassay review; no weight-readout hit.
3. "rapid field test zinc folic acid fortified flour quantitative portable low-cost (apo-carbonic anhydrase zinc biosensor OR folate binding protein assay)". Used the aptamer lateral-flow news item, Nu3Px, the enzyme protein-binding assay and the dithizone spot-test mention.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/phase-angle-rotor-balance-disc-for-on-site-zinc-and-folate-assay-by-gas-shifted-imbalance)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-phase-angle-rotor-balance-disc-for-on-site-zinc-and-folate-assay-by-gas-shifted-imbalance)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-phase-angle-rotor-balance-disc-for-on-site-zinc-and-folate-assay-by-gas-shifted-imbalance)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Phase-Angle-Rotor-Balance-Disc-for-On-Site-Zinc-and-Folate-Assay-by-Gas-Shifted-Imbalance.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Phase-Angle-Rotor-Balance-Disc-for-On-Site-Zinc-and-Folate-Assay-by-Ga.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Phase-Angle-Rotor-Balance-Disc-for-On-Site-Zinc-and-Folate-Assay-by-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/kxIiiA-r_pUGqxKP7BPQeZqYGFRC-J69N9ZxLsQNrXs)
- [View Implementation Guide on Arweave](https://arweave.net/0dlsRaCrV5WzXOo4xMcgIldF6Pn43fD2iYKpkF2JI54)

**Suggested Citation:**
> Unpatentable.org (2026). *Phase-Angle Rotor Balance Disc for On-Site Zinc and Folate Assay by Gas-Shifted Imbalance.* Defensive Publication Series.
> https://unpatentable.org/innovation/phase-angle-rotor-balance-disc-for-on-site-zinc-and-folate-assay-by-gas-shifted-imbalance

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Biosensors & Bioelectronics",
  "published": "2026-12-11",
  "arweave_main_tx": "kxIiiA-r_pUGqxKP7BPQeZqYGFRC-J69N9ZxLsQNrXs",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "0dlsRaCrV5WzXOo4xMcgIldF6Pn43fD2iYKpkF2JI54",
  "value_unlocked": "$30B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
