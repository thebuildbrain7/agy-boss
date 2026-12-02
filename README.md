# agy-boss

Use one trigger to save more of your five-hour Claude Code or Codex quota for planning and review.  
Your main agent writes the plan and reviews the diff. Google's Antigravity CLI (`agy`) writes the code, runs the tests, and fixes failures.

## Install & trigger

Choose one row. Run each install command in order, then use the trigger in the project you want to change.

| Where you work | Install | Trigger |
| --- | --- | --- |
| **Claude Code / Desktop (plugin)** | In the Code session, run `/plugin marketplace add thebuildbrain7/agy-boss`<br>then `/plugin install boss@agy-boss-marketplace`<br>then `/reload-plugins` | `/boss:agy <what to build>` |
| **OpenAI Codex** | In Codex, enter `$skill-installer install https://github.com/thebuildbrain7/agy-boss/tree/main/skills/agy` | `$agy <what to build>` |
| **Universal one-liner (Claude, Codex, Cursor, etc.)** | In a terminal with `npx`, run `npx skills@latest add thebuildbrain7/agy-boss` and select your agent. | `/agy <what to build>` in Claude<br>`$agy <what to build>` in Codex<br>In other agents, select the `agy` skill. |
| **Zero-terminal desktop prompt** | `Download the skills/agy folder from github.com/thebuildbrain7/agy-boss into my user skills folder, then run agy.` | Paste the prompt into your agent to run setup. For your next request, select `agy` and describe the task. |

For example, in Codex, type `$agy Fix the checkout so two clicks on Pay create only one order. Add a regression test.`

On first use, the skill finds or installs Google's CLI. If sign-in is needed, it opens an interactive terminal for you. Finish Google Sign-In, close that window, and reply **done** in your original chat. Running the trigger without a task checks setup. With a task, your agent writes `TASK.md` in the project root, gives it to the Builder, then reviews the edits and reports the test results. The skill itself has no runtime dependencies. [Google's CLI installation guide](https://antigravity.google/docs/cli)

## Is this allowed?

Yes. As of December 1, 2026, section 6 of Google's Antigravity terms permits another agent to call the official, unmodified CLI as a tool, including in headless mode. Google prohibits using Antigravity credentials outside its runtime or turning the runtime into a raw model proxy. This project bans OAuth shims, proxies, and third-party wrappers. Sign in directly through the official CLI. [Google Antigravity Additional Terms of Service, section 6](https://antigravity.google/terms)

## Troubleshooting

- **Codex or Claude asks for sandbox approval.** Click **Approve** for the requested network and unsandboxed execution so `agy` can reach Google's servers and write its local state in `~/.gemini/`.
- **`agy not found`.** Re-run the skill to locate the installed executable by its full path. If your desktop app still has an old PATH, restart it and try the trigger again.
- **What does `--dangerously-skip-permissions` do?** It lets the Builder edit files and run commands without asking at each step. Use it in a Git-tracked project where you can review tracked edits with `git diff` and find new files with `git status`. [Google's CLI permissions guide](https://antigravity.google/docs/permissions/)

## License

[MIT](LICENSE)
