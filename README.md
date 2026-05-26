# devspaces-opencode

Run [OpenCode](https://opencode.ai) — the open-source AI coding agent — inside **Red Hat OpenShift Dev Spaces**, with persistent configuration across container restarts. This repository documents the integration journey, provides working configuration templates, and includes an interactive comparison report against Cursor IDE features.

## Project Overview

OpenShift Dev Spaces gives developers cloud-hosted, containerized IDE environments. OpenCode brings terminal-based AI agent capabilities — skills, MCP servers, subagents, and custom agents — into that environment. The challenge: Dev Spaces containers are ephemeral. Without deliberate persistence, every restart loses PATH settings, pip packages, MCP server binaries, OAuth credentials, and API keys.

This project solves that with:

- **PVC volume mounts** for `/home/user/.opencode`, `/home/user/.local`, and `/home/user/.config`
- **Devfile postStart commands** that idempotently install OpenCode and MCP dependencies
- **PATH environment variables** set directly in the DevWorkspace spec
- **Example configs** for OpenCode, MCP servers, skills, and custom agents

We also evaluated how OpenCode in Dev Spaces compares to Cursor IDE across six feature areas: Skills, MCP, Google Workspace, Canvas, Subagents, and Custom Subagents. See the [Integration Report](#html-reports) for full details.

## Prerequisites

- OpenShift 4.x cluster with the **Dev Spaces operator** installed
- Cluster admin or namespace admin access to create DevWorkspaces
- An LLM provider API key (Anthropic, or a free model such as Nemotron 3 Super Free)
- Optional: Google Cloud project with OAuth credentials for Google Workspace integration via `gws` CLI

## Quick Start

### 1. Create a DevWorkspace

Use the included `devfile.yaml` as your Dev Spaces project devfile, or merge its `postStart` command and PATH env var into your existing devfile.

```bash
# From your project root in Dev Spaces
cp devfile.yaml /projects/your-project/
```

On first container start, the postStart hook will:

1. Install OpenCode via the official install script
2. Install `mcp-server-fetch` via pip3 (the npm fetch MCP package was removed from the registry)
3. Print the OpenCode version to confirm readiness

### 2. Configure OpenCode

Copy the example config and set your API key via environment variable (not in the file):

```bash
cp opencode.json.example opencode.json
export ANTHROPIC_API_KEY="your-key-here"
```

For production use, mount API keys from Kubernetes Secrets instead of plain-text config. See the [Integration Report](devspace_opencode/index.html) Section 3 for the recommended pattern.

### 3. Enable Persistence

Apply the DevWorkspace persistence patch so OpenCode state survives restarts:

```bash
oc patch devworkspace <your-workspace-name> \
  --type merge \
  --patch-file devworkspace-persistence-patch.yaml
```

This mounts three paths on PVC:

| Mount Path | What Persists |
|---|---|
| `/home/user/.opencode` | OpenCode binary, config, skills, custom agents |
| `/home/user/.local` | pip packages including `mcp-server-fetch` |
| `/home/user/.config` | gws OAuth credentials at `~/.config/gws/credentials.enc` |

### 4. Add Skills and Custom Agents

Skills and agents in this repo are ready to use:

```text
.opencode/
├── agents/
│   └── sa-reviewer.md          # Solutions Architect technical reviewer
└── skills/
    └── clean-notes/
        └── SKILL.md            # Meeting notes cleanup skill
```

Copy the `.opencode/` directory into your project, or place it at `~/.opencode/` on the persistent volume.

### 5. Google Workspace (Optional)

For Gmail and Google Slides demos:

1. Download the **MUSL static binary** of `gws` CLI (UBI9 has GLIBC 2.34; pre-built binaries may require 2.39)
2. Place `client_secret.json` from a GCP OAuth client in your workspace
3. Authenticate headlessly: `gws auth login --no-browser`
4. Confirm: `gws gmail users messages list`

Credentials persist at `~/.config/gws/` thanks to the volume mount.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    OpenShift Dev Spaces                     │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              DevWorkspace Container (UBI9)            │  │
│  │                                                       │  │
│  │  postStart ──► install opencode + mcp-server-fetch    │  │
│  │                                                       │  │
│  │  PATH ──► ~/.opencode/bin : ~/.local/bin : ...        │  │
│  │                                                       │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐  │  │
│  │  │  OpenCode   │  │ MCP Servers │  │  gws CLI     │  │  │
│  │  │  (terminal) │  │ fetch + fs  │  │  (MUSL bin)  │  │  │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬───────┘  │  │
│  │         │                │                 │          │  │
│  │  ┌──────▼────────────────▼─────────────────▼──────┐  │  │
│  │  │              PVC Volume Mounts                  │  │  │
│  │  │  ~/.opencode  │  ~/.local  │  ~/.config       │  │  │
│  │  └───────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### What Gets Mounted Where

- **`/home/user/.opencode`** — OpenCode binary (`bin/opencode`), project config, skills (`.opencode/skills/`), custom agents (`.opencode/agents/`)
- **`/home/user/.local`** — Python pip packages; specifically `mcp-server-fetch` at `~/.local/bin/mcp-server-fetch`
- **`/home/user/.config`** — Application config including gws OAuth tokens at `~/.config/gws/credentials.enc`

Without these mounts, container restarts require full manual re-setup: reinstalling binaries, re-exporting PATH, re-authenticating OAuth, and reconfiguring MCP servers.

## Feature Comparison: OpenCode vs Cursor

Side-by-side evaluation performed inside Dev Spaces. Full demo prompts and prerequisites are in the [Integration Report](devspace_opencode/index.html).

| Feature | Cursor | OpenCode in Dev Spaces | Result |
|---|---|---|---|
| **Skills** | Built-in `create-skill` generates spec-compliant SKILL.md with frontmatter; auto-discovered | Free model may omit YAML frontmatter; skills silently ignored until fixed manually | Partial |
| **MCP Servers** | Auto-managed lifecycle; auto-reconnect on failure | npm fetch package removed (404); pip workaround needed; OOM crashes under memory pressure | Partial |
| **Google Workspace** | Native MCP integration; seamless OAuth via OS keychain | MUSL `gws` binary required; manual `--no-browser` OAuth; raw CLI visible in output | Pass |
| **Canvas** | Live `.canvas.tsx` React panel beside chat | No native canvas; static HTML only; Playwright MCP killed by OOM | Fail |
| **Subagents** | Parallel workers (generalPurpose, explore, shell) | Built-in General, Explore, Scout subagents; comparable feature set | Pass |
| **Custom Subagents** | Defined in `.cursor/agents/` (e.g. `sa-reviewer`) | Defined in `.opencode/agents/` or via `opencode agent create` | Pass |

### Key Takeaways

- OpenCode **can replicate many Cursor features**, but every integration is manual DIY with no guardrails
- **Persistence is the hidden killer** — PATH, pip packages, and MCP processes are lost on restart without devfile automation and PVC mounts
- **Free models produce lower quality outputs** — missing frontmatter, silent skill failures, less spec awareness
- **Container environments are fragile** — npm packages disappear, processes crash at 82%+ memory utilization

## HTML Reports

Open these files in a browser for interactive, presentation-ready documentation:

| Report | Description |
|---|---|
| [devspace_opencode/index.html](devspace_opencode/index.html) | **Cursor vs OpenCode in Dev Spaces** — full integration timeline, feature comparison tests with demo prompts, persistence solution, and key takeaways |
| [oadp-demo.html](oadp-demo.html) | **OADP Demo Cheat Sheet** — OpenShift API for Data Protection demo commands and talking points |

> **Security note:** `oadp-demo.html` contains credentials for a sandbox OpenShift cluster (`ocp.g982v.sandbox782.opentlc.com`). These are demo-only credentials for an ephemeral sandbox environment — do not reuse in production.

## Repository Structure

```text
devspaces-opencode/
├── README.md                           # This file
├── devfile.yaml                        # Dev Spaces devfile with postStart AI tool setup
├── devworkspace-persistence-patch.yaml # PVC volume mount patch for DevWorkspace
├── opencode.json.example               # OpenCode config template (MCP + provider)
├── oadp-demo.html                      # OADP demo cheat sheet
├── devspace_opencode/
│   └── index.html                      # Cursor vs OpenCode integration report
└── .opencode/
    ├── agents/
    │   └── sa-reviewer.md              # Custom SA reviewer agent
    └── skills/
        └── clean-notes/
            └── SKILL.md                # Meeting notes cleanup skill
```

## Demo Prompts

Quick prompts from the integration report for live demos:

**Skills (clean-notes):**
```
Clean up these rough meeting notes: attended standup, john said deployment blocked, maria fixed the auth bug, need to update docs, retro on friday
```

**MCP (fetch + filesystem):**
```
Fetch the contents of https://httpbin.org/json and save it to /projects/fetched-data.json
```

**Custom Subagent (sa-reviewer):**
```
Use the sa-reviewer agent to perform a technical review of this project
```

**Subagents (Explore):**
```
Use a subagent to explore the project structure and identify all configuration files
```

## Known Issues and Workarounds

| Issue | Workaround |
|---|---|
| `@anthropic/mcp-server-fetch` removed from npm | Use `pip3 install mcp-server-fetch`; reference `/home/user/.local/bin/mcp-server-fetch` in config |
| GLIBC 2.39 required by gws pre-built binary | Use MUSL static binary compatible with UBI9 GLIBC 2.34 |
| OAuth browser flow fails in headless container | `gws auth login --no-browser` with manual code exchange |
| MCP processes crash under memory pressure | Increase DevWorkspace memory limits; reduce concurrent MCP servers |
| Skills silently ignored | Ensure SKILL.md has YAML frontmatter with `name` and `description` fields |
| API keys lost on restart | Use Dev Spaces User Secrets or Kubernetes Secrets mounted as env vars |

## References

- [OpenCode](https://opencode.ai) — Open-source AI coding agent
- [OpenShift Dev Spaces](https://developers.redhat.com/products/devspaces/overview) — Cloud development environments on OpenShift
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) — Tool integration standard
- [gws CLI](https://github.com/googleworkspace/cli) — Google Workspace CLI for headless environments

## License

Configuration templates and documentation in this repository are provided for educational and evaluation purposes.
