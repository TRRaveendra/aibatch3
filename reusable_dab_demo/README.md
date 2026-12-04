# reusable_dab_demo

A reusable Declarative Automation Bundle (DAB) that deploys **one set of files to two different workspaces** with only the `--target` flag changing:

* **`dev`** → Workspace A (development). `mode: development` prefixes deployed resource names with `[dev <user>]`, pauses schedules, and tags resources, so many developers can safely share the workspace.
* **`staging`** → Workspace B (destination). `mode: production` uses real names, keeps the schedule active, and requires explicit `root_path` plus confirmation prompts on deploy/destroy.

The deployed asset is a single job, `etl_daily_job`, whose notebook task reads a Unity Catalog source table, aggregates it, and writes a Delta table — on serverless compute (no cluster config at all). The same notebook and job YAML work in every workspace because all environment-specific values flow through **bundle variables** and **CLI profiles**.

## Layout

```text
reusable_dab_demo/
├── databricks.yml              # bundle name, variables, dev/staging targets
├── resources/
│   └── etl_job.job.yml         # the job: notebook task, hardening, schedule
└── src/
    └── etl_notebook.ipynb      # task payload: UC read → aggregate → Delta write
```

* `databricks.yml` — the entry point. Declares `include: resources/*.yml`, the bundle-level variables, and the two targets. **Never edit environment-specific values here for a single deploy** — use `--var` or a target override instead.
* `resources/etl_job.job.yml` — resource definitions live in their own files so the root file stays about targets and variables. Paths inside `resources/*.yml` are relative to the **bundle root** (hence `../src/...`).
* `src/etl_notebook.ipynb` — must be a real notebook (`.ipynb`), not a `.py` file: `notebook_task` only accepts notebooks. It defines `catalog`/`schema` widgets with fallback defaults, so it also runs interactively; the job's `base_parameters` override them in job runs.

## How values flow

```text
variables (databricks.yml)
  catalog_name (default: main)
  schema_name  (default: dab_demo_dev, staging override: dab_demo_staging)
  cluster_node_type_id (default: i3.xlarge — only used if you switch to classic job compute)
        │
        ▼  resolved per target at deploy time
job base_parameters (resources/etl_job.job.yml)
  catalog: ${var.catalog_name}
  schema:  ${var.schema_name}
        │
        ▼  passed to the task
notebook widgets (src/etl_notebook.ipynb)
  dbutils.widgets.get("catalog") / get("schema")
```

Workspace **hosts are not variables**: the CLI resolves target authentication *before* interpolating variables, so `${var.*}` in `workspace.host` fails with `cannot resolve bundle auth configuration`. Each target instead names a CLI profile (`workspace-a` / `workspace-b`) in `~/.databrickscfg`, which also keeps hosts and tokens out of the bundle files entirely.

## One-time setup

```bash
# CLI auth for both workspaces (OAuth U2M; PAT or service-principal OAuth also work)
databricks auth login --host https://<workspace-a-url> --profile workspace-a
databricks auth login --host https://<workspace-b-url> --profile workspace-b

# Verify which credentials the CLI will use (token stays masked):
databricks auth describe --profile workspace-a
```
CI/unattended alternative: export `DATABRICKS_HOST` plus `DATABRICKS_CLIENT_ID` / `DATABRICKS_CLIENT_SECRET` (or `DATABRICKS_TOKEN`), or generate a matching `~/.databrickscfg` on the runner from masked secrets.

## Full lifecycle

```bash
# 1. Validate both targets before touching anything
databricks bundle validate --strict --target dev
databricks bundle validate --strict --target staging

# 2. Deploy to Workspace A, then to Workspace B — SAME files, only the flag changes
databricks bundle deploy --target dev
 databricks bundle deploy --target staging    # asks for confirmation (production mode)

# 3. Run (uses the resource KEY, not the display name)
databricks bundle run --target dev etl_daily_job
databricks bundle run --target staging etl_daily_job
# Ad-hoc parameter override:
databricks bundle run --target staging etl_daily_job --notebook-params catalog=main,schema=dab_demo_staging

# 4. Inspect what is deployed
databricks bundle summary --target dev

# 5. Tear down (removes deployed resources; UC tables created by runs remain)
databricks bundle destroy --target dev
```

## Hardening built in

* Task `timeout_seconds: 1800` — fails fast instead of hanging
* Task `max_retries: 1` with a 60s interval — survives transient Unity Catalog hiccups
* `max_concurrent_runs: 1` — no overlapping runs overwriting the same target table
* Idempotent notebook: `CREATE ... IF NOT EXISTS`, guarded seed insert, `overwrite` write — safe to rerun any number of times

## Production checklist (before using `staging` for real)

* Uncomment `run_as` in the `staging` target and point it at a **service principal** with only the permissions it needs (job runs should not depend on who deployed them)
* Uncomment `email_notifications` in `resources/etl_job.job.yml` and set a real recipient
* Consider a fixed, non-user `root_path` for team-shared staging deployments

## Verified behavior (2026-12-04, CLI v1.28.0)

* `bundle validate --strict` passes for both `dev` and `staging`
* `bundle deploy --target dev` + `bundle run --target dev etl_daily_job` → run SUCCEEDED; `main.dab_demo_dev.events_source` = 5 rows, `main.dab_demo_dev.events_daily` = 4 rows (one per date × region)
