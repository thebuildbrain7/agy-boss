# agy-boss

**Stop burning your 5-hour Claude Code or Codex limit on boring typing and test loops.**

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Dependencies: Zero](https://img.shields.io/badge/dependencies-zero-brightgreen.svg)
![OS: Windows | macOS | Linux](https://img.shields.io/badge/OS-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg)
![Google Policy: Compliant](https://img.shields.io/badge/Antigravity%20Policy-Compliant-success.svg)

One single Agent Skill (`agy`) that turns your main AI into the **Boss** (plans & reviews) and Google's official Antigravity CLI into the **Builder** (writes code, runs tests, fixes errors).

* Pure Markdown — zero scripts, zero Node/Python dependencies, native Windows + macOS + Linux support.
* Auto-installs Google's official `agy` CLI and opens Google Sign-In on first run.
* Works globally across every project once installed.

---

## How It Works

```text
  You ("Build X")
        │
        ▼
┌────────────────────────────┐
│  THE BOSS (Claude / Codex) │ ──► Writes a tight plan to TASK.md
└────────────────────────────┘
        │
        ▼
┌────────────────────────────┐
│  THE BUILDER (Google agy)  │ ──► Writes code, runs tests, fixes failures
└────────────────────────────┘
        │
        ▼
┌────────────────────────────┐
│  THE BOSS (Claude / Codex) │ ──► Audits the diff & catches missed bugs
└────────────────────────────┘
```

| Role | Tool | Job |
| :--- | :--- | :--- |
| **Boss** | Claude Code / OpenAI Codex / Cursor | Plans the architecture, delegates the grind, and reviews the final diff for bugs. |
| **Builder** | Google Antigravity CLI (`agy`) | Writes the files, runs tests, and burns through edit-test-fix loops on Google's quota. |

---

## Quick Install (Pick Your App)

### Option 1: Claude Desktop (GUI)

1. Open **Settings → Plugins → Add ▼ → Add marketplace → Add from a repository**.
2. Paste `https://github.com/thebuildbrain7/agy-boss` and confirm.
3. Click **Add** on **Boss**.

**How to use in any project:**
```text
/boss:agy Build a dark mode toggle and add unit tests
```

---

### Option 2: Claude Code CLI (Terminal)

Inside a `claude` terminal session, run these three commands **one at a time**:

```text
/plugin marketplace add thebuildbrain7/agy-boss
```
```text
/plugin install boss@agy-boss-marketplace
```
```text
/reload-plugins
```

**How to use in any project:**
```text
/boss:agy Build a dark mode toggle and add unit tests
```

---

### Option 3: OpenAI Codex (Desktop App / CLI)

Paste this into Codex once:

```text
$skill-installer install https://github.com/thebuildbrain7/agy-boss/tree/main/skills/agy
```

**How to use in any project:**
```text
$agy Fix the checkout so two clicks on Pay only create one order, and add a regression test
```

---

### Option 4: Universal 1-Liner (Claude, Codex, Cursor, & More)

Run in any terminal and select your agent(s):

```bash
npx skills@latest add thebuildbrain7/agy-boss
```

**How to use:** `/agy <what to build>` in Claude, `$agy <what to build>` in Codex, or select the `agy` skill in your agent.

---

### Option 5: Zero-Terminal Desktop Prompt

Never want to touch a terminal? Paste this into Claude Desktop, Codex, or Cursor:

```text
Download the skills/agy folder from github.com/thebuildbrain7/agy-boss into my user skills folder, then run agy.
```

---

## What Happens on First Run

1. Run the trigger once (with or without a task).
2. If Google's `agy` CLI isn't installed yet, your agent downloads it using Google's official installer ([CLI guide](https://antigravity.google/docs/cli)).
3. If you aren't signed in, a terminal window pops up automatically — finish Google Sign-In in your browser, close the window, and reply **`done`**.
4. After that, every future task runs straight through the Boss → Builder → Audit loop automatically.

> [!TIP]
> Running `/boss:agy` or `$agy` with **no task** runs a quick setup/login check and stops.

---

## Switching Models & Effort

**Gemini 4 Hydrogen at Medium effort** is the default on Free, Plus, and standard Pro trials. Hydrogen is included on every Antigravity plan and works well for fast test-fix loops. With no task or project override, `agy-boss` leaves the choice to `agy`, so saved settings apply and plans that include Neon can default to Neon. [Google's model guide](https://antigravity.google/docs/models)

| Setting | Choices for a task or project |
| --- | --- |
| Model | `hydrogen`, `neon`, `carbon`, `orchestrator`, or an explicit model ID |
| Effort | `low`, `medium`, `high`, `xhigh`, `max` (availability varies by model). Orchestrator manages its own effort. |

| Example | Copy into your coding agent |
| --- | --- |
| Default (Hydrogen + Medium on a fresh Free account) | `/boss:agy Build a todo app with tests` |
| Heavy reasoning | `/boss:agy use neon high effort to refactor the checkout flow` |
| Fast, light edit | `$agy use low effort to rename the CSS variables` |

Set a global default with `/model` and `/effort` inside `agy`, or set a project default by adding `agy-boss: model=gemini-4-neon, effort=high` to the root `CLAUDE.md` or `AGENTS.md`.

---

## Is This Allowed by Google?

> [!NOTE]
> **Yes.** As of December 1, 2026, section 6 of [Google's Antigravity Additional Terms of Service](https://antigravity.google/terms) permits another agent to call the **official, unmodified `agy` CLI** as a tool, including in headless mode.
>
> OAuth proxies, credential extraction, and model-proxying shims remain strictly prohibited. This repo uses **only** Google's official installer and unmodified CLI binary — sign in directly with your own Google account.

---

## Troubleshooting

<details>
<summary><strong>Codex or Claude asks for sandbox / network approval</strong></summary>

Click **Approve**. `agy` requires internet access to reach Google's servers and local write access to `~/.gemini/`.
</details>

<details>
<summary><strong><code>agy not found</code> error</strong></summary>

Re-run the trigger so the skill resolves the full binary path. If your desktop app cached an older `PATH`, fully quit and reopen it.
</details>

<details>
<summary><strong>What does <code>--dangerously-skip-permissions</code> do?</strong></summary>

It lets Antigravity edit files and run test commands without pausing for approval at every step ([Google's CLI permissions guide](https://antigravity.google/docs/permissions/)). Use it inside Git-tracked projects so every change stays reviewable via `git diff` and `git status`.
</details>

---

## License

[MIT](LICENSE)