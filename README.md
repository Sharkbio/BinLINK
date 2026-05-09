# BinLINK

This folder is a cleaned GitHub-ready copy of the original `BinLINK` source tree.

## What was cleaned

- removed `__pycache__` and `*.pyc`
- removed compiled artifacts such as `*.o`
- removed archive artifacts such as `*.zip`
- removed FragGeneScan example outputs
- kept the original source layout and runtime config

## Entry Point

```bash
python binlink.py --config configuration.yaml
```

This project is intended to run on a Linux server. The current `configuration.yaml` still contains server-specific paths and should be adjusted before reuse on another machine.

## External Dependencies

This source tree references external tools or resources that are not included in the current folder and may need to be supplied separately on the target server:

- `checkm2`
- `hmmsearch` (HMMER)
- `prodigal`
- Perl runtime for `run_FragGeneScan.pl`
- `save_models/` and the `matching` executable expected under `linking_path`

## Environment

I did not find a dedicated conda environment YAML file inside this directory tree. A conservative template is included as `environment.example.yml`, inferred from the source imports and external commands. If you already have the original server environment YAML, replace this example with your original file before publishing.
