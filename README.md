# agent-personas

Global [Agent Skills](https://agentskills.io) for any founder or builder. One install on your machine, then use them in whatever repository you have open. The skills stay in your user profile. They do not add skill files to that repository.

The same `SKILL.md` files work in any agent that reads this format, including Grok, Claude Code, Cline, Codex, Cursor, and GitHub Copilot.

## Skills

| Skill | Start a message with | What it does |
| --- | --- | --- |
| `cofounder` | `@cofounder` or `/cofounder` | Debate an idea. Honest feedback, including agreement. Looks up current public facts when they would change the answer. |
| `cto` | `@CTO` or `/cto` | Decide a larger product or architecture question inside the open repo. Discussion only. |
| `techlead` | `@techlead` or `/techlead` | Decide the next change inside a design you already accepted. Discussion only. |
| `implement` | `@implement` or `/implement` | Make that change from one saved spec file. |

`cofounder` is for the bet, before a build exists. `cto` is for a choice that is expensive to undo. `techlead` is for a bug, a file, or a pull-request-sized change. `implement` writes code.

## Install

Requires Node.js 22.20 or later. From any directory:

```powershell
npx skills add YourFam/agent-personas -g --all
```

`-g` installs into your user profile, so the skills are available in every repository. `--all` installs all four skills for every agent the CLI supports. The command does not change the directory you ran it from, and it does not commit anything.

`npx` first asks to download the `skills` package. That prompt is the CLI, not this repo. Answer `y`. The CLI then clones this repository, finds the four skills, and installs them. On a current CLI that is about 79 agents. Eve and PromptScript are skipped because they have no global skills directory.

What you get:

- One real copy of each skill in `~\.agents\skills\` (`cofounder`, `cto`, `implement`, `techlead`).
- A universal group that uses those copies directly. The summary names Amp, Cline, Codex, Cursor, and Deep Agents, then a `+N more` count.
- A symlink for every other agent, into that agent's own skills folder. The summary names a few, then a `+N more` count.
- A closing line that the skills run with the agent's full permissions. Read them before you rely on them. `implement` can edit files. `cofounder`, `cto`, and `techlead` are written to stay in discussion.

Start a new chat after this finishes. A chat that was already open does not pick up the new skills.

To install all four for specific agents only:

```powershell
npx skills add YourFam/agent-personas -g -y -s '*' -a grok -a cursor -a claude-code -a codex -a github-copilot -a cline
```

Quote `'*'` in PowerShell so the shell does not turn it into filenames.

Leave off `-g` only when you want a copy inside the current repository. That writes `.agents/skills/` and `skills-lock.json` there, and a project skill with the same name shadows the global one for chats opened in that repo.

Later, refresh the global copies with:

```powershell
npx skills update -g
```

## Use them

Open the repository the question is about and start a fresh chat.

**An idea.** `@cofounder` and the pitch. It answers with the bet, what is solid, one gap if there is one, and a position: do this, do a smaller version, or stop. It does not edit files.

**A build decision.** `@CTO` or `@techlead` and the question. Both read the open repository and stay in discussion. When the answer is one buildable change, and **Where** names a file or a pattern already in the repo, the reply ends with a fenced block marked `role: implement-spec`. Save that block as a markdown file. The rest of the reply stays in the chat.

**The change.** In a new chat:

```text
@implement path/to/spec.md
```

`implement` builds only what that file says. A spec that exists only in the chat is not enough. The file needs `role: implement-spec` plus concrete **Outcome**, **Where**, and **Done when**. If the file holds more than one change, name the section in the message.
