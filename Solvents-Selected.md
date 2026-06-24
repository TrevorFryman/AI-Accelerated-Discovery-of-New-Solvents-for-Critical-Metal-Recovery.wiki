**_Need to go back and shorten this list down to 2-3 DESs_**

## 1. 1,10-Phenanthroline + Thymol

**Chemical name:** 1,10-Phenanthroline — dipyrido[3,2-a:2',3'-c]phenazine-free bidentate diimine; paired with Thymol — 5-methyl-2-(propan-2-yl)phenol

**Common names:** 1,10-Phenanthroline (also: o-phenanthroline, phen); Thymol (also: 2-isopropyl-5-methylphenol)

**SMILES:**
- 1,10-Phenanthroline: `c1cnc2c(c1)ccc1cccnc12`
- Thymol: `Cc1ccc(C(C)C)c(O)c1`

| Molar ratio (Phenanthroline:Thymol) | Predicted Tmelt (K) | Screening status |
|---|---|---|
| 0.203 : 0.797 | 283.3 | **PASS_ROOMTEMP** |
| 0.109 : 0.891 | 300.5 | PASS_WARMTEMP |
| 0.492 : 0.508 | 317.6 | PASS_WARMTEMP |
| 0.405 : 0.595 | 321.3 | PASS_WARMTEMP |

**Caveats:** Phenanthroline is a solid heterocycle, not a typical "green," commodity DES building block — it is more expensive and less biodegradable than common HBAs/HBDs, and it has its own toxicity profile that should be assessed before bulk handling. It is not one of the 25 pairs the Greenness model has scored. Treat this as the strongest *binding* candidate, with sustainability/cost trade-offs to be weighed explicitly at the experimental stage.

## 2. 1,10-Phenanthroline + Chlorothymol

**Chemical name:** 1,10-Phenanthroline; paired with Chlorothymol — 4-chloro-5-methyl-2-(propan-2-yl)phenol

**Common names:** 1,10-Phenanthroline; Chlorothymol (a chlorinated thymol derivative, used historically as an antiseptic/preservative)

**SMILES:**
- 1,10-Phenanthroline: `c1cnc2c(c1)ccc1cccnc12`
- Chlorothymol: `Cc1cc(O)c(C(C)C)cc1Cl`

| Molar ratio (Phenanthroline:Chlorothymol) | Predicted Tmelt (K) | Screening status |
|---|---|---|
| 0.502 : 0.498 | 297.2 | PASS_ROOMTEMP (borderline) |
| 0.598 : 0.402 | 302.2 | PASS_WARMTEMP |
| 0.704 : 0.296 | 308.1 | PASS_WARMTEMP |
| 0.209 : 0.791 | 320.8 | PASS_WARMTEMP |
| 0.106 : 0.894 | 328.6 | PASS_WARMTEMP |

**Caveats:** Same cost/greenness/toxicity considerations as candidate #1, plus chlorothymol carries an organochlorine moiety, which is generally a negative for "green chemistry" framing and wastewater-discharge safety — worth weighing against candidate #1 if only one phenanthroline-based system is carried forward.

## 3. Lidocaine + Phenyl Salicylate

**Chemical name:** Lidocaine — 2-(diethylamino)-N-(2,6-dimethylphenyl)acetamide; paired with Phenyl salicylate — phenyl 2-hydroxybenzoate

**Common names:** Lidocaine (also: Xylocaine); Phenyl salicylate (also: Salol)

**SMILES:**
- Lidocaine: `CCN(CC)CC(=O)Nc1c(C)cccc1C`
- Phenyl salicylate: `O=C(Oc1ccccc1)c1ccccc1O`

**Caveats:** The melting-point prediction here carries **higher-than-typical uncertainty (±24.6 K) and a notably low training-set similarity score (0.42)** — meaning this specific mixture sits closer to the edge of (or outside) the melting-point model's reliable domain, and the true Tmelt could plausibly fall outside the room-temperature band. Only one molar ratio was tested, so there's no internal cross-check the way candidates #1/#2 have across multiple ratios. Treat the room-temperature classification as promising but lower-confidence, and prioritize confirming actual Tmelt experimentally before relying on it.

## 4. Menthol + Salicylic Acid

**Chemical name:** Menthol — 5-methyl-2-(propan-2-yl)cyclohexan-1-ol; paired with Salicylic acid — 2-hydroxybenzoic acid

**Common names:** Menthol; Salicylic acid

**SMILES:**
- Menthol: `CC(C)[C@@H]1CC[C@@H](C)C[C@H]1O`
- Salicylic acid: `O=C(O)c1ccccc1O`

**Caveats:** Same low-similarity, high-uncertainty pattern as candidate #3 (similarity 0.49, uncertainty ±23.6 K) — only one ratio tested, near the room/warm boundary, so confirm the actual melting point experimentally before assuming reliable room-temperature operation.

## 5. Lidocaine + Tetracaine

**Chemical name:** Lidocaine — 2-(diethylamino)-N-(2,6-dimethylphenyl)acetamide; paired with Tetracaine — 2-(dimethylamino)ethyl 4-(butylamino)benzoate

**Common names:** Lidocaine; Tetracaine (also: Amethocaine)

**SMILES:**
- Lidocaine: `CCN(CC)CC(=O)Nc1c(C)cccc1C`
- Tetracaine: `CCCCNc1ccc(C(=O)OCCN(C)C)cc1`

**Caveats:** Like #3 and #4, only one ratio was tested and the model's confidence is moderate (uncertainty ±25.4 K, similarity 0.37 — the lowest similarity score in the top 10). This pairing sits furthest outside the melting-point model's comfortable training domain of any top-10 candidate; treat the warm-process classification as a starting hypothesis to verify, not a settled result.

## 6. Menthol + Phenyl Salicylate

**Chemical name:** Menthol — 5-methyl-2-(propan-2-yl)cyclohexan-1-ol; paired with Phenyl salicylate — phenyl 2-hydroxybenzoate

**Common names:** Menthol; Phenyl salicylate (Salol)

**SMILES:**
- Menthol: `CC1CCC(C(C)C)C(O)C1`
- Phenyl salicylate: `O=C(Oc1ccccc1)c1ccccc1O`

**Caveats:** Same caveat pattern as #3–#5: moderate-to-low similarity (0.43) and elevated uncertainty (±24.4 K), single ratio tested. Menthol's near-zero binding contribution means this candidate's metal-removal performance will be almost entirely determined by the phenyl salicylate half — any loss of that component (e.g., through leaching, hydrolysis of the ester) would likely sharply reduce performance.

## 7. Betaine + Malic Acid

**Chemical name:** Betaine — 2-(trimethylazaniumyl)acetate; paired with Malic acid — 2-hydroxybutanedioic acid

**Common names:** Betaine (also: Glycine betaine, Trimethylglycine); Malic acid

**SMILES:**
- Betaine: `C[N+](C)(C)CC(=O)[O-]`
- Malic acid: `O=C(O)CC(O)C(=O)O`

**Caveats:** Like several candidates above, only one ratio was tested, with moderate model confidence (uncertainty ±24.0 K, similarity 0.46). It requires warm-process conditions (no room-temperature ratio identified in the data available), which adds energy cost relative to candidates #3 and #6.

## 8. Lidocaine + Prilocaine

**Chemical name:** Lidocaine — 2-(diethylamino)-N-(2,6-dimethylphenyl)acetamide; paired with Prilocaine — N-(2-methylphenyl)-2-(propylamino)propanamide

**Common names:** Lidocaine; Prilocaine

**SMILES:**
- Lidocaine: `CCN(CC)CC(=O)Nc1c(C)cccc1C`
- Prilocaine: `CCCNC(C)C(=O)Nc1ccccc1C`

**Caveats:** Moderate model confidence (uncertainty ±23.0 K, similarity 0.52), single ratio tested.

## 9. Thymol + Cyclohexanecarboxylic Acid

**Chemical name:** Thymol — 5-methyl-2-(propan-2-yl)phenol; paired with Cyclohexanecarboxylic acid (also known as hexahydrobenzoic acid)

**Common names:** Thymol; Cyclohexanecarboxylic acid

**SMILES:**
- Thymol: `Cc1ccc(C(C)C)c(O)c1`
- Cyclohexanecarboxylic acid: `O=C(O)C1CCCCC1`

**Caveats:** Both components are individually modest binders (neither in the top quartile of the 158-ligand pool); this is a "two moderate binders" pairing rather than a strong single-chelator or dual-strong-chelator design like candidates #1–#5.

## 10. Lidocaine + Camphor

**Chemical name:** Lidocaine — 2-(diethylamino)-N-(2,6-dimethylphenyl)acetamide; paired with Camphor — 1,7,7-trimethylbicyclo[2.2.1]heptan-2-one

**Common names:** Lidocaine; Camphor (DL-camphor / racemic camphor)

**SMILES:**
- Lidocaine: `CCN(CC)CC(=O)Nc1c(C)cccc1C`
- Camphor: `CC12CCC(CC1=O)C2(C)C`

**Caveats:** Both components are modest binders individually (similar profile to candidate #9) — this is a high-melting-point-confidence, moderate-metal-binding candidate, useful as a reliability anchor in the experimental batch even though its binding score is the lowest of the top 10.

## Summary Table

| # | DES | Metal Score (log K₁ sum) | Both components matched? | Best Tmelt (K) | Room or Warm | MP model confidence | Greenness G-score (DES) | Greenness percentile* |
|---|---|---|---|---|---|---|---|---|
| 1 | 1,10-Phenanthroline + Thymol | 11.18 | Yes | 283.3 | Room (at best ratio) | Moderate (sim. 0.83–0.95 across ratios) | 6.87 | 71st |
| 2 | 1,10-Phenanthroline + Chlorothymol | 10.79 | Yes | 297.2 | Room (borderline) | Moderate (sim. 0.85–0.92) | 6.74 | 68th |
| 3 | Lidocaine + Phenyl salicylate | 9.21 | Yes | 291.7 | Room | Low (sim. 0.42) | 6.93 | 72nd |
| 4 | Menthol + Salicylic acid | 8.04 | Yes | 298.0 | Room (borderline) | Low (sim. 0.49) | 6.97 | 73rd |
| 5 | Lidocaine + Tetracaine | 7.50 | Yes | 303.3 | Warm | Low (sim. 0.37) | 6.93 | 71st |
| 6 | Menthol + Phenyl salicylate | 6.31 | Yes | 296.2 | Room | Low (sim. 0.43) | 6.96 | 72nd |
| 7 | Betaine + Malic acid | 5.67 | Yes | 318.4 | Warm | Low (sim. 0.46) | 6.83 | 70th |
| 8 | Lidocaine + Prilocaine | 5.58 | Yes | 290.2 | Room | Low (sim. 0.52) | 7.04 | 73rd |
| 9 | Thymol + Cyclohexanecarboxylic acid | 5.49 | Yes | 276.7 | Room | Good (sim. 0.74) | 6.84 | 70th |
| 10 | Lidocaine + Camphor | 5.42 | Yes | 290.7 | Room | Good (sim. 0.93) | 6.79 | 69th |

\* Percentile against the GSK solvent-greenness training distribution (n=154, mean 6.04, range 3.02–8.76); see `Greenness ML Models\Final Model\results\repository_candidates_greenness.csv`.
