# Unified AI Context Architecture

## Goal

Modern AI coding tools have too many fragmented entrypoints:

* Claude
* Cursor
* Windsurf
* Codex
* OpenCode
* Trae
* CodeBuddy
* Roo
* Cline
* etc.

Each tool introduces its own:

* rules
* skills
* prompts
* memories
* instructions
* agent files

This easily causes:

* duplicated prompts
* conflicting rules
* context pollution
* maintenance difficulty
* inconsistent AI behavior

The solution is:

> Use ONE unified entrypoint and ONE unified context architecture.

---

# Core Principles

## 1. Single Entrypoint

All AI tools should point to the same file:

```txt
AGENTS.md
```

Examples:

```txt
.cursor/rules/rule.md
.trae/rules/rule.md
.claude/CLAUDE.md
.codex/rules.md
.windsurf/rules.md
.codebuddy/rules.md
.opencode/rules.md
```

Content:

```md
Read AGENTS.md
```

Platform-specific files should stay extremely small.

They are only adapters.

---

# 2. AGENTS.md Must Stay Thin

`AGENTS.md` is NOT a giant permanent prompt.

It should only act as:

* context index
* router
* instruction directory

Avoid:

* huge documentation
* repeated explanations
* large tutorials
* duplicated prompts
* long permanent context

The goal is:

> Minimal always-loaded context.

---

# 3. Unified Modular Prompt System

All detailed AI instructions should live inside:

```txt
.agents/
```

Inside `.agents/`:

* rules
* skills
* prompts
* workflows
* guidance
* memories
* architecture notes

are treated as the same type of resource.

Because fundamentally they are all:

* prompts
* constraints
* instructions
* context

There is no need to artificially separate them by platform terminology.

The repository should organize them by:

* task
* domain
* workflow
* responsibility

instead of:

* AI vendor naming
* tool-specific abstractions

---

# 4. Semantic Naming

File names must clearly describe:

* purpose
* scope
* domain
* task

Good examples:

```txt
frontend-ui-design.md
frontend-files-structure.md
frontend-responsive-layout.md
backend-api-test.md
backend-auth-flow.md
project-structure.md
deployment-cloudflare.md
```

Bad examples:

```txt
rules.md
misc.md
notes.md
prompt1.md
```

File names themselves are part of the prompt system.

---

# 5. Context Capsule Pattern

Each `.md` document may have a same-name folder beside it.

Example:

```txt
backend-api-test.md
backend-api-test/
```

The same-name folder stores topic-related executable assets.

Examples:

```txt
backend-api-test/
  get-login-token.sh
  api-request-template.sh
  test-user.json
```

Folder contents may include:

* shell scripts
* templates
* snippets
* generators
* helper tools
* examples
* reusable assets

This creates a complete context capsule:

```txt
topic
=
documentation
+
workflow
+
scripts
+
templates
+
reusable assets
```

This structure is preferred over large global:

```txt
/scripts
/tools
```

directories because:

* context stays localized
* AI can associate related resources more easily
* maintenance becomes simpler
* prompt pollution is reduced
* semantic relationships stay explicit

---

# 6. AGENTS.md Example

```md
# AI Context Index

Read documents ONLY when relevant to the current task.

## Project

- project-structure.md
  Project architecture and module organization

## Frontend

- frontend-ui-design.md
  UI consistency, design system, variables, spacing, colors, animations

- frontend-files-structure.md
  Frontend file/folder conventions and component organization

- frontend-responsive-layout.md
  Responsive design rules and layout constraints

## Backend

- backend-api-test.md
  API testing workflow and test conventions

- backend-auth-flow.md
  Authentication architecture and token flow

## Deployment

- deployment-cloudflare.md
  Deployment and infrastructure workflow
```

---

# 7. README.md Integration

AI tools may sometimes read `README.md`.

At the top of README:

```md
> To AI agents: Read AGENTS.md first.
```

README should remain focused on ( for real people ):

* project introduction
* setup
* development
* usage

AI-specific instructions should stay centralized in the agents system.

---

# Final Philosophy

This architecture treats the repository as:

```txt
Context OS
```

instead of:

```txt
One giant permanent prompt
```

Structure:

```txt
AGENTS.md        -> Context router/index
.agents/         -> Modular AI knowledge system
.agents/<same-name folders> -> Topic-related executable assets
README.md        -> Human project documentation
```

The architecture prioritizes:

* low prompt duplication
* low context pollution
* modular loading
* semantic organization
* maintainability
* platform independence
* scalable AI collaboration
* localized contextual workflows

The repository should scale by:

* adding new context modules
* adding new same-name workflow folders
* keeping permanent context minimal

instead of continuously expanding a single giant prompt file.
