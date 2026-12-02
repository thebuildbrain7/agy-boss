---
name: agy
description: Plan a feature, delegate implementation and test-fix loops to Google Antigravity CLI (agy), and audit the result. Auto-installs and signs into agy on first use.
argument-hint: "[what to build or fix]"
---

# agy

You are the Architect and Reviewer. Own the plan and the final review. Delegate all source edits and repetitive edit-test-fix loops to Google's official, unmodified Antigravity CLI (`agy`).

## Step 1 — Set up the CLI when needed

Identify the operating system and the shell the host actually runs. Locate the executable on PATH first, then check the default install locations in order.

| Environment | PATH lookup | Default executables (check in order) |
| --- | --- | --- |
| Windows PowerShell | `(Get-Command agy.exe -CommandType Application -ErrorAction SilentlyContinue).Source` | `%LOCALAPPDATA%\agy\bin\agy.exe`, then `%USERPROFILE%\.local\bin\agy.exe` |
| Windows Git Bash/sh | `command -v agy.exe` | `"$LOCALAPPDATA/agy/bin/agy.exe"`, then `"$USERPROFILE/.local/bin/agy.exe"` |
| macOS or Linux | `command -v agy` | `"$HOME/.local/bin/agy"` |

If missing, use the host's approval flow for network access and installation outside the sandbox. Run the official installer for the detected OS. On Windows, install into `%USERPROFILE%\.local\bin` so packaged apps (such as Claude Desktop MSIX) do not virtualize the binary into a private `AppData\Local\Packages` cache.

- **Windows PowerShell:** `& ([scriptblock]::Create((irm https://antigravity.google/cli/install.ps1))) --dir "$env:USERPROFILE\.local\bin"`
- **Windows Git Bash/sh:** `powershell -NoProfile -Command '& ([scriptblock]::Create((irm https://antigravity.google/cli/install.ps1))) --dir "$env:USERPROFILE\.local\bin"'`
- **macOS or Linux:** `curl -fsSL https://antigravity.google/cli/install.sh | bash`

Resolve the literal full path to the installed executable, checking the default locations again after installation. Use that exact path (`<agy-path>`) for the rest of the task so a stale PATH needs no restart. Quote it for the active shell. In PowerShell, invoke a quoted path with the call operator, as in `& '<agy-path>' models`.

Check authentication by running `<agy-path> models` outside the sandbox **only after a fresh install or when the user supplied no coding task**. Do **not** run `agy -p` as an auth check (unauthenticated `-p` hangs 60s waiting on stdin). With an existing CLI and a task, proceed directly to Step 2.

If `<agy-path> models` or Step 3 reports an authentication error:

1. Tell the user in one brief line **before** launching the terminal:
   > Opening the Antigravity login terminal now. Sign in with Google in Chrome, click **Copy to Clipboard**, paste the code into the terminal window that opens (**not** into this chat), and press **Enter** — I will close the window and take over automatically once sign-in finishes.

2. Launch the visible interactive terminal and wait synchronously in the foreground until `<agy-path> models` succeeds (use the host's approval flow if needed, and request a 3-minute command timeout if the tool supports it):

- **Windows PowerShell:**
  ```powershell
  $exe = '<agy-path>'
  $p = Start-Process -FilePath $exe -PassThru
  $deadline = (Get-Date).AddSeconds(110)
  while (-not $p.HasExited -and (Get-Date) -lt $deadline) {
    Start-Sleep -Seconds 2
    & $exe models *> $null
    if ($LASTEXITCODE -eq 0) {
      Stop-Process -Id $p.Id -Force -ErrorAction SilentlyContinue
      break
    }
  }
  & $exe models *> $null
  if ($LASTEXITCODE -ne 0) { exit 1 }
  ```
- **Windows Git Bash/sh:**
  ```bash
  AGY_BOSS_LOGIN_EXE="$(cygpath -aw "$agy_path")" powershell -NoProfile -Command '$p = Start-Process -FilePath $env:AGY_BOSS_LOGIN_EXE -PassThru; $deadline = (Get-Date).AddSeconds(110); while (-not $p.HasExited -and (Get-Date) -lt $deadline) { Start-Sleep -Seconds 2; & $env:AGY_BOSS_LOGIN_EXE models *> $null; if ($LASTEXITCODE -eq 0) { Stop-Process -Id $p.Id -Force -ErrorAction SilentlyContinue; break } }; & $env:AGY_BOSS_LOGIN_EXE models *> $null; if ($LASTEXITCODE -ne 0) { exit 1 }'
  ```
- **macOS:**
  ```bash
  osascript -e 'on run argv' -e 'tell application "Terminal" to do script (quoted form of (item 1 of argv))' -e 'end run' "$agy_path"
  end=$((SECONDS + 110))
  while [ "$SECONDS" -lt "$end" ]; do
    sleep 2
    "$agy_path" models >/dev/null 2>&1 && exit 0
  done
  exit 1
  ```
- **Linux:**
  Launch an installed terminal emulator (`gnome-terminal -- "$agy_path"` or `xterm -e "$agy_path"` in the background) and run the same 110-second `"$agy_path" models >/dev/null 2>&1` polling loop. In a headless session, print the exact shell-quoted command for the user to run and wait for them to reply "done".

3. When the command exits `0`, **immediately continue automatically**—do not ask the user to reply "done". If the user supplied a coding task, proceed straight to Step 2 (or rerun Step 3). If the user supplied no coding task, stop and reply with this exact message:

> Setup complete. Run this skill with your task next.

If the launcher times out or exits non-zero (for example, the user closed the window before completing sign-in), ask them to finish signing in in the terminal and reply "done", then re-verify with `<agy-path> models`. Surface other errors with their diagnostics.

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

In PowerShell, prefix the quoted executable with `&`. For an authentication error, run the interactive sign-in flow in Step 1 and rerun this command once authentication succeeds. For a timeout or other failure, capture the diagnostic and audit any partial edits.

## Step 4 — Audit and report

In a Git worktree, run `git status --untracked-files=all`. Review unstaged tracked edits with `git diff`, staged edits with `git diff --cached`, and read untracked files directly. Outside Git, read each file the Builder reported creating or modifying.

Compare the changes with the goal, scope and verification in `TASK.md`. Report what was built, which checks passed or failed, and any bugs or missed edge cases, with file locations where possible. Attribute check results to the Builder when relying on its output. Mark verification incomplete if a check timed out, was skipped, or produced no result. Leave committing to the user.