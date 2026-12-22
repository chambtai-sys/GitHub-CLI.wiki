# Getting Started

## Requirements

- Python 3.10 or newer (CI: 3.10, 3.12, 3.13)
- No third-party dependencies: standard library only
- Optional: a GitHub token in `GITHUB_TOKEN` for authenticated requests and the `inbox` command

## Install from source

```bash
git clone https://github.com/chambtai-sys/GitHub-CLI.git
cd GitHub-CLI
pip install -e .
```

See the repository README for the current command list and examples, and run the CLI with `--help`.

## Authentication

```bash
export GITHUB_TOKEN="your-token"
```

Never commit your token. Without a token, public data still works subject to GitHub API rate limits.

## Run the tests

```bash
python -m unittest discover -s tests -v
```

All 17 tests should pass.

## Credits

Original project by **Jules**. Rescue (Project P.J) by Musei and Q for Perseu.

Back to [[Home]] · [[FAQ]]
