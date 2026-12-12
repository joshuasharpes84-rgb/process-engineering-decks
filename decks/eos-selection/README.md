# Equilibria Approach Selection

Decision workflow for selecting a thermodynamic property method -- Classical (gamma-phi), EOS (phi-phi), or Hybrid -- gated on liquid-phase count, electrolyte presence, liquid-phase ideality (UNIFAC), and pressure vs ~10 bar. Validated against 11 real petrochemical process families from the Meyers Handbook.

- **View in browser:** https://jsharpes-portfolio.netlify.app/slides/eos-selection/
- **Download the .pptx (0 MB):** https://github.com/joshuasharpes84-rgb/process-engineering-decks/releases/download/decks-v1/Equilibria-Approach-Selection.pptx
- **Author:** Joshua Sharpes, EIT (https://jsharpes-portfolio.netlify.app)
- **Slides:** 12

## How to use this file
This is the slide-by-slide text of the deck, extracted so you (or your AI assistant) can search it, quote it, or ask questions about it without opening a large PowerPoint file. Figures, charts and equations drawn as images are not captured here; open the viewer or the .pptx for those. Narrated decks play their audio in PowerPoint Slide Show mode.

## Slide outline

### Slide 1: Equilibria Approach Selection
- Joshua Sharpes

### Slide 2: Sources
- Properties of Gases and Liquids – Poling
- Don’t Gamble With Physical Properties for Simulations – Eric Carlson
- Molecular Thermodynamics of Fluid-Phase Equilibria – Prausnitz, Lichtenthaler & de Azevedo
- Chemical Thermodynamics for Process Simulation – Gmehling, Kolbe, Kleiber & Rarey
- E-PPR78 group-contribution kij – Jaubert & Mutelet (2004)

### Slide 3: Scope
- Model chemical production process unit operations containing vapor and liquid phases
  - Operating conditions limited from cryogenic to supercritical
- Solutions contain multiple components w/ variety of molecular integrations. Therefore, for simplicity:
  - Pseudo-component modeling is deferred to EOS selection – need raw components of mixture for approach selection
  - Neglect Solids

### Slide 4: Background: Equilibria Approaches
- Two approaches exist: Classical (Gamma-Phi) and EOS (phi-phi)
  - Classical Approach utilizes activity coefficients to model highly non-ideal liquids while comparing vapor phases to ideal gases through departure functions:
    - Best for:
      - Non-ideal liquid solutions: electrolytes, polar fluids, azeotropes
      - Low Pressure Vapors
  - EOS Approach uses selected equation that assumes vapor, liquid phases are a function of system properties
    - This presentation covers this approach
    - The equation selection is based on fluid properties, but iteration within the EOS does not directly account for changes in fluid properties
    - Best for:
      - Pseudo-Ideal Liquids
      - High Pressure Vapors
  - In rare cases, methods from both will needed w/ Hybrid Approach
    - highly non-ideal liquid (Classical) AND high pressure vapor (EOS)

### Slide 5: Approach Selection Considerations
- Liquid Phases [L]:
  - Two liquids means two compositions; E, I and P are judged on each liquid, not the feed average
- Electrolytes [E]:
  - Electrolytes always require a Classical Approach; Ionic bonds are the strongest
- Liquid Phase Ideality [I]:
  - Impactful bonds such as H-Bonding, Charge Transfer , and Lewis Acid/Base all lead to γ deviation
    - More ideal favors EOS, Less ideal favors Classical/Hybrid
- Pressure [P]:
  - Only Classical approach is pressure-sensitive; EOS covers all pressure ranges

### Slide 6: Approach Selection Workflow
- Eliminate non-applicable substances:
  - Pseudocomponents  Relegate to Chao-Seader / Grayson-Streed / Braun K-10 packages  (outside of this workflow
  - Solids
- Establish Liquid Phase Count:
  - Literature / plant data if available; otherwise stability screen (Dortmund UNIFAC / E-PPR78)
  - Carry each liquid phase through E, I and P
- Evaluate Electrolytes (each liquid):
  - Qualitative: Solute/Solvent Pairing Identification
  - Quantitative (PubChem): Dielectric Constants, Donor Numbers, pKa values
- Evaluate Liquid Non-ideality (each liquid)
  - Run UNIFAC to evaluate Polarity, H-bonding, and MW-size mismatching
  - Charge Transfer Complexation: qualitative (PubChem), quantitative (Kamleft-taft)
  - Lewis/Acid Base Pairing: qualitative (HSAB), quantitative (DN, AN)
- Evaluate Pressure (>10 bar)

### Slide 7: Approach Selection: Liquid Phases [L]
- Count liquid phases before E?, I? and P?: a feed average describes neither liquid of a two-liquid stream
- Literature / plant data (user override, takes precedence):
  - Known service (free-water knockout, 3-phase separator, decanter), mutual-solubility or LLE tie-line data
- Data-derived screen (substitute when literature is unavailable):
  - Water + hydrocarbons: two liquids likely (Carlson); vapor-bearing feeds are flashed first to isolate the liquid*
  - Stability (tangent-plane) test, then L-L flash: Dortmund UNIFAC for liquids*; E-PPR78 Peng-Robinson for light-gas / cryogenic liquids
  - Checked vs ThermoML tie-lines: 87/89 two-liquid points (8 binaries), TEG/aromatics 13/13, H₂S/CH₄ 10/10
  - Missing groups or parameters return Unknown, never a default
- Result is an initial guess (one / two+ / Unknown):
  - Each liquid goes through E?, I? and P?; the most demanding phase sets one approach per stream*
  - Phase count feeds Carlson's LL? node; an override that disagrees with the screen is flagged
- *Engineering assumption (not sourced)

> Speaker notes: Sources
Carlson, E.C., "Don't Gamble With Physical Properties for Simulations," CEP 92(10), 1996: p. 40 (water/hydrocarbon mixtures "often will form two liquid phases"; Free-Water option); p. 41 ("If your process involves two liquid phases (VLLE), be sure to specify three-phase calculations"; "check that your property methods do not falsely predict two liquid phases"); p. 43 (regressions fail when the phase count is set wrong). Carlson has no phase-count node in Fig. 1; LL? sits downstream in Fig. 2. This L step is an upstream addition to this workflow.
Prausnitz, Lichtenthaler & de Azevedo, Molecular Thermodynamics of Fluid-Phase Equilibria, 3rd ed.: §6.12, pp. 272-279 (unstable/metastable liquids from the curvature of ΔG_mix); p. 724 (multiphase calculations rest on stability theory for multicomponent systems; cites Michelsen 1980/1981).
Gmehling, Kolbe, Kleiber & Rarey, Chemical Thermodynamics for Process Simulation, 2nd ed.: modified UNIFAC (Dortmund).
Jaubert & Mutelet, Fluid Phase Equilib. 224 (2004) 285, DOI 10.1016/j.fluid.2004.06.059; Privat, Mutelet & Jaubert, Ind. Eng. Chem. Res. 47 (2008): E-PPR78 group-contribution kij.
Validation data: NIST ThermoML LLE tie-lines (water/MIBK, MEK, phenol, o-xylene; ACN/hexane, ACN/C16; DMF/2-methylpentane; methanol/hexane); TEG/benzene and TEG/toluene DOI 10.1021/je050485c; H2S/CH4 186-203 K. Dortmund UNIFAC 87/89 two-liquid hits vs UNIFAC-LLE 86/89 and original UNIFAC 81/89; on TEG/aromatics Dortmund 13/13 vs <=4/13 for the others. E-PPR78 PR 10/10 on H2S/CH4 vs 0/10 with kij = 0. No N2 LLE data were found (NRU screen is low confidence).
Engineering assumptions (not sourced): Dortmund UNIFAC as the screen model; vapor flash before the liquid stability test; most demanding liquid governs one approach per stream; E-PPR78 group pairs with no published parameters return Unknown (the library would otherwise default them to zero).
Implementation: thermo 0.6.0 Michelsen stability test (FlashVL.stability_test_Michelsen, flash_TP_stability_test LL=True) and FlashVLN for VLLE.

### Slide 8: Approach Selection: Electrolytes [E]
- Qualitative Screen:
  - Identifies components as acids, bases, and salts through PubChem
    - Obtains CAS number, molecular structure, and SMILES structure
    - Runs returned name against known chemical family list
    - Identifies end-group pka values
- Quantitate Analysis:
  - DN-Veto + pka:
    - pKa and dielectric constants pulled for components
    - Thresholds for significant dielectric constants are modified by Gutmann donor number (DN) and bulky ion presence
    - Thresholds are vetoed if they are mischaracterized in the context of the solution (a solvent misclassified as solute, visa versa)
- Per Liquid Phase [L]:
  - Run on each liquid's composition, not the feed average; any electrolytic phase sets the stream approach (engineering assumption, not sourced)
- Entire workflow: Electrolyte Identification - Screening Methodology.pdf

### Slide 9: Approach Selection: Liquid Phase Ideality [I]
- Molecular interactions worth consideration:
  - Polarity: evaluate quantitively w/ UNIFAC (Dortmund)*
  - H-Bonding: evaluate quantitively w/ UNIFAC (Dortmund)*
  - Charge Transfer Complexation :
    - evaluate qualitatively w/ end-group identification (PUBCHEM from Electrolytes but w/ SMARTS pattern)
    - then proceed to quantification w/ Kamlet-Taft
  - Lewis Acid/Base Pairing:
    - evaluate qualitatively w/ Hard-Soft Acid Base Theory (HSAB),
    - then proceed to quantification w/ Gutmann Donor Number (DN) & Acceptor Number (AN)
  - MW Size-Mismatch: evaluate quantitatively w/ UNIFAC (Dortmund) **
- Solution can have different bonds and thus competing gamma results:
  - Likewise results should be additive (deviation in the same direction)
  - Competing results should prompt gamma evaluation through entire operating composition range
- Bonds not considered:
  - Metallic: Liquid-metal is outside this scope
  - Covalent: covalent is
  - Dispersion Forces
- Per liquid phase [L]: assess each liquid separately; the most non-ideal phase governs (engineering assumption, not sourced)
- *Reactive Groups w/ no UNIFAC Data (e.g. HCl, Cl2): use KT + DN/AN. Can get preliminary UNIFAC estimates by removing inert species
- ** Reactive Groups w/ no UNIFAC Data: Flory-Huggins Molar Volume Ratios

### Slide 10: Approach Selection: Pressure [P]
- Low Pressure (<10 bar) systems assume ideal vapor  Classical Approach is best since no vapor consideration
- High Pressure (>10 bar) systems cannot assume ideal vapor  Hybrid approach required
- Pressure is common to all liquid phases; P? follows the per-phase E? and I? results

### Slide 11: Approach Selection: Established Workflow

> Speaker notes: Diagram: L? added ahead of Carlson-based E?/I?/P? (2026-11-05). Phase-count basis and sources: see the "Approach Selection: Liquid Phases [L]" slide notes. Carlson CEP 92(10) 1996 pp. 40-41: specify three-phase calculations when two liquids exist and check that the property method does not falsely predict two liquids.

### Slide 12: (no text)
