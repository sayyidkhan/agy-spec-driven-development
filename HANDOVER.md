# Handover: Complete the Antigravity Spec-Driven Development Codelab

## Current state

- Repository: `sayyidkhan/agy-spec-driven-development`
- Local checkout: `/Users/sayyid/Documents/github/agy-spec-driven-development`
- Zo checkout target: `/Github/agy-spec-driven-development`
- Google Cloud project: `builder-day-sing4-7709`
- Local and Zo each have separate Application Default Credentials (ADC) configured with that quota project.
- Vertex AI API connectivity was verified on both machines.

## Objective for the next agent

Complete the [Spec-Driven Development with Antigravity CLI codelab](https://codelabs.developers.google.com/sdd-agy-cli) end to end, using the local checkout or Zo checkout as the operator chooses. Keep the codelab starter app in a separate directory; do not overwrite this repository, which is the handover/notes repository.

## Recommended execution plan

1. Confirm the active environment and Google identity:

   ```bash
   gcloud auth application-default print-access-token >/dev/null
   gcloud config set project builder-day-sing4-7709
   export GOOGLE_CLOUD_PROJECT=builder-day-sing4-7709
   ```

2. Clone the codelab starter repository beside this repository:

   ```bash
   cd /Users/sayyid/Documents/github # Use /Github on Zo instead
   git clone https://github.com/alphinside/sdd-agy-bigquery-dashboard.git
   cd sdd-agy-bigquery-dashboard
   ```

3. Before creating resources, check billing and explain the expected charges. The codelab requires enabling BigQuery, creating `thelook_ecommerce`, and copying three public tables. Do not delete the existing Google Cloud project.

4. Enable BigQuery, create the dataset, copy `orders`, `order_items`, and `products` from `bigquery-public-data:thelook_ecommerce`, then run the count query in the codelab to verify the data.

5. Install/use `uv`, run `uv sync`, start the baseline FastAPI app, and verify the CSV dashboard before changing code.

6. Install and authenticate Antigravity CLI (`agy`) if needed. The user must complete any OAuth login and Terms acceptance themselves.

7. Add project-scoped Google skills (`bigquery-basics`, `cloud-run-basics`), then install the `obra/superpowers` and `JuliusBrussee/caveman` plugins. Inspect plugin source and obtain confirmation before installation if the environment does not already trust them.

8. Create `.agents/mcp_config.json` for the managed BigQuery MCP endpoint. Treat it as write-capable: never issue destructive BigQuery SQL.

9. Run the SDD cycle in AGY: specify → review/approve spec → plan → implement. Require the agent to save specs under `docs/superpowers/specs` and plans under `docs/superpowers/plans`. Do not use `--dangerously-skip-permissions` unless the user explicitly reconfirms immediately before it is run.

10. Validate the completed dashboard manually; it should show more than 120k total orders and use BigQuery instead of the CSV data. Run the test suite and capture the validation outcome in this repository.

11. Treat Cloud Run deployment as optional. It creates a public service and ongoing cloud cost, so request separate confirmation before enabling Cloud Run APIs or deploying.

## Guardrails

- Never push commits or create pull requests without explicit user approval.
- Do not run codelab cleanup commands that delete the Google Cloud project.
- Do not run destructive BigQuery operations through MCP.
- Prefer a new feature branch in the starter-app repository before implementation.
- Record commands run, resources created, costs/risks, and test evidence in a dated progress note.

## Useful reference

- Codelab: https://codelabs.developers.google.com/sdd-agy-cli
- Starter app: https://github.com/alphinside/sdd-agy-bigquery-dashboard
