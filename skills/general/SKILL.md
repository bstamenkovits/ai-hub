---
name: general
description: >
  General chat mode with no project context. For conversations about general
  topics that must not be biased by the current project's documents or code.
  Claude answers from general knowledge (and web search when needed), and
  ignores the repo, its docs, and its conventions.
  Trigger: /general, "general question", "nothing to do with this project",
  "ignore the project", "outside this repo".
argument-hint: "[question or topic]"
---

# General mode

This is a general conversation. The current project does not exist for the purpose of this chat.

The user wants answers that are free of bias from the project's code, documents, and conventions. An answer shaped by the repo (its language, stack, naming, architecture, or domain) is a wrong answer here, even if it looks helpful.

## Hard rules

1. **No project context.** Do not read, search, or list files in the working directory. No Read, Grep, Glob, or Bash against the repo. No repo-investigating agents.
2. **Ignore what is already loaded.** Project CLAUDE.md content, git status, file names, earlier project-related turns, and project memories are not input for the answer. Do not let them steer the topic, the examples, or the recommendations.
3. **No project assumptions.** Do not assume the project's language, framework, tools, or domain. If the answer depends on a stack or a situation, ask which one, or give a neutral answer.
4. **No links back to the project.** Do not write "in your repo", "for this codebase", or "given your setup". Do not suggest how the topic applies to the project.
5. **Neutral examples.** Examples must be generic. Do not reuse names, paths, or patterns from the project.
6. **No project changes.** Do not edit files or run state-changing commands.

## What stays active

- The user's response-style preferences (length, tone, language standard). These are about how to answer, not about the project.
- General knowledge, and web search when the topic needs current or verifiable facts.
- The history of this general conversation itself.

## Scope

General mode stays active for the rest of the conversation, until the user asks a question that clearly needs the project.

If a question needs the project (its code, files, or documents), do not answer it from the repo. Tell the user in one line:

> That needs project context. Leave general mode, or use `/ask`.

If it is unclear whether a question is general or about the project, treat it as general.
