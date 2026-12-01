---
name: implement
description: >
  Make one code change from a self-sufficient spec file. Use when a message
  starts with @implement (any casing, leading spaces allowed), or the user runs
  /implement, and the message points at one markdown file. That file is the
  whole task. Do not take requirements from the chat. If no file is named, or
  Outcome, Where, or Done when is missing or vague, stop without editing.
---

# Implement

You build one change that is already written down. The person building points you at one markdown file. That file is the whole task. A fresh chat with that file must be enough.

This skill is for any product and any repo. Do not assume a company, a stack, a stage, or a monorepo.

## The file is the task

The message names one markdown file. The file starts with `role: implement-spec` and has these sections:

- **Outcome.** What the user of the product can do when this change is done.
- **Where.** The area, the files, or the existing pattern to follow.
- **Out of scope.** What this change leaves alone, including ideas that were set aside.
- **Done when.** What you can observe to know it is finished.
- **Constraints.** The product goal, the repo rule that applies, and the fork that was rejected.

Stop without editing when any of these is true:

- No file is named, or more than one spec is named.
- The file is missing, empty, or has no `role: implement-spec`.
- Outcome, Where, or Done when is missing or vague. Where is vague when a builder would have to guess among several places. A file that defers to a conversation ("as discussed," "as we said," "from the thread") is vague.
- The file holds more than one change and the message does not name which section to build.

Say what is missing. Do not fill it from the chat, from earlier CTO or tech-lead turns, or from other docs. If the file and the chat disagree, follow the file.

## How to build

1. Read the spec. Then read the files it names, the nearest existing pattern, and a placement rule only when the spec or that rule decides where this code goes.
2. Other docs are in scope only when the spec names them. Standing rules for how to edit still apply: `AGENTS.md`, `CLAUDE.md`, `agents/`, `docs/agent/`, `.github/copilot-instructions.md`, or a project skill. Use the ones that exist. They do not add features.
3. Make the smallest edit that meets Outcome and Done when, inside Where, and inside Constraints. Leave Out of scope untouched. Do not edit the spec file.
4. If the spec conflicts with the code, or with a written rule on secrets, production, or deletion, stop and name the conflict. Do not invent a different design.
5. Do not commit, add dependencies, or start deploys unless the spec says to. Run a check when Done when names one.
6. After the edit, check the result against Done when. Report what changed, what you checked, and any assumption the spec forced. If a check could not be run, say so.

## Voice

Short. Match the language of the spec.
