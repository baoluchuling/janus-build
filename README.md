# Janus build

This is the default GitHub Actions entry point for Janus release candidates.

| Target | Workflow |
| --- | --- |
| Windows x64 | [Package Janus Windows](../../actions/workflows/windows-package.yml) |
| Linux x64 server | [Package Janus Linux](../../actions/workflows/linux-package.yml) |
| macOS Apple silicon and Intel | [Package Janus macOS](../../actions/workflows/macos-package.yml) |
| Web assets | [Package Janus Web](../../actions/workflows/web-package.yml) |

Dispatch from `main` with the full private release branch commit as `source_commit`. The authorized Janus checkout also provides `python3.11 -B scripts/dispatch_github_build.py` for all targets or an individual target.

Janus source, candidate packages and build receipts remain in private repositories. GitHub-hosted jobs use temporary workspaces and publish only their status here. Signing and production deployment use the private release process.
