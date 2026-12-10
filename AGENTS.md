# AGENTS.md

Guidelines for any AI agent (or human) working in this repository.

## About the project

This is the final project of a DevOps course. The goal is to take an application from source code all the way to a running, monitored deployment. The work covers version control, CI, infrastructure as code (Terraform), configuration management (Ansible), Kubernetes and monitoring. Every part should be reproducible, documented and reviewable through Git.

## Repository structure

```
final-dev/
├── ansible/                     # Playbooks and roles for server configuration
│   └── Readme.md
├── app/                         # Application source code (JavaScript / Node.js) + Dockerfile
│   └── Readme.md
├── ci/                          # CI pipeline definitions (build, test, image push)
│   └── Readme.md
├── docs/                        # Project documentation
│   ├── decisions/               # Architecture Decision Records (ADRs), numbered
│   │   └── 01-git-workflow.md
│   ├── ai-log.md                # Log of AI-assisted work in this repo
│   └── architecture.md          # High-level architecture and data flow
├── github/                      # GitHub templates (PR template)
│   └── pull-request_template.md
├── k8s/                         # Kubernetes manifests (Deployments, Services, etc.)
│   └── Readme.md
├── monitoring/                  # Monitoring and alerting configuration
│   └── Readme.md
├── terraform/                   # Infrastructure as code
│   └── Readme.md
└── AGENTS.md                    # This file
```

Each top-level folder owns one stage of the pipeline. Its `Readme.md` explains what lives there, how to run it and what it depends on. When you add or change something in a folder, update that folder's `Readme.md` in the same change.

## Workflow

Never commit directly to `main`. Every task gets its own branch, named by type and topic, for example `feature/k8s-deployment`, `fix/ci-docker-tag` or `docs/architecture`. The full rules are in `docs/decisions/01-git-workflow.md`, which is the source of truth. Read it before you start.

Keep each change small and focused on one folder or concern. Use clear commit messages in the form `type(scope): short description`, for example `feat(terraform): add dev environment`. When the work is ready, open a Pull Request to `main` and fill in every section of the PR template. A PR is merged only after it has been reviewed and the CI checks pass.

The natural build order is `app` → `ci` → `terraform` → `ansible` → `k8s` → `monitoring`. Before you work on a later stage, make sure the stages it depends on exist and work.

## Expectations

- **Language:** write application code and scripts in plain JavaScript (`.js`), not TypeScript.
- **No secrets in Git:** never commit passwords, tokens, keys, `.env` files or Terraform state. Use environment variables, `.gitignore` and secret managers or Kubernetes Secrets instead.
- **Reproducible:** anyone should be able to clone the repo and run each stage by following its `Readme.md`. Don't depend on manual steps that aren't documented.
- **Decisions are recorded:** any significant technical choice (a tool, a structure, a trade-off) gets a new numbered ADR in `docs/decisions/` (`02-...md`, `03-...md`) that explains the context, the decision and the alternatives considered. Update `docs/architecture.md` when the architecture changes.
- **AI usage is logged:** every AI-assisted task is added to `docs/ai-log.md` with the date, what was asked, what was produced and what a human checked or changed.
- **Verify before finishing:** run or validate what you changed (`terraform validate`, `ansible-lint`, `kubectl apply --dry-run`, tests) and say in the PR how you verified it.
- **Ask when unsure:** if a task is ambiguous or would change something outside its scope, stop and ask instead of guessing.