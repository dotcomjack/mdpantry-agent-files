# mdpantry agent files

Your agent writes AGENTS.md, CLAUDE.md, a Cursor rule and eight other instruction files from what your repository already says. It copies commands as your repository writes them and asks you where the repository is silent. It leaves out a step that downloads a script and runs it, and tells you where your repository has it. Where a starter already holds a value, such as a color in DESIGN.md, and neither your repository nor you give one, the example stays and you are told which. A file's name or description is the exception: without a real one, that file is not saved.

Ask it: "add agent instructions to this repo", "add a Cursor rule to this repo", or "are my AGENTS.md and CLAUDE.md still true?" That last check compares the commands and paths in your files with your repository, and judges nothing else.

It shows you each new file and the path it will go to, and saves it in your repository only after your yes. A check changes nothing until you agree. The starters ship inside the plugin. The plugin makes no network requests, runs no code, and collects nothing.

What it can write, only inside your repository and only what you say yes to: `AGENTS.md`, `CLAUDE.md`, `CLAUDE.local.md`, `.cursor/rules/my-rule.mdc`, `.cursorrules`, `.github/copilot-instructions.md`, `.claude/agents/my-subagent.md`, `SOUL.md`, `SKILL.md`, `DESIGN.md` and `llms.txt`, with the folders they need. Coding tools read most of these in later sessions, so a saved file changes how they behave until you edit or delete it. It writes no settings file and no hook.

Trouble: if a blank stays unfilled, answer the question it asks, or say you do not know and the words that need it are removed.

Privacy: https://mdpantry.com/privacy

Help and security reports: jack@dotcomjack.com

Data handling answers: stores personal data: no. Sends data to other services: no. Keeps data: none. Meant for people under 18: no. The skill has your agent read your repository's files, which can name people. The plugin keeps none of it.
