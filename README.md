# Structural Bioinformatics Framework for RNA Structure Analysis and Antisense Oligonucleotide Prioritisation

A modular Python research software package (`rna_therapeutics`), eight CLI workflow stages (`workflows/01`–`08`), six offline demonstration scripts, and eight unit test modules integrating RNA sequence validation, secondary structure folding, local unpaired accessibility, RNA–RNA interaction energetics, evolutionary conservation, antisense oligonucleotide (ASO) chemistry rules, and 3D coordinate / MD trajectory file interfaces.

---

## 1. Project Overview

`structural-bioinformatics-rna-therapeutics` organises computational RNA structural analysis and antisense target screening into seven typed Python subpackages (`utils`, `sequence`, `structure`, `interaction`, `aso`, `structural_analysis`, `reporting`). Pure-Python validation, geometric calculations, Shannon entropy scoring, and output parsing are separated cleanly from optional external CLI adapters (`RNAfold`, `RNAplfold`, `RNAcofold`, `IntaRNA`, `MAFFT`, NCBI `blastn`) invoked with `shell=False`, alongside a six-level internal `EvidenceCategory` provenance model.

---

## 2. Scientific Background and Motivation

Selecting target windows for antisense oligonucleotides (ASOs) across structured viral or cellular RNAs requires balancing competing molecular properties: local single-stranded RNA exposure, thermodynamic duplex stability net of target unfolding penalties, evolutionary sequence conservation across circulating variants, chemistry-mechanism compatibility, and off-target sequence similarity.

In-silico pipelines frequently obscure key methodological boundaries—comparing raw energies across incompatible folding engines, applying unmodified RNA nearest-neighbor parameters without flagging chemically modified backbones (PS, 2'-OMe, MOE, PMO), reporting heavy-atom proximity checks as confirmed hydrogen bonds, or presenting short molecular dynamics (MD) RMSD plateaus as equilibrium convergence. This framework encodes explicit structural, thermodynamic, and provenance guardrails directly in software.

---

## 3. Objectives and Key Capabilities

1. **Sequence Validation and Conservation:** Validate strict 5'->3' strand orientation via Biopython-backed FASTA/MSA loaders (`sequence/`), require opt-in DNA `T -> U` conversion, wrap `MAFFT` alignments, and calculate positional identity (%) and base-2 Shannon entropy (`bits`) under explicit gap policies (`include_in_denominator` vs. `exclude_gaps_from_entropy`).
2. **Secondary Structure and Accessibility:** Parse `RNAfold` MFE/ensemble outputs, check balanced dot-bracket stacks (`validate_dot_bracket`), and validate `RNAplfold` `(W, L, u)` window constraints against sequence length before extracting interval `P(u)` values (`structure/`).
3. **Interaction Energetics Comparability:** Parse `IntaRNA` and `RNAcofold` outputs into normalized `InteractionResult` records and block invalid cross-tool or cross-temperature energy ranking via `IncompatibleEnergyComparisonError` (`interaction/`).
4. **ASO Design, Chemistry Rules and Specificity:** Enumerate antiparallel 5'->3' candidates, enforce backbone chemistry vs. mechanism compatibility (`ChemistryAnnotationError` rejecting `pmo` or `2_o_methyl` paired with `rnase_h_gapmer`), flag sequence motifs (`GGGG`, CpG, homopolymers), evaluate 5' seed and host transcript mismatches, and wrap `blastn-short` searches (`aso/`).
5. **3D Structure, MD Interfaces and Provenance:** Parse PDB/mmCIF coordinates (`parse_pdb_atoms`, lazy `MMCIFParser`), detect ring-plane pi-pi stacking, screen polar heavy-atom N/O pairs labeled `heavy_atom_distance_only`, generate PyMOL `.pml` scripts, summarize GROMACS `.xvg` files and optional `MDTraj` RMSD metrics, and export 20-column TSV candidate reports with SHA-256 JSON provenance bundles (`structural_analysis/`, `reporting/`).

---

## 4. Workflow Architecture

![Eight-Stage Structural Bioinformatics Workflow Architecture](./examples/synthetic/structural_workflow_architecture.svg)

*Eight modular CLI workflow stages (`workflows/01`–`08`) mapped to internal `EvidenceCategory` provenance tags (`Sequence-derived`, `Computational prediction`, `Statistical estimate`, `Structural observation`, `Experimentally validated`, `Not assessed`).*

---

## 5. Methodology and Technical Stack

| Subpackage | Core Libraries & External Adapters | Analytical Responsibilities |
| --- | --- | --- |
| **`sequence/`** | Biopython (`>=1.84`), optional `MAFFT` | 5'->3' RNA QC, MSA loader, positional identity, base-2 Shannon entropy |
| **`structure/`** | ViennaRNA (`RNAfold`, `RNAplfold`) parsers/adapters | Dot-bracket stack checks, MFE vs. ensemble stats, `(W, L, u)` accessibility |
| **`interaction/`** | `IntaRNA`, `RNAcofold` adapters | `E_total = E_hybrid + ED1 + ED2`, cross-engine/temperature comparison guard |
| **`aso/`** | `pydantic`, `pandas`, optional `blastn-short` | Reverse complementation, chemistry-mechanism checks, motif/seed mismatch scan |
| **`structural_analysis/`** | PDB parser, lazy `MMCIFParser`, PyMOL `.pml`, `.xvg`, lazy `mdtraj` | Radius of gyration, SVD base stacking, heavy-atom proximity, RMSD summaries |
| **`reporting/` & `utils/`** | `matplotlib`, `seaborn`, `PyYAML`, `pytest`, `ruff` | 20-column candidate report TSV, profile plots, SHA-256 provenance JSON |

---

## 6. Key Computational and Statistical Features

- **Five-Level Evidence Distinction:** Every calculated attribute is tracked under `Sequence-derived` (deterministic GC%, Shannon entropy, mismatches), `Computational prediction` (`RNAfold`, `RNAplfold`, `IntaRNA`, `.xvg` summaries), `Statistical estimate` (`composite_computational_score` linear prioritization), `Structural observation` (3D centroid distances, stacking, heavy-atom N/O checks), or `Experimentally validated` / `Not assessed`.
- **Thermodynamic Parameter Honesty:** Modified ASO chemistries (`gapmer_2ome_ps`, `moe_gapmer`, `2_o_methyl`, `pmo`, `phosphorothioate`) carry `unmodified_rna_thermodynamics_supported = False`, distinguishing Turner 2004 nearest-neighbor RNA approximations from modified nucleic acid thermodynamics.
- **Geometric Verification Transparency:** `detect_hydrogen_bonds` assigns `verification_mode = "heavy_atom_distance_only"` when explicit hydrogen coordinates and donor-H-acceptor angular checks are absent.

---

## 7. Visualisations and Example Outputs

The visualisations below demonstrate the planned structural, thermodynamic, conservation, and trajectory interface outputs using toy synthetic sequence `SYNTH_RNA_001` (`data/examples/`, [`examples/synthetic/`](./examples/synthetic/README.md)).

### Secondary Structure and Local Target Accessibility
| Two-Hairpin Folding Schematic | Local Unpaired Probability (`RNAplfold`) |
| :---: | :---: |
| ![RNA Secondary Structure](./examples/synthetic/rna_secondary_structure.svg) | ![RNA Accessibility Profile](./examples/synthetic/rna_accessibility_profile.svg) |
| *Conceptual 60-nt two-hairpin dot-bracket model highlighting loop accessibility.* | *Per-base (`l=1`) and 18-mer (`l=18`) unpaired probability curves.* |

### Interaction Energetics and Antiparallel Molecular Duplex
![Interaction Energetics and Molecular Duplex](./examples/synthetic/rna_interaction_energetics.svg)
*Component-level `IntaRNA` free energy decomposition (A) alongside an antiparallel `2'-OMe`/PS-DNA gapmer hybridization schematic (B).*

### ASO Prioritisation and Alignment Conservation
| ASO Candidate Comparison | MSA Identity and Shannon Entropy |
| :---: | :---: |
| ![ASO Candidate Comparison](./examples/synthetic/aso_candidate_comparison.svg) | ![Sequence Conservation Profile](./examples/synthetic/sequence_conservation_profile.svg) |
| *Composite feature comparison (A) and 20-column provenance summary (B).* | *Consensus identity (%) and base-2 Shannon entropy across aligned columns.* |

### 3D Coordinate Checks and Trajectory Interface
![MD XVG Parser and 3D Structure Interface](./examples/synthetic/trajectory_rmsd_visualization.svg)
*Descriptive GROMACS `.xvg` parser summary (`mean = 0.158 nm`, `sd = 0.074 nm`) paired with 3D geometric distance boundaries.*

---

## 8. Repository Structure

```text
structural-bioinformatics-rna-therapeutics/
├── .github/                  # Issue/PR templates and manual workflow_dispatch CI
├── config/                   # default.yaml and analysis_parameters.yaml
├── data/
│   ├── examples/             # Toy synthetic FASTA, _lunp, IntaRNA CSV, PDB, and XVG inputs
│   ├── reference/            # Reference retrieval policies
│   └── templates/            # target_region_template.tsv
├── docs/                     # 14 methodological, provenance, and limitation reference documents
├── examples/
│   ├── example_*.py          # 6 modular Python example scripts
│   └── synthetic/            # Synthetic tables, metadata JSON, and 7 SVG visualisations
├── results/                  # Target directory for local workflow outputs
├── src/rna_therapeutics/     # 7 typed domain subpackages
├── tests/                    # 8 offline pytest unit test modules
├── workflows/                # 8 CLI stages (01_sequence_preparation .. 08_structural_analysis)
├── CITATION.cff
├── environment.yml
├── pyproject.toml
└── requirements.txt
```

---

## 9. Installation and Usage Instructions

Core dependencies install from `pyproject.toml`; optional trajectory (`mdtraj`, `MDAnalysis`) extras install via `[structural]`, and external binaries (`RNAfold`, `RNAplfold`, `IntaRNA`, `MAFFT`, `blastn`, `pymol`) are documented in [`docs/tool_versions.md`](./docs/tool_versions.md):

```bash
# Editable installation with dev test dependencies
pip install -e ".[dev]"

# Run static linting and offline unit tests on toy fixtures
ruff check src workflows examples tests
pytest -v tests/

# Run an individual synthetic example or modular CLI workflow stage
python examples/example_aso_design.py
python workflows/03_accessibility/run_step.py --synthetic-demo
```

---

## 10. Validation, Data Provenance and Scientific Limitations

- **Validation Status:** Package modules (`src/rna_therapeutics/`), 8 CLI workflow stages, 6 example scripts, and 8 offline `pytest` suites are authored and statically inspected; local runtime execution of `pytest`, example scripts, and optional external CLI tools remains pending. See [`docs/data_provenance.md`](./docs/data_provenance.md), [`docs/limitations.md`](./docs/limitations.md), and portfolio [`VALIDATION.md`](../bioinformatics-portfolio/VALIDATION.md).
- **Data Provenance:** All bundled inputs in `data/examples/` and visualisations in `examples/synthetic/` are synthetic placeholder sequences and toy structures containing zero unpublished or proprietary experimental data.
- **Scientific Limitations:** Heavy-atom distance screening (`detect_hydrogen_bonds`) does not perform hydrogen-atom donor-H-acceptor angular verification; parsing `.xvg` files or calling optional `MDTraj` interfaces does not constitute executed molecular dynamics simulations or equilibrium convergence; small host FASTA screens do not establish transcriptome-wide specificity without versioned genome-scale BLASTn runs; and neither `RNAplfold` `P(u)` nor `IntaRNA` energies demonstrate intracellular target engagement or antiviral activity.

---

## 11. References and Licence

- Lorenz R, Bernhart SH, Honer zu Siederdissen C, et al. (2011). *ViennaRNA Package 2.0.* *Algorithms Mol Biol* 6:26 (`DOI: 10.1186/1748-7188-6-26`); Bernhart SH et al. (2006), *Bioinformatics* 22:e357–e362 (`DOI: 10.1093/bioinformatics/btk014`).
- Mann M, Wright PR, Backofen R (2017). *IntaRNA 2.0: enhanced and customizable prediction of RNA-RNA interactions.* *Nucleic Acids Res* 45:W435–W439 (`DOI: 10.1093/nar/gkx279`).
- Cock PJA et al. (2009), *Bioinformatics* 25:1422–1423 (`DOI: 10.1093/bioinformatics/btp163`); McGibbon RT et al. (2015), *Biophys J* 109:1528–1532 (`DOI: 10.1016/j.bpj.2015.08.015`); Shannon CE (1948), *Bell Syst Tech J* 27:379–423 (`DOI: 10.1002/j.1538-7305.1948.tb01338.x`).
- **Citation & Licence:** Author placeholders remain in [`CITATION.cff`](./CITATION.cff) pending release completion. Distributed under the **MIT License** ([`LICENSE`](./LICENSE)).
