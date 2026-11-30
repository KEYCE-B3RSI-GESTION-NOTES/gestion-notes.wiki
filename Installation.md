# Installation

Prérequis : Python 3.10 ou plus récent, et Git.

```bash
git clone git@github.com:KEYCE-B3RSI-GESTION-NOTES/gestion-notes.git
cd gestion-notes
git config core.hooksPath .githooks
```

## Windows (Git Bash)

```bash
python -m venv .venv
source .venv/Scripts/activate
pip install -e ".[dev]"
```

## Windows (PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
```

## Linux et macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

## Vérifier l'installation

```bash
pytest
ruff check .
python -m gestion_notes donnees/exemple.csv
```

## Problèmes fréquents

- `Permission denied (publickey)` au `git clone` : la clé SSH n'est pas ajoutée à votre compte GitHub (Settings, SSH and GPG keys).
- Un hook ne s'exécute pas sous Windows : vérifiez que `.gitattributes` est présent et que `core.hooksPath` vaut `.githooks`.
