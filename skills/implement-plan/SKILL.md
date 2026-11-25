---
name: implement-plan
description: Implement a plan file written by the jira-plan or plan-task skill, one step at a time, with a user review after every step. Use when the user runs /implement-plan, optionally with a Jira ticket number or key, or asks to "implement the plan", "execute the plan", "build plan-MLNEX-706", "start on the plan".
argument-hint: "[jira-ticket-number | MLNEX-<number>]"
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# Implement a plan, step by step

Runs from the root of the repo the plan was written for. Reads `plan-MLNEX-<number>.md`,
implements the steps under `## Implementation steps` in order, and stops after every step for
a user review.

## THE RULE THAT OVERRIDES EVERYTHING

**One step, then stop.** After each step, ask the user to review it. Do not start the next
step until the user explicitly approves the current one. Silence, a question, or a comment is
not an approval. An approval covers one step only, never the steps after it.

Also:
- Implement only what the plan says. No extra refactors, no cleanup, no added features.
- Never guess. If the plan is unclear, or does not match the repo, stop and ask.
- Never edit the plan file, unless the user tells you to.
- Never commit, never change branches, never install or update dependencies.

## Step 1: find the plan

Look only in the current directory, not in subdirectories. The plan file name is
`plan-MLNEX-<number>.md`. Ignore `plan-MLNEX-<number>-review.md` files: those are review
reports, not plans.

- **A number or key was given** (`706`, `MLNEX-706`): read `plan-MLNEX-706.md`. If it does not
  exist, tell the user and stop.
- **Nothing was given**: glob `plan-MLNEX-*.md`.
  - One plan: use it.
  - More than one: list them and ask the user which one.
  - None: tell the user no plan was found and stop.

## Step 2: read and check the plan

Read the full plan, not only the steps. `## Decisions`, `## Out of scope`, and `## Tests` are
constraints on every step.

Stop and tell the user when:
- The plan has no `## Implementation steps` section, or the section is empty.
- `## Open questions` is not empty. Show the questions and ask the user to answer them, or to
  confirm that you can start without the answers. Never resolve one by guessing.

## Step 3: confirm before you start

Show the plan file, the goal, and the numbered steps in one line each:

```
Plan: plan-MLNEX-706.md
Goal: <goal from the plan>

Steps:
1. <step>
2. <step>
...

Start with step 1?
```

Wait for a yes. The user can tell you to start at a later step, for example when earlier steps
are already done. In that case, check in the repo that the skipped steps are really done, and
report what you find before you start.

## Step 4: implement one step

For the current step:

1. Read the files the step names (`files:`) and the code around the change.
2. If the step does not match the repo (a file, function, or table is missing or different
   from what the plan says), stop and report the difference. Ask the user how to continue.
3. Make the change. Follow the conventions the repo already uses.
4. Run the check the step names (`verify:`). If you cannot run it (it needs a migration, an
   install, or a manual action), say so and give the user the command to run.
5. If the check fails, fix it within the scope of this step. If the fix needs a change outside
   this step, stop and ask.

## Step 5: ask for a review

Report the step and stop:

```
Step <n>/<total>: <step title>

Changed:
- `<path>`: <what changed>

Verify: <command or check> -> <result, or "not run: <reason>">
Deviations from the plan: <none, or what and why>

Review this step. Approve to continue with step <n+1>: <next step title>.
```

Then wait.

- **Approved** ("approved", "ok", "lgtm", "continue", "next"): go to the next step.
- **Change requested**: make the change, then ask for a review of the same step again. Repeat
  until the user approves.
- **A question**: answer it, then ask for the approval again. An answer is not an approval.
- **Stop**: stop. Report which steps are done and which are left.

## Step 6: finish

After the user approves the last step:

1. If the plan has a `## Tests` section and the steps did not cover it, ask the user whether
   to write those tests. Treat it as one more step, with its own review.
2. Report:

```
Plan plan-MLNEX-706.md: all <total> steps implemented and approved.

Changed files:
- `<path>`

Not done: <anything skipped, not verified, or left for the user>
```

## Arguments

- `/implement-plan 706`: implement `plan-MLNEX-706.md`
- `/implement-plan MLNEX-706`: same
- `/implement-plan`: find the plan in the current directory

## Writing Guidelines
* Keep your answers short, concise, to the point, and clear
* Do not use unnecessary fluff text, only what is truly needed
* Do not be vague, be specific and explicit, but NOT wordy
* American English. No em-dashes.
