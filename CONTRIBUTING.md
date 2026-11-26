# Contributing to RepoRadar

Thanks for considering a contribution.

## Before you start
- Check existing issues to avoid duplicate work.
- For a large change, open an issue first to discuss the approach.
- Keep changes focused and explain the problem they solve.

## Development setup

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e .
python -m unittest discover -s tests -v
```

On Windows PowerShell, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

## Pull requests
- Describe what changed and why.
- Add or update tests for changed behaviour.
- Update documentation when commands or output change.
- Do not include secrets, private repository data, or personal access tokens.

By submitting a contribution, you agree that it may be distributed under this project's MIT license.
