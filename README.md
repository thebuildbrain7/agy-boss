# agy-boss

**Stop burning your 5-hour Claude Code or Codex limit on boring typing and test loops.**

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Dependencies: Zero](https://img.shields.io/badge/dependencies-zero-brightgreen.svg)
![OS: Windows | macOS | Linux](https://img.shields.io/badge/OS-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg)
![Google Policy: Compliant](https://img.shields.io/badge/Antigravity%20Policy-Compliant-success.svg)

One single Agent Skill (`agy`) that turns your main AI into the **Boss** (plans contracts & verifies output) and Google's official Antigravity CLI into the **Builder** (writes code, runs tests, fixes errors).

* Pure Markdown — zero scripts, zero Node/Python dependencies, native Windows + macOS + Linux support.
* Auto-installs Google's official `agy` CLI, opens Google Sign-In on first run, and takes over automatically once you sign in.
* Keeps your Boss strictly out of source edits and works best on multi-file features, refactors, and test-fix loops.

---

## How It Works

```text
  You ("Build X")
        │
        ▼
┌────────────────────────────┐
│  THE BOSS (Claude / Codex) │ ──► Writes concrete contracts to TASK.md
└────────────────────────────┘
        │
        ▼
┌────────────────────────────┐
│  THE BUILDER (Google agy)  │ ──► Writes code, runs tests, fixes failures
└────────────────────────────┘
        │
        ▼
┌────────────────────────────┐
│  THE BOSS (Claude / Codex) │ ──► Verifies real output (+ 1 agy -c fix pass if needed)
└────────────────────────────┘
```

| Role | Tool | Job |
| :--- | :--- | :--- |
| **Boss** | Claude Code / OpenAI Codex / Cursor | Architects the contracts, delegates all source edits, verifies real runtime/test behavior, and triggers one targeted fix pass if defects appear. |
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
$skill-installer install [https://github.com/thebuildbrain7/agy-boss/tree/main/skills/agy](https://github.com/thebuildbrain7/agy-boss/tree/main/skills/agy)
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
Download the skills/agy folder from [github.com/thebuildbrain7/agy-boss](https://github.com/thebuildbrain7/agy-boss) into my user skills folder, then run agy.
```

---

## What Happens on First Run

1. Run the trigger once (with or without a task).
2. If Google's `agy` CLI isn't installed yet, your agent installs it using Google's official installer ([CLI guide](https://antigravity.google/docs/cli)) — on Windows, into `%USERPROFILE%\.local\bin` so packaged apps like Claude Desktop don't trap the binary in an MSIX cache.
3. If you aren't signed in, a login terminal opens automatically. Sign in with Google in Chrome, click **Copy to Clipboard** on Google's authorization code screen, paste the code into that **terminal window** (**not** into Claude/Codex chat), and press **Enter**.
4. Once sign-in finishes, the terminal closes automatically and your agent takes over immediately — no need to reply `done` (unless sign-in takes longer than ~2 minutes and times out).
5. After that one-time login, every future task runs straight through the Boss → Builder → Verify loop automatically.

> [!TIP]
> Running `/boss:agy` or `$agy` with **no task** runs a quick setup/login check and stops.

---

## Switching Models & Effort

With no task or project override, `agy-boss` leaves the **model** to `agy`'s saved or account default (**Gemini 4 Hydrogen** on Free, Plus, and standard Pro trials) and **auto-routes reasoning effort** based on task complexity:

* **Hard greenfield builds, visual/canvas rendering, or complex architecture:** `--effort xhigh` (falls back automatically to `--effort high` if rejected).
* **Standard multi-file features, refactors, or tricky bug fixes:** `--effort high`.
* **Small, routine edits:** omits `--effort` so `agy` stays fast.

See [Google's model guide](https://antigravity.google/docs/models) for plan availability.

| Setting | Choices for a task or project |
| --- | --- |
| Model | `hydrogen`, `neon`, `carbon`, `orchestrator`, or an explicit model ID |
| Effort | `low`, `medium`, `high`, `xhigh`, `max` (availability varies by model). Orchestrator manages its own effort. |

| Example | Copy into your coding agent |
| --- | --- |
| Auto-routed default | `/boss:agy Build a todo app with unit tests` |
| Heavy reasoning | `/boss:agy use neon xhigh to refactor the checkout flow` |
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
<summary><strong>Chrome shows a Google authorization code — where do I paste it?</strong></summary>

Click **Copy to Clipboard** on the Google Antigravity page, switch to the **terminal window** that popped up running `agy`, paste the code there, and press **Enter**. Do **not** paste it into Claude or Codex chat — the agent cannot complete another terminal's OAuth flow. Once accepted in the terminal, the window closes automatically and your agent takes over.
</details>

<details>
<summary><strong>Codex or Claude asks for sandbox / network approval</strong></summary>

Click **Approve**. `agy` requires internet access to reach Google's servers and local write access to `~/.gemini/`.
</details>

<details>
<summary><strong><code>agy not found</code> error</strong></summary>

Re-run the trigger so the skill resolves the full binary path (on Windows it checks `PATH`, `%LOCALAPPDATA%\agy\bin\agy.exe`, and `%USERPROFILE%\.local\bin\agy.exe`). If your desktop app cached an older `PATH`, fully quit and reopen it.
</details>

<details>
<summary><strong>What does <code>--dangerously-skip-permissions</code> do?</strong></summary>

It lets Antigravity edit files and run test commands without pausing for approval at every step ([Google's CLI permissions guide](https://antigravity.google/docs/permissions/)). Use it inside Git-tracked projects so every change stays reviewable via `git diff` and `git status`.
</details>

---

## License

[MIT](LICENSE)