---
name: agy
description: Plan a feature, delegate implementation and test-fix loops to Google Antigravity CLI (agy), and audit the result. Auto-installs and signs into agy on first use.
argument-hint: "[what to build or fix]"
---

# agy

You are the Architect and Reviewer. Own the plan and the final review. Delegate all source edits and repetitive edit-test-fix loops to Google's official, unmodified Antigravity CLI (`agy`).

## Step 1 — Set up the CLI when needed

Identify the operating system and the shell the host actually runs. Locate the executable on PATH first, then check the default install location.

| Environment | PATH lookup | Default executable |
| --- | --- | --- |
| Windows PowerShell | `(Get-Command agy.exe -CommandType Application -ErrorAction SilentlyContinue).Source` | `%LOCALAPPDATA%\agy\bin\agy.exe` |
| Windows Git Bash/sh | `command -v agy.exe` | `"$LOCALAPPDATA/agy/bin/agy.exe"` |
| macOS or Linux | `command -v agy` | `"$HOME/.local/bin/agy"` |

If missing, use the host's approval flow for network access and installation outside the sandbox. Run the official installer for the detected OS.

- Windows PowerShell `irm https://antigravity.google/cli/install.ps1 | iex`
- macOS or Linux `curl -fsSL https://antigravity.google/cli/install.sh | bash`

On Windows under Git Bash/sh, wrap **every PowerShell command** in `powershell -NoProfile -Command "..."`. For example, install with `powershell -NoProfile -Command "irm https://antigravity.google/cli/install.ps1 | iex"`.

Resolve the full path to the installed executable, checking the default location again after installation. Use that exact path for the rest of the task so a stale PATH needs no restart. Below, `<agy-path>` stands for that path. Quote it for the active shell. In PowerShell, invoke a quoted path with the call operator, as in `& '<agy-path>' -p "Reply OK"`.

Run `<agy-path> -p "Reply OK"` outside the sandbox **only after a fresh install or when the user supplied no coding task**. With an existing CLI and a task, proceed directly to Step 2.

If the check or the build in Step 3 reports an authentication error, open a visible interactive terminal running the resolved binary. Use the host's approval flow if needed.

- **Windows PowerShell** — Run `Start-Process powershell -ArgumentList "-NoExit", "-Command", "& '<agy-path>'"`. Insert the full Windows path as a PowerShell string literal, escaping it for each shell that reads it.
- **Windows Git Bash/sh** — Use the same launcher through `powershell -NoProfile -Command "..."`. For a path containing spaces or shell metacharacters, pass the resolved Windows path through the environment. In Git Bash, with `agy_path` set to the resolved executable, run `AGY_BOSS_LOGIN_EXE="$(cygpath -aw "$agy_path")" powershell -NoProfile -Command "Start-Process powershell -ArgumentList '-NoExit','-Command','& \$env:AGY_BOSS_LOGIN_EXE'"`.
- **macOS** — With `agy_path` set to the resolved executable, run `osascript -e 'on run argv' -e 'tell application "Terminal" to do script (quoted form of (item 1 of argv))' -e 'end run' "$agy_path"`.
- **Linux** — Launch an installed terminal emulator, for example `gnome-terminal -- "$agy_path"` or `xterm -e "$agy_path"`, using the resolved path. In a headless session, print the exact shell-quoted command the user can run in their own terminal.

Ask the user to finish Google Sign-In in that terminal, close it, and reply "done". Wait for their reply. Resume the command that needed authentication, either the setup check or Step 3. Surface other errors with their diagnostics.

After a successful setup check with no coding task, stop and reply with this exact message.

> Setup complete. Run this skill with your task next.

## Step 2 — Plan

Work from the project root. Inspect only the files relevant to the request, including the project's test or build configuration. If the project is in a Git worktree, note the starting `git status --short` so the review can distinguish existing edits.

For each new task, overwrite `TASK.md` in the project root with a concise spec using the four headings below. Replace the entire previous spec so the Builder sees only the current assignment. Append to `TASK.md` only if the user explicitly asks to add follow-up fixes to the current task.

- `## Goal` — Describe the behavior the user should see.
- `## Scope` — Identify the relevant files or components and the limits of the change. Instruct the Builder to leave edits uncommitted for review.
- `## Plan` — List the implementation steps and edge cases the Builder should handle.
- `## Verification` — Give the exact test or build command to run from the project root and its expected result. If the project has no test or build command, specify a reproducible check and the expected observation.

In a Git worktree, ensure the project's `.gitignore` includes `TASK.md`. Add the entry once and preserve existing rules.

### Model & Effort Selection

- **Per task.** When writing or appending to `TASK.md`, extract any preference for the Builder from the user's prompt. Recognize plain English (`use neon high effort`, `with carbon`, `low effort`), bracket shorthand (`[neon, high]`), and explicit flags (`--model <id>`, `--effort <level>`). Keep only the coding spec in `TASK.md`. Preserve terms that describe the work itself, such as “rename the neon CSS variable.”
- **Per project.** Only when the prompt specifies neither setting, read an `agy-boss:` preference from the project root's `CLAUDE.md` or `AGENTS.md`. Either key can stand alone, as in `agy-boss: effort=low`, or they can be combined as `agy-boss: model=gemini-4-neon, effort=high`.
- **Default.** Omit both flags when neither source supplies a preference. This uses the saved `agy` default or the account's built-in default (Gemini 4 Hydrogen at Medium on Free, Plus, and standard Pro trials).
- **Model.** Map `hydrogen` to `gemini-4-hydrogen`, `neon` to `gemini-4-neon`, `carbon` to `gemini-4-carbon`, and `orchestrator` to `orchestrator`. Pass any other explicit model ID through unchanged.
- **Effort.** Accept `low`, `medium`, `high`, `xhigh`, or `max`, subject to the selected model's supported levels. When the selected model is Orchestrator, omit `--effort` even if requested. It manages its own reasoning budget.

## Step 3 — Delegate the build

Run from the directory containing `TASK.md`. Use the host's approved execution outside the sandbox, or request it for this command. The CLI needs to reach Google and write its state under `~/.gemini/`. Run synchronously in the foreground and wait for the same process to exit.

```text
"<agy-path>" -p "Read TASK.md, implement the changes, run the verification command, and fix errors until all tests pass. Reply only with modified files and test results." --dangerously-skip-permissions --print-timeout 300s [--model <model-id>] [--effort <level>]
```

Append only the flags selected above. Omit the brackets and pass each value as a single argument. If the CLI rejects a shorthand ID, use `<agy-path> models` to find a listed ID matching the requested model and effort. Retry an unambiguous match and report any unavailable choice to the user.

In PowerShell, prefix the quoted executable with `&`. For an authentication error, use the interactive sign-in flow in Step 1 and rerun this command after the user replies "done". For a timeout or other failure, capture the diagnostic and audit any partial edits.

## Step 4 — Audit and report

In a Git worktree, run `git status --untracked-files=all`. Review unstaged tracked edits with `git diff`, staged edits with `git diff --cached`, and read untracked files directly. Outside Git, read each file the Builder reported creating or modifying.

Compare the changes with the goal, scope and verification in `TASK.md`. Report what was built, which checks passed or failed, and any bugs or missed edge cases, with file locations where possible. Attribute check results to the Builder when relying on its output. Mark verification incomplete if a check timed out, was skipped, or produced no result. Leave committing to the user.
