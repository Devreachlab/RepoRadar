# RepoRadar

**A lightweight command-line tool for checking GitHub repository health and discoverability.**

RepoRadar scans a local project folder and reports practical improvements that can make a repository easier to understand, use, maintain, and contribute to.

> **Status:** Early MVP. Checks are rule-based. RepoRadar does not use AI, send data to a server, or make claims about actual traffic, ranking, or growth.

## Why RepoRadar?

A useful project can be difficult to adopt when its purpose is unclear, setup steps are missing, or contribution and security guidance are hard to find. RepoRadar checks for common repository essentials and gives maintainers a clear starting point.

## Current checks

- README exists and has useful length
- README includes common sections such as installation, usage, and contribution guidance
- LICENSE, CONTRIBUTING, CODE_OF_CONDUCT, and SECURITY files exist
- A GitHub Actions workflow exists
- A tests directory exists

These checks are signals, not a complete quality assessment. A high score does not guarantee security, code quality, popularity, or discoverability.

## Requirements

- Python 3.10 or newer
- No third-party Python dependencies

## Installation

## Usage

Clone the repository:

```bash
git clone https://github.com/Devreachlab/RepoRadar.git
cd RepoRadar
```

Run RepoRadar against a project directory:

```bash
python -m reporadar /path/to/your/project
```

Run it against the current directory:

```bash
python -m reporadar .
```

Export a JSON report:

```bash
python -m reporadar . --format json --output reporadar-report.json
```

## Example output

```text
RepoRadar report
Target: ./my-project
Score: 70/100

[PASS] README.md exists
[PASS] README has a useful length
[WARN] README is missing a usage section
[PASS] LICENSE file exists
[WARN] CONTRIBUTING.md is missing
...
```

The exact score depends on the files and README content in the target project.

## What RepoRadar does not do

- It does not submit repositories to search engines or directories.
- It does not measure GitHub impressions, visits, stars, or conversions.
- It does not guarantee more users or contributors.
- It does not upload scanned files or repository contents.
- It does not currently use an AI model.

## Roadmap

- [x] Local repository checks
- [x] Human-readable report
- [x] JSON export
- [ ] Configurable checks and scoring
- [ ] GitHub API integration with explicit user authorization
- [ ] Optional AI-generated recommendations, clearly separated from measured facts
- [ ] HTML report

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Please include tests for new checks.

## Security

Please read [SECURITY.md](SECURITY.md) to report a security issue.

## License

RepoRadar is released under the MIT License. See [LICENSE](LICENSE).

## Maintainer

Built and maintained by [DevReach Lab](https://github.com/Devreachlab).
