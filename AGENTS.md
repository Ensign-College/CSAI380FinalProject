# Repository Instructions: CSAI 380 Exercise Authoring

This repository contains prototype Skill Practice assignments for CSAI 380 (AI Operations on GKE/GCP with Terraform and GitHub Actions). Follow these rules for all work in this repo.

These rules apply to **every agent and person** working in this repository (Claude Code, GitHub Copilot, Codex, Gemini, Cursor, and others). `AGENTS.md` is the single source of rules: `CLAUDE.md`, `GEMINI.md`, and `.github/copilot-instructions.md` only point here. Change rules in this file, never in those pointers.

## Core policy: tested or not done

- **We only publish exercises that we have tested and verified actually work.** An exercise is not done until every command, manifest, Terraform configuration, workflow, and DAG in it has been executed successfully against a real GKE/GCP environment.
- Every assignment file (`N.4-*.md`) must carry a status banner immediately below its title:
  - `🚧 DRAFT — not yet tested end-to-end` — instructions written, verification pending.
  - `✅ VERIFIED <YYYY-MM-DD>` — every step executed successfully; include the date and a generic description of the environment (for example, "Vocareum-provided GCP project, student-created GKE Autopilot cluster in us-east1").
- Never flip a banner to VERIFIED without actually running the steps. Never remove a DRAFT banner as part of an unrelated edit.
- When an exercise changes, its status reverts to DRAFT until the change has been tested.
- **You must test every change after making it.** After you edit an exercise, its starter files, or its solutions, execute the changed steps (and any later steps that depend on them) against a real GKE/GCP environment before you consider the change done. Leaving a changed exercise untested in DRAFT is not a substitute for testing it.
- If the re-test passes, update the banner to `✅ VERIFIED <YYYY-MM-DD>` with a generic environment description. If you cannot run the test (for example, missing credentials or quota), say so explicitly, leave the banner at DRAFT, and note what still needs to be tested.

## Test environment and procedure

Testing is how an exercise earns `✅ VERIFIED`. Every agent and person working in this repository follows this procedure.

**1. Before editing, check that you can test.** Run the preflight below. If any tool is missing, a credential fails, or no test project is set, **stop and ask the user** before making changes.

```bash
gcloud --version && terraform version && kubectl version --client && docker version && helm version
gcloud config get-value project          # confirm with the user that this is the project to test in
gcloud auth print-access-token >/dev/null && echo "gcloud auth OK"
gcloud auth application-default print-access-token >/dev/null && echo "Terraform (ADC) auth OK"
```

**2. Test environment: work the way a student does.**

Each student receives their own unique GCP project from Vocareum and creates their own GKE Autopilot cluster in 1.4. Test the same way:

- **Never assume a GCP project ID or cluster name.** Don't use one remembered from an earlier session, a status banner, or teacher notes. Ask the user which Vocareum-provided (or equivalent instructor) project to test in, and confirm it with `gcloud config get-value project`.
- **Never write a real project ID, cluster name, account, or billing ID** into exercises, starter files, teacher notes, or these rules. These repositories are public. Use placeholders such as `<your-project-id>` and `<cluster-name>`.
- **Region:** `us-east1`, the student default.
- **Cluster:** use a cluster created with the 1.4 Part One commands. Ask the user whether an existing test cluster may be reused; otherwise create a **temporary** one (for example `verify-<YYYYMMDD>`) and delete it when you finish.
- **Login:** `gcloud auth login` and `gcloud auth application-default login`.
- Run each exercise in its own verification namespace (for example `verify-1-4`, `verify-stedi`), never in `default`.

**3. Run the changed steps exactly as written for students,** plus every later step that depends on them. Use the student-facing commands and starter files, replacing only `<angle-bracket>` placeholders. If an exercise has a test script (`scripts/verify-N.N.sh`), run it; when you verify an exercise by hand, consider adding one.

**4. Record the result.** On success, update the status banner to `✅ VERIFIED <YYYY-MM-DD>` with a generic environment description (no project IDs or cluster names), update the `README.md` table, and add any new gotchas to the teacher notes. On failure, fix and re-test. If you could not test, leave DRAFT and state in your final message what still needs testing.

**5. Clean up.** Delete temporary clusters and verification resources, or scale verification namespaces to zero, unless the user asks to keep them.

**6. Don't push or merge untested changes** to `main` in this repository or the starter repos; ask the user first.

## Starter files

- Every file an exercise tells students to use, copy, or complete **must exist in this repository** under `starter/`, which mirrors the layout of the student repository:
  - `starter/terraform/` — Terraform for student-scoped resources (namespace, Artifact Registry, GCS bucket)
  - `starter/k8s/` — Kubernetes manifests (`stateful/`, `kafka/` subdirectories per week)
  - `starter/helm/` — Helm values files (Airflow, Kafka)
  - `starter/dags/` — Airflow DAGs
  - `starter/app/` + `starter/Dockerfile` — the sample application students containerize
  - `starter/.github/workflows/` — GitHub Actions workflows (kept under `starter/` so they do not execute in this repo)
- Placeholders students must replace are written as `<angle-brackets>` (e.g., `<practice-namespace>` for the skill-practice namespace and `<project-namespace>` for the block-project namespace); TODOs students must implement are marked `# TODO(student):`.
- When an exercise references a starter file, link it by repo-relative path so the reference can be verified.

## Security rules for starter content

- **Never touch the `default` namespace.** In an instructor or shared cluster it may hold real (non-exercise) workloads and data. All exercise and verification resources live in dedicated namespaces (e.g., the student's username namespace, `verify-stedi`); never deploy to, scale, or delete anything in `default`.
- Never commit credentials, service-account keys, tokens, or `.tfstate` files — the starter `.gitignore` must cover these.
- Secrets in manifests must use `secretKeyRef` / GitHub Actions secrets; never inline passwords, even as examples.
- Anything insecure-by-design for teaching (single-node MySQL, public load balancer) must say so explicitly in the exercise text.

## Teacher notes and solutions

- Instructor solutions and teacher notes live on the `solutions` branch (not on `main`), under a `solutions/` directory — one subdirectory per exercise: `solutions/N.5/README.md`.
- When an exercise is finished (tested and verified), write teacher notes on the `solutions` branch.
- Each solutions README must include:
  - **Solutions** — the completed commands, manifests, code, or configuration for every student-facing step, including completed versions of any `# TODO(student)` stubs.
  - **Gotchas** — pitfalls students may encounter, discovered during verification testing (e.g., Apple Silicon images crashing on amd64 nodes, GCE quota scale-up failures, chart key renames), each with its symptom and fix.
- Keep solutions out of `starter/` and off `main` — students receive starter files, not solutions.

## The STEDI application

- Students get the STEDI application from the public [STEDI-Balance/stedi-web](https://github.com/STEDI-Balance/stedi-web) repository (1.5 step 2). Test exercises against that code, not a private copy. It is the source of truth for environment variable names (`REDIS_HOST`, `REDIS_PASSWORD`, `KAFKA_BROKER`, `KAFKA_RISK_TOPIC`), the `/simulation` toggle endpoints, the listening port (4567), and deployment patterns (`app.yaml`).
- When authoring or changing exercises that involve the STEDI codebase — which image students deploy, what parts of stedi-web get copied into `starter/`, how it participates in a given week's project stage — **prompt the user for a decision** rather than assuming. Its code and configuration may change independently of this repo.

## AI Ops dual thread

Every assignment must reinforce **AI Ops in both senses**, each week:

- **(a) Use an agent to do the ops** — how students can use an AI agent (and agent loops: prompt → inspect → verify against the real system → re-prompt) to help with that week's steps, with the standing rule that students verify agent output before acting on it and are accountable for everything they apply.
- **(b) Build infrastructure that AI operations run on** — why that week's skill matters for infrastructure that supports AI operations (model serving, feature stores, training/data pipelines, real-time scoring, feature staleness, etc.).

Mechanically, each assignment carries:

- An `## AI Ops in This Assignment:` section between `## Purpose:` and `## Instructions:` covering both senses with week-specific content.
- A required **AI Ops reflection** in the week's evidence file: one verified agent-assisted step (prompt, output, verification) plus a week-specific AI-relevance question.
- Rubric coverage: the AI Ops reflection is graded inside the third criterion.

New or revised assignments must keep all three elements.

## Conventions

- Assignments follow the W26 Canvas template: `# N.4 Title`, `## Purpose:`, `## AI Ops in This Assignment:`, `## Instructions:`, `## Grading` with a 15-point rubric (three criteria at 5/3/1/0).
- All student work is submitted as a GitHub repository link; exercises must keep the IaC + GitHub Actions thread consistent week to week.
- Flat file naming in repo root: `N.4-<slug>.md`.
