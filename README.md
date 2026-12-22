# DevFlow CLI

**Azure Boards, Azure Repos and Azure Pipelines in a single terminal.**

[![CI](https://github.com/felipeflosii/devflow-cli/actions/workflows/tests.yml/badge.svg)](https://github.com/felipeflosii/devflow-cli/actions/workflows/tests.yml)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB)](https://www.python.org/)
[![Version](https://img.shields.io/badge/release-v1.0.0-008080)](https://github.com/felipeflosii/devflow-cli/releases)
[![MIT License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

DevFlow CLI v1.0.0 brings together task querying and organization, branch/commit/Pull Request automation, Sprints, CI/CD monitoring, and a full-screen interactive dashboard. It is intended for teams using **Azure DevOps Services**, with source code repositories in **Azure Repos**.

> **Note:** GitHub hosts and distributes this tool's source code; DevFlow operates on *Azure Repos* repositories and does not automate PRs for repositories hosted on GitHub. Unofficial community project, not affiliated with Microsoft.

## Highlights of v1.0.0

- **TUI Dashboard** with menu, search, arrow-key navigation, details panel, F5 and shortcuts, built with [`prompt_toolkit`](https://python-prompt-toolkit.readthedocs.io/).
- **`dev update` updater** with a spinner and a bar of **completed steps**: it never shows a fictitious download percentage.
- **Cross-platform installation** with `pipx`: Bash scripts for Linux/macOS and PowerShell for Windows.
- **Automation compatibility**: `dev dashboard --view ... --json` returns structured results, without interaction.
- **Operational safety**: avoids destructive Git commands and does not store Azure DevOps credentials in configuration files.

## Quick install

Prerequisites: **Python 3.10+**, **Git**, **pipx** and an account with access to Azure DevOps. To authenticate, use `az login` (Azure CLI) or a PAT provided through the `ADO_PAT` environment variable.

Recommended installation for any system, after setting up `pipx`:

```bash
pipx install 'git+https://github.com/felipeflosii/devflow-cli.git@v1.0.0'
dev --version
```

On Zorin OS / Ubuntu, if you don't have `pipx` yet:

```bash
sudo apt update
sudo apt install -y git python3 pipx
pipx ensurepath
```

To use the installers with a progress bar, **download and review the file before running it**:

```bash
curl -fsSLo devflow-install.sh https://raw.githubusercontent.com/felipeflosii/devflow-cli/v1.0.0/install.sh
less devflow-install.sh
bash devflow-install.sh
```

On Windows, use `install.ps1` in PowerShell. See the [detailed installation guide](docs/INSTALACAO.md), including PATH, permissions, authentication and troubleshooting.

> The installation links for the `v1.0.0` tag will only work **after** the tag is published on GitHub.

## Initial setup

Inside an **Azure Repos** clone (not the DevFlow GitHub repository clone):

```bash
az login
dev init       # Detects organization, project and repository from origin
dev doctor     # Diagnostics for Git, Azure DevOps and authentication
dev tasks      # Open tasks assigned to you (including those without a date)
```

Alternatively:

```bash
dev init --org MyOrg --project 'My Project' --repo my-api --base main --remote origin
```

Configuration is saved per repository, without tokens. You don't need to run `dev init` again when updating the tool.

## Daily workflow

```bash
dev dashboard          # Full-screen TUI with search and details
dev tasks              # My pending tasks
dev tasks --all        # Open tasks for the whole team + assignee + PBI
dev show 8             # Work Item and chain Epic > Feature > PBI > Task
dev start 8            # Branch feature/8-... linked to the Task
dev save 'Implement validations'  # Commit with AB#8 and push
dev finish             # Creates PR and returns to the base branch; NO merge
dev main --update      # Updates base branch only if fast-forward
```

Commands available for querying the project:

| Area | Commands |
|---|---|
| Work Items | `dev tasks`, `dev pbi`, `dev features`, `dev epics`, `dev workitems`, `dev show ID` |
| Management | `dev new`, `dev assign`, `dev claim`, `dev plan`, `dev sprint` |
| Git and PR | `dev start`, `dev save`, `dev finish`, `dev main`, `dev sync`, `dev prs`, `dev pr ID` |
| CI/CD | `dev pipelines`, `dev builds`, `dev build ID`, `dev runs ID`, `dev run ID ID`, `dev deploys` |
| Productivity | `dev dashboard`, `dev doctor`, `dev status`, `dev current`, `dev update` |

See all arguments with `dev <command> --help`. The [full manual](docs/MANUAL.md) contains examples, limitations and workflows for each command.

## Interactive dashboard

`dev dashboard` launches the new TUI interface when an interactive terminal is available. Use **↑ / ↓** to select, **Tab** and **Shift+Tab** to switch views, **/** to search, **Enter** for details, **F5** to refresh, **S** to start a Task with confirmation, and **Q** to quit. Type `?` to open help. The panel offers eight sections: summary, my Tasks, team, PRs, Sprint, pipelines, builds and CI failures.

For CI runs, pipes, containers without a TTY, or scripts:

```bash
dev dashboard --view summary --json
dev dashboard --view tasks --all --state 'To Do'
dev dashboard --view builds --failed --json
```

## Install / update with progress

```bash
dev update --check       # Only checks the latest stable release on GitHub
dev update               # Asks for confirmation before installing
dev update --tag v1.0.0 --yes  # Installs a specified tag non-interactively
```

During installation, the terminal shows progress across **3 steps** (release identified, package installation, PATH adjustment), plus an activity animation while `pipx` works. **This is not a measurement of bytes downloaded.** The update can be run from any directory, without `dev init`.

## Security and limits

- Never commit `ADO_PAT` or any secret. For access with Azure CLI, use `az login`; `pipx` does not authenticate Git against Azure Repos.
- `dev finish` **opens a PR, but does not merge, approve reviews or close the Task automatically**.
- `dev main --update` performs **fast-forward only**, when possible, and checks for local changes.
- `dev deploys`, `dev builds` and the dashboard only **query** CI/CD information.
- Actions that create or modify Work Items require the correct permissions in the organization.
- The integration test against a real Azure DevOps depends on the user's credentials and permissions; automated tests use mocks.

Read [SECURITY.md](SECURITY.md) for responsible vulnerability disclosure and recommended minimum permissions.

## Project documentation

- [Full command manual](docs/MANUAL.md)
- [Installation and update](docs/INSTALACAO.md)
- [Architecture and technical decisions](docs/ARQUITETURA.md)
- [FAQ and diagnostics](docs/FAQ.md)
- [Official GitHub publication](docs/PUBLICAR_NO_GITHUB.md)
- [Security policy](SECURITY.md)
- [How to contribute](CONTRIBUTING.md)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Support](SUPPORT.md)
- [Change history](CHANGELOG.md)
- [v1.0.0 release notes](RELEASE_NOTES.md)

## Development

```bash
git clone https://github.com/felipeflosii/devflow-cli.git
cd devflow-cli
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
python -m unittest discover -s tests -v
```

In PowerShell, activate the virtualenv with `.venv\Scripts\Activate.ps1`.

**MIT License.** Independently developed; see [LICENSE](LICENSE).
