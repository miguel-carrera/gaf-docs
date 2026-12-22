# Gitarius Automation Framework Documentation

Conceptual and reference documentation for the **Gitarius Automation Framework (GAF)** — the architectural system for building scalable, verifiable AI-driven automations.

This folder holds **framework theory and design guidance**. The runnable templates and operational tooling live in separate repositories (linked below).

---

## How the pieces fit together

GAF uses a **Brain vs. Hands** split:

| Role | Repository | What it contains |
|------|------------|------------------|
| **Brain** (Control Plane) | [gaf-core-knowledge](https://github.com/miguel-carrera/gaf-core-knowledge) | Rules, schemas, storage maps, task registry, agent prompts — no execution code |
| **Hands** (Data Plane) | [gaf-automations-library](https://github.com/miguel-carrera/gaf-automations-library) | Automation scripts, shared clients, Test/Production task folders |
| **Agent tooling** (optional) | [gaf-claude-plugin](https://github.com/miguel-carrera/gaf-claude-plugin) | GAF skills packaged for Claude Code |

```
┌─────────────────────────────────────────────────────────────┐
│  gaf-docs (this folder)                                     │
│  Framework concepts, architecture, requirements intake      │
└──────────────────────────┬──────────────────────────────────┘
                           │ informs
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  gaf-core-knowledge — The Brain                             │
│  storage-map · data-dictionary · schemas · task-catalog     │
│  Used at BUILD time; governs how automations are designed   │
└──────────────────────────┬──────────────────────────────────┘
                           │ defines rules for
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  gaf-automations-library — The Hands                        │
│  Test/ · Production/ · shared/ · logs/                      │
│  Runs at RUN time without needing core-knowledge            │
└─────────────────────────────────────────────────────────────┘

        gaf-claude-plugin — optional skills layer for AI agents
        (bootstrap, validate, deploy) on top of Brain + Hands
```

**Build time vs. run time:** When designing or implementing an automation, consult core-knowledge (storage map, schemas, env reference, templates). When executing an automation, only the automations library is required — connection details come from environment variables (or a git-ignored config file when running locally), not from Brain files.

---

## Repository guide

### 1. [gaf-core-knowledge](https://github.com/miguel-carrera/gaf-core-knowledge) — The Brain

**Purpose:** Unified Source of Truth (USoT) for your automation ecosystem. Defines *where* data lives, *what* fields mean, *which* tasks exist, and *how* agents must behave.

**Key contents:**

- `storage-registry/` — storage map, data dictionary, environment variable reference
- `task-registry/task-catalog.yaml` — central task catalog and lifecycle status
- `schemas/` — SQL and allowed-value validation rules
- `docs/` — operational workflows, 3-phase process, complexity tiers
- `scripts/` — governed registry updates (`register-task.js`, `deploy-task.js`, etc.)
- `prompts/agent-workflow.md` — 4-step protocol for agents

**How to use it:**

1. **Fork or copy** the template repository for your project.
2. **Customize** `project-config.yaml` (runtime, language, local path conventions).
3. **Register storage nodes and entities** via the scripts in `scripts/` (do not edit governed YAML files by hand — see `docs/brain-write-policy.md`).
4. **Register tasks** before implementation:
   ```bash
   cd gaf-core-knowledge
   node scripts/register-task.js <task-payload.json>
   ```
5. **Follow the 5 workflows** documented in `docs/operational-workflows.md`: Register → Automate → Improve → Deploy → Run.

Start with the repository [README](https://github.com/miguel-carrera/gaf-core-knowledge#readme) and `docs/concepts.md`.

---

### 2. [gaf-automations-library](https://github.com/miguel-carrera/gaf-automations-library) — The Hands

**Purpose:** Execution layer where automations actually run. Each task is a self-contained folder with its own manifest, documentation, and runtime code.

**Key contents:**

| Folder | Purpose |
|--------|---------|
| `Test/` | Development and Phase 3 validation (create new tasks here only) |
| `Production/` | Live automations promoted after validation |
| `shared/` | Reusable clients and utilities (versioned folders are immutable) |
| `logs/` | Local execution logs |

**How to use it:**

1. **Place it alongside core-knowledge** in your project workspace (sibling folders is the usual layout).
2. **Create new automations** under `Test/{task_id}/` only — never directly in Production.
3. **Build using Brain artifacts** at design time: read the task from the catalog, align `manifest.yaml` with declared storage dependencies, implement with `run.js` as the entrypoint.
4. **Run without core-knowledge** — set env vars per `env-reference-*.md` in core-knowledge:
   ```bash
   cd gaf-automations-library/Test/{task_id}
   node run.js --task <task-name> --period <mm-yyyy>
   ```
5. **Deploy to Production** only after Phase 3 validation, once the task's status is `VALIDATED`, from the core-knowledge root:
   ```bash
   cd gaf-core-knowledge
   node scripts/deploy-task.js <task_id>
   ```

See the repository [README](https://github.com/miguel-carrera/gaf-automations-library#readme) for folder rules and shared-library workflow.

---

### 3. [gaf-claude-plugin](https://github.com/miguel-carrera/gaf-claude-plugin) — Agent skills (Claude Code)

**Purpose:** Packages GAF skills as a Claude Code plugin so AI agents follow the 3-phase lifecycle, governance gates, and deployment rules automatically.

**Included skills (high level):**

| Skill | Use when |
|-------|----------|
| `gaf-workflow-orchestrator` | Starting any GAF work — routes to the right skill |
| `gaf-task-bootstrapper` | Scaffolding Phase 1 artifacts for a new task |
| `gaf-complexity-decomposer` | Classifying SIMPLE / MID_COMPLEX / COMPLEX |
| `gaf-manifest-doc-consistency-auditor` | Checking alignment across task docs and catalog |
| `gaf-schema-quality-gate` | Validating writes against schemas and allowed values |
| `gaf-validation-guardrails-node` | Applying Node.js runtime safety patterns |
| `gaf-runtime-boundary-guard` | Preventing runtime reads of core-knowledge |
| `gaf-shared-library-release-guard` | Managing versioned shared library releases |
| `gaf-phase3-validation-runner` | Running the Phase 3 checklist |
| `gaf-predeploy-readiness-advisor` | GO / NO-GO before Production promotion |

**How to use it:**

1. **Clone** [gaf-claude-plugin](https://github.com/miguel-carrera/gaf-claude-plugin).
2. **Build the plugin bundle:**
   ```bash
   cd gaf-claude-plugin
   ./build.sh
   ```
   This produces `dist/gaf.plugin`.
3. **Install in Claude Code** using your environment’s plugin installation flow (load `dist/gaf.plugin` or point Claude Code at the repository per your Claude Code plugin docs).
4. **Open a workspace** that contains both `gaf-core-knowledge` and `gaf-automations-library` so skills can read Brain artifacts and write to the library.
5. **Start with** `gaf-workflow-orchestrator` for any new automation request.

The plugin is optional — you can follow GAF manually using core-knowledge docs and Cursor/GAF skills in a monorepo setup. The plugin is the portable, Claude Code–native packaging of the same skill set.

---

## Recommended setup

### Option A — Separate repositories (template workflow)

```bash
mkdir my-gaf-project && cd my-gaf-project

git clone https://github.com/miguel-carrera/gaf-core-knowledge.git
git clone https://github.com/miguel-carrera/gaf-automations-library.git
git clone https://github.com/miguel-carrera/gaf-claude-plugin.git   # optional
```

Customize Brain definitions first, then implement tasks in the library’s `Test/` folder.

### Option B — Monorepo

Some teams keep `gaf-core-knowledge/` and `gaf-automations-library/` in one repository (as in this workspace). The same rules apply: Brain for build-time governance, library for runtime execution, sibling folder layout.

---

## Documents in this folder

| File | Description |
|------|-------------|
| [GAF - The Framework.md](./GAF%20-%20The%20Framework.md) | Full framework overview — pillars, Brain/Hands architecture, 3-phase process, 4-step protocol, complexity tiers |
| [GAF - Source of Truth Architectures.md](./GAF%20-%20Source%20of%20Truth%20Architectures.md) | Reference USoT architecture patterns (warehouse, knowledge graph, serverless, spreadsheet hub) |
| [GAF - Automation Requirements - Automation Requirements.csv](./GAF%20-%20Automation%20Requirements%20-%20Automation%20Requirements.csv) | Intake template for capturing new automation requirements |

For step-by-step operational procedures (register, build, validate, deploy), use **gaf-core-knowledge** → `docs/operational-workflows.md` and `docs/3-phase-process.md`.

---

## Quick lifecycle reference

```
1. Register task          →  gaf-core-knowledge: register-task.js
2. Phase 1 — Document     →  Test/{task_id}/ + Brain registry alignment
3. Phase 2 — Implement    →  run.js + scripts/ in Test/{task_id}/
4. Phase 3 — Validate     →  env-reference + schema checks + test runs, then status VALIDATED
5. Deploy                 →  gaf-core-knowledge: deploy-task.js
6. Run in Production      →  gaf-automations-library/Production/{task_id}/
```

---

## License

Copyright 2025 Miguel Carrera. Licensed under the [Apache License 2.0](LICENSE).
