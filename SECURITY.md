# Security and Confidentiality Policy

## Data Confidentiality
This repository must never contain unpublished viral sequences, proprietary ASO designs, confidential institutional datasets, private server addresses, API keys, or credentials.

## Safe Subprocess & File Handling
- All external tool adapters (`RNAfold`, `RNAplfold`, `IntaRNA`, `RNAcofold`, `BLASTn`, `MAFFT`) execute exclusively via explicit argument lists (`shell=False`) and validate binary availability before invocation.
- No automatic network downloads or arbitrary code execution occur on module import.
- All file paths use `pathlib.Path` with explicit input existence and schema validation.
