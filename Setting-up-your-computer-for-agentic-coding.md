# Set up your Mac for agentic coding

This guide prepares a Mac to use an AI coding agent with the Community Platform repository. It currently provides a complete setup path for **Codex CLI** and placeholders for **Claude Code** and **Cursor**.

You do not have to use a particular AI vendor to contribute. Whichever tool you choose, you remain responsible for reviewing its changes, protecting secrets, and verifying that the project still works.

> **Check the approved-tools list before you begin.** This page explains how to install Codex, but installation guidance does not override the repository's [AI Use Policy](https://github.com/What-We-Will/community-platform/blob/main/AI_POLICY.md#approved-tools). Confirm that your chosen tool is approved there before using it on a contribution. If it is not listed, obtain approval from a maintainer first; we cannot accept submissions created with unapproved AI tools.

> **Scope:** macOS only for now. Allow about 15 minutes for workstation setup, plus the time needed to set up the project itself.

## Before you start

You will need:

- A Mac with an administrator account
- A terminal application, such as Terminal or iTerm2
- Access to the [Community Platform repository](https://github.com/What-We-Will/community-platform)
- A ChatGPT account if you plan to use Codex with ChatGPT sign-in

This guide does not configure project secrets, connect an agent to production systems, or grant an agent access to GitHub.

## 1. Install Apple's command-line tools

Git and other developer tools depend on Apple's Command Line Tools for Xcode.

Check whether they are already installed:

```bash
xcode-select -p
```

If that prints a directory such as `/Library/Developer/CommandLineTools`, continue. Otherwise, start the installer:

```bash
xcode-select --install
```

After it finishes, verify the installation:

```bash
xcode-select -p
git --version
```

Optionally, check whether Software Update offers a newer Command Line Tools release:

```bash
softwareupdate --list 2>&1 | grep -i "Command Line Tools"
```

If the command prints no matching entries, no compatible Command Line Tools update is currently available. You can also check under **System Settings → General → Software Update**.

## 2. Set up the project toolchain

Community Platform requires Node.js and npm but does not prescribe how you install them. We strongly recommend using a version manager instead of installing a specific Node.js release directly. A version manager makes upgrades and work across projects much easier to manage.

Choose one of these three options:

| Tool | Good choice when |
|---|---|
| [fnm](https://github.com/Schniz/fnm) **(recommended)** | You want a fast, focused Node.js manager with support for common project version files. |
| [nvm](https://github.com/nvm-sh/nvm) | You want the most widely recognized Node.js-specific option and do not mind shell-based configuration. |
| [mise](https://mise.jdx.dev/getting-started.html) | You want one version manager for Node.js and other development tools; Polyglot. |

Follow your chosen tool's official installation instructions, then use it to install a Node.js version supported by the `engines` and `devEngines` fields in the repository's `package.json`. The `packageManager` field identifies the preferred npm release.

For example, with fnm:

If `brew --version` does not work, install Homebrew by following the [official Homebrew installation instructions](https://brew.sh/). Then install fnm:

```bash
brew install fnm
```

Add fnm's environment setup to `~/.zshrc`:

```bash
eval "$(fnm env --use-on-cd --shell zsh)"
```

Open a new terminal, then install and use the latest Node.js long-term support release:

```bash
fnm install --lts
fnm use --lts
```

Verify the active tools:

```bash
node --version
npm --version
command -v node
```

Compare the reported versions with `package.json`. That file is the machine-readable source of truth for the project's Node.js and npm baseline.

> **Why Codex is installed separately:** global npm packages belong to the active Node.js installation when you use a version manager. OpenAI's standalone installer avoids reinstalling Codex for every Node.js version.

## 3. Install Codex CLI

OpenAI recommends its standalone installer for macOS and Linux. Before running any remote installer, you may inspect it:

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | less
```

Press `q` to exit `less`. When ready, use the current command from the [official Codex CLI installation guide](https://developers.openai.com/codex/cli).

As of this page's last verification, the command is:

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

The installer normally stores versioned packages under `~/.codex/packages/standalone/` and exposes the command at `~/.local/bin/codex`. It may update your shell profile so that directory appears on your `PATH`.

Open a new terminal after installation. Alternatively, reload your login-shell profile:

```bash
source ~/.zprofile
```

### Verify which Codex will run

Confirm both the executable path and version, especially if you previously installed Codex through npm, Homebrew, or a desktop application:

```bash
command -v codex
which -a codex
codex --version
```

For a standalone installation, the first command should normally print:

```text
/Users/your-name/.local/bin/codex
```

More than one result from `which -a codex` is not necessarily an error. Your shell runs the first one listed.

### Optional: check what `latest` means

The installer follows OpenAI's `latest` release channel instead of hard-coding a version. Inspect the current channel without installing anything:

```bash
curl -fsSL https://releases.openai.com/codex/channels/latest \
  | python3 -c 'import json, sys; print(json.load(sys.stdin)["tag_name"])'
```

Compare that result with:

```bash
codex --version
```

The release channel can change at any time. Treat OpenAI's documentation and release metadata as authoritative rather than a version copied into this wiki.

## 4. Sign in to Codex

Start Codex:

```bash
codex
```

On first run, choose **Sign in with ChatGPT** or another authentication method available to you. Follow the browser prompts, then return to the terminal. See OpenAI's [authentication documentation](https://developers.openai.com/codex/auth) for current options.

To leave the interactive session, type `/exit` or press <kbd>Ctrl</kbd>+<kbd>C</kbd>.

## 5. Verify Codex inside the project

An installed command is only the first layer of verification. The useful test is whether the agent can inspect the intended repository and use its tools.

Before continuing, make sure you have a local checkout of Community Platform. If you have not cloned it yet, follow the repository's [Getting started instructions](https://github.com/What-We-Will/community-platform#getting-started), then return here.

In the command below, replace `path/to/community-platform` with the location where you cloned the repository—for example, `~/Developer/community-platform`.

Change to the repository root and confirm your location:

```bash
cd path/to/community-platform
git rev-parse --show-toplevel
```

Before starting Codex, check the working tree:

```bash
git status --short
```

Note the output. A clean checkout produces no output, but an existing checkout may already contain changes.

Start Codex there:

```bash
codex
```

Begin with a harmless, read-only request:

```text
Read README.md and summarize the local-development prerequisites. Do not change any files.
```

Confirm that the session shows a real file-reading tool call. An agent saying that it read a file is a claim; the tool-use record is the evidence.

Exit Codex and check the working tree again:

```bash
git status --short
```

The output should match what you saw before the session. No output means Git sees no tracked changes or non-ignored untracked files. This check does not report ignored files.

## 6. Set up Community Platform

Continue with the repository's [Getting started instructions](https://github.com/What-We-Will/community-platform#getting-started). The repository README is authoritative for cloning, dependencies, environment variables, database setup, and running the application.

Always launch your coding agent from the repository root. Project instructions and tool configuration can depend on the current directory.

Before asking an agent to make a change:

- Read and follow the repository's [AI Use Policy](https://github.com/What-We-Will/community-platform/blob/main/AI_POLICY.md). It is the authoritative source and may change.
- Use only an AI tool currently listed as approved.
- Create or switch to a feature or fix branch; do not work directly on `main`.
- Keep secrets, `.env` contents, production credentials, and real user data out of prompts.
- Do not give an agent direct access to GitHub.
- Run Git and GitHub operations yourself rather than asking the agent to perform them.
- Do not ask an agent to independently design or implement member-verification logic.
- Give the agent a narrow goal and an explicit success condition.
- Review the diff yourself and run the relevant tests before committing.
- Disclose material AI assistance in the GitHub contribution record. Follow the repository's attribution rules for commits, and identify AI-generated or substantially AI-shaped content in pull requests, issues, reviews, discussions, and comments.

## Updating Codex

Re-running the standalone installer updates the installation to the current `latest` release:

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

Verify the result:

```bash
command -v codex
codex --version
```

Check the [official Codex CLI guide](https://developers.openai.com/codex/cli) before updating in case the recommended process has changed.

## Troubleshooting

### `codex: command not found`

Open a new terminal. If the command is still unavailable, check whether the standalone binary exists:

```bash
ls -l ~/.local/bin/codex
```

Check whether `~/.local/bin` is on your `PATH`:

```bash
printf '%s\n' "$PATH" | tr ':' '\n'
```

If absent, revisit the installer's output and the official guide before editing shell configuration manually.

### The wrong Codex version runs

List matching commands in `PATH` order, then inspect the first result:

```bash
which -a codex
command -v codex
ls -l "$(command -v codex)"
```

Common competing installations include npm, Homebrew, and binaries bundled with desktop applications. Do not delete one until you know which installation owns it. Uninstall an unwanted copy through its original installer or adjust `PATH` so your preferred installation appears first.

After changing `PATH`, open a new terminal or clear the shell's command cache:

```bash
hash -r
command -v codex
codex --version
```

### Codex works in one folder but not another

Launch Codex from the repository root. Project instructions, permissions, and integrations may be scoped to the directory where the session starts.

```bash
cd path/to/community-platform
codex
```

### A test passed, but you are not sure it ran

Check that the test appears by name in the test runner's output. When writing a regression test, see it fail for the expected reason before implementing the fix. A test that never ran can look exactly like a passing test.

## Claude Code (Anthropic) — placeholder

Claude Code is another command-line agent contributors may choose. Project-specific installation, authentication, and configuration guidance has not yet been standardized for this wiki.

Until this section is completed, use [Anthropic's official Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/overview) and follow the repository's policies and checked-in instructions.

<!-- TODO: Add the project-supported Claude Code installation and verification path. -->

## Cursor — placeholder

Cursor is an agentic code editor contributors may choose. Project-specific installation, workspace configuration, and verification guidance has not yet been standardized for this wiki.

Until this section is completed, use [Cursor's official documentation](https://docs.cursor.com/) and follow the repository's policies and checked-in instructions.

<!-- TODO: Add the project-supported Cursor installation and verification path. -->

## What good agentic work looks like

Installing an agent does not replace engineering judgment. A reliable loop is:

1. Start with a focused issue or goal.
2. Ask the agent to inspect relevant code and explain its intended change.
3. Keep the change small enough to review.
4. Read the diff instead of relying on the agent's summary.
5. Run targeted tests, then the repository's required checks.
6. Ask for human review where a change affects security, authorization, user data, or architecture.

The agent can do much of the typing. The contributor still owns decisions, verification, and the final result.

## Official references

- [OpenAI: Codex CLI](https://developers.openai.com/codex/cli)
- [OpenAI: Codex authentication](https://developers.openai.com/codex/auth)
- [fnm: Fast Node Manager](https://github.com/Schniz/fnm)
- [nvm: Node Version Manager](https://github.com/nvm-sh/nvm)
- [mise: Getting started](https://mise.jdx.dev/getting-started.html)
- [GitHub: Generate and add an SSH key on macOS](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=mac)
- [Anthropic: Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Cursor documentation](https://docs.cursor.com/)

---

**Last verified:** September 3, 2026, on macOS with Apple Silicon. The Codex installer and `latest` release-channel behavior were checked directly against OpenAI's published installer and release metadata.
