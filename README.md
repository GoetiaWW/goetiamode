<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: no-preference) and (max-width: 620px), (prefers-reduced-motion: no-preference) and (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiamode/main/assets/knot-mobile.webp">
    <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiamode/main/assets/knot.webp">
    <source media="(max-width: 620px), (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiamode/main/assets/knot-mobile-still.webp">
    <img width="100%" src="./assets/knot-still.webp" alt="GoetiaMode by Dev.Goetia">
  </picture>
</p>

<p align="center">
  <strong>Plan a change, build it, and show what passed.</strong><br>
  Follow a request from the first click to the stored result. Keep unrelated edits intact.
</p>

<p align="center">
  <a href="#install"><img width="124" src="./assets/install.png" alt="Install GoetiaMode"></a>
  <a href="./SKILL.md"><img width="124" src="./assets/read.png" alt="Read skill instructions"></a>
</p>

## Quick checks

| What you need | Codex | Claude Code |
| --- | --- | --- |
| Browse commands and links with [Goetia List](https://github.com/GoetiaWW/goetialist) | `$goetialist` | `/goetialist` |
| List installed Goetia skills and flag missing files | `$goetiamode skills` | `/goetiamode skills` |
| Find blockers in the current project's changes | `$goetiamode quick .` | `/goetiamode quick .` |

All three prompts are read-only. Goetia List is a separate skill. GoetiaMode can check local skill files or review existing project evidence and suggest a full check. Neither skill runs the project or certifies a release during these checks.

## A booking off by one day

A customer changes a booking date. Trace the change from the form to the calendar, check the time zone at each step and reproduce the bug before editing.

GoetiaMode reports what changed, which tests passed and what remains unverified in production.

## Install

Run the Git command for your assistant once. Open a fresh session in your project and try the prompt. If the skill is already installed, skip the clone.

### Codex

```sh
git clone https://github.com/GoetiaWW/goetiamode.git "$HOME/.agents/skills/goetiamode"
```

```text
$goetiamode Fix the one-day shift when a booking crosses midnight.
Show the failing test first. Retest the fix without deploying.
```

### Claude Code

```sh
git clone https://github.com/GoetiaWW/goetiamode.git "$HOME/.claude/skills/goetiamode"
```

```text
/goetiamode Fix the one-day shift when a booking crosses midnight.
Show the failing test first. Retest the fix without deploying.
```

### Other assistants

Provide [SKILL.md](./SKILL.md) as instructions with the relevant project context. Share only sanitized examples. For the original Goetia Mood transition, ask for the circular theme switch and include [reveal.html](./reveal.html).

<p align="center"><img src="./assets/thread.png" width="460" alt=""></p>

<p align="center">
  <a href="https://github.com/GoetiaWW/goetialist">Goetia&nbsp;List</a> &nbsp; &nbsp;
  <strong>GoetiaMode</strong> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiasec">GoetiaSec</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiaspeed">GoetiaSpeed</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetia-preflight">Goetia&nbsp;Preflight</a><br>
  <a href="https://github.com/GoetiaWW/goetiaui">GoetiaUI</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetia-ux">Goetia&nbsp;UX</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiapixel">Goetia&nbsp;Pixel</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiapill">Goetia&nbsp;Pill</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiacut">GoetiaCut</a>
</p>
