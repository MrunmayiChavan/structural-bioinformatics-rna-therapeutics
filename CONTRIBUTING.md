# Contributing Guidelines

Contributions to `structural-bioinformatics-rna-therapeutics` are welcome across RNA structure adapters, ASO design validation, conservation metrics, structural trajectory interfaces, unit tests, and documentation.

## Mandatory Scientific & Confidentiality Rules

1. **Zero Confidential Data:** Never submit unpublished sequences, target intervals, ASO candidates, binding energies, or institutional project materials. Use public accessions or clearly labelled synthetic sequences only.
2. **Scientific Precision:** Separate sequence-derived calculations, thermodynamic predictions, structural observations, and experimental validation via [`EvidenceCategory`](src/rna_therapeutics/utils/metadata.py).
3. **Code Quality:** Follow PEP 8 (`ruff`, line length <= 100), provide type hints, docstrings, `logging`, input validation, and offline `pytest` unit tests using synthetic fixtures.
4. **Safe Subprocess Adapters:** Invoke external binaries only via explicit argument lists (`subprocess.run([...], shell=False)`), never string-interpolated shell commands.
