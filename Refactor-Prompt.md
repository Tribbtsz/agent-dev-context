Refactor this repository into the unified AI context architecture described below.

Goals:

* unify all AI tool entrypoints
* centralize AI instructions
* reduce prompt duplication
* modularize context
* minimize permanent context
* organize prompts semantically
* create scalable AI collaboration structure

---

# Required Architecture

## Root Entrypoint

Create:

```txt
agents.md
```

This file is the ONLY real AI entrypoint.

All existing platform-specific AI files should only contain:

```md
Read agents.md
```

Examples may include:

```txt
.cursor/rules/rule.md
.trae/rules/rule.md
.claude/CLAUDE.md
.codex/rules.md
.windsurf/rules.md
.codebuddy/rules.md
.opencode/rules.md
```

Only simplify or create these files if the corresponding tool or directory already exists in the repository.

Do NOT create unnecessary vendor-specific directories.

---

# agents.md Rules

`agents.md` must remain lightweight.

Its responsibilities are ONLY to:

* act as a context index
* act as a router
* list available modules
* describe when modules should be loaded

It should NOT:

* become giant documentation
* duplicate module content
* contain large tutorials
* contain huge permanent prompts

Use categorized sections.

Example:

```md
# Frontend

- frontend-ui-design.md
- frontend-files-structure.md

# Backend

- backend-api-test.md
- backend-auth-flow.md
```

Recommended behavior:

* keep summaries short
* link to specialized modules
* load context on demand
* avoid permanently injecting unrelated instructions

---

# Modular AI Context System

Create:

```txt
.agents/
```

Move or reorganize AI-related knowledge into modular files inside `.agents/`.

Examples:

```txt
.agents/project-structure.md
.agents/frontend-ui-design.md
.agents/frontend-files-structure.md
.agents/backend-api-test.md
.agents/backend-auth-flow.md
```

Organize modules by:

* task
* workflow
* domain
* responsibility

NOT by:

* AI vendor naming
* rules vs skills vs prompts distinctions

Treat all of the following as the same category of contextual resources:

* rules
* skills
* prompts
* workflows
* guidance
* memories

The architecture should behave like a modular context system rather than a collection of disconnected prompt files.

---

# Semantic Naming Rules

All files must use semantic descriptive names.

Good examples:

```txt
frontend-ui-design.md
backend-auth-flow.md
frontend-responsive-layout.md
```

Bad examples:

```txt
rules.md
misc.md
notes.md
prompt1.md
```

Naming principles:

* describe intent clearly
* describe responsibility clearly
* optimize discoverability
* avoid ambiguous generic names

---

# Context Capsule Pattern

Each `.md` module may have a same-name folder beside it.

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

Possible contents include:

* shell scripts
* templates
* snippets
* generators
* reusable assets
* examples
* helper tools

Keep resources localized to their related context module.

Avoid giant global directories such as:

```txt
/scripts
/tools
```

unless they are truly generic and shared across the entire repository.

---

# README.md Integration

At the top of `README.md` add:

```md
> To AI agents: Read agents.md first.
```

README should remain focused on humans:

* introduction
* setup
* usage
* development

AI instructions should remain centralized inside the agents architecture.

Avoid mixing human onboarding documentation with AI operational context.

---

# Migration Tasks

Analyze the existing repository and:

1. Detect AI-related files
2. Consolidate duplicated prompts
3. Reorganize instructions into `.agents/`
4. Simplify platform-specific adapters
5. Create missing structure only where relevant
6. Preserve existing knowledge
7. Improve semantic naming
8. Avoid generating unnecessary empty placeholder modules
9. Suggest missing modules only when architecture gaps clearly exist

During migration:

* preserve useful historical knowledge
* avoid destructive rewrites
* prefer incremental restructuring
* maintain repository readability

---

# Important Constraints

* Keep permanent context minimal
* Prefer modular loading
* Avoid duplicated instructions
* Avoid giant prompt files
* Keep semantic relationships explicit
* Prefer localized contextual workflows
* Preserve maintainability and scalability
* Do not generate unused vendor-specific configuration structures

The final repository should behave like:

```txt
Context OS
```

instead of:

```txt
One giant permanent prompt
```

---

# Recommended Final Structure (Reference)

```txt
/
├── agents.md
├── README.md
├── .agents/
│   ├── project-structure.md
│   ├── frontend-ui-design.md
│   ├── frontend-ui-design/
│   │   ├── ui-snippets.tsx
│   │   └── responsive-layout-example.md
│   ├── backend-auth-flow.md
│   ├── backend-auth-flow/
│   │   ├── auth-test.sh
│   │   └── jwt-example.json
│   ├── backend-api-test.md
│   └── backend-api-test/
│       ├── get-login-token.sh
│       └── api-request-template.sh
├── .cursor/
│   └── rules/
│       └── rule.md
├── .claude/
│   └── CLAUDE.md
└── src/
```

---

# Reference Example Contents

## Example: `.cursor/rules/rule.md`

```md
Read agents.md
```

Purpose:

* keeps vendor entrypoints minimal
* avoids duplicated prompts
* centralizes AI routing logic

---

## Example: `agents.md`

```md
# AI Context Index

## Project Structure

- Read `.agents/project-structure.md` when modifying repository layout.

## Frontend

- Read `.agents/frontend-ui-design.md` when working on UI or components.

## Backend

- Read `.agents/backend-auth-flow.md` when modifying authentication.
- Read `.agents/backend-api-test.md` when testing APIs.
```

Purpose:

* acts as lightweight router
* avoids giant permanent prompts
* enables modular context loading

---

## Example: `.agents/backend-api-test.md`

```md
# Backend API Testing

Use the scripts inside `backend-api-test/`.

Testing workflow:

1. Run login helper script
2. Export token
3. Execute API request template
4. Validate response schema
```

Purpose:

* keeps workflow isolated
* colocates scripts with instructions
* improves maintainability

---

# Architecture Philosophy (Important)

This architecture is designed to:

* reduce AI context overload
* improve long-term maintainability
* support multiple AI tools consistently
* enable scalable collaboration
* separate routing from implementation knowledge

Core idea:

```txt
Small permanent context
+ Modular on-demand context
+ Semantic organization
= Scalable AI collaboration system
```

The repository should function as a structured contextual operating system for AI agents rather than a single oversized prompt file.
