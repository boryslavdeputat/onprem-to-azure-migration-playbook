# 2027 update: CAF waves revisited for AI readiness

This update extends the existing playbook in `docs/CAF_ALIGN.md`, `docs/ASSESSMENT.md`, `docs/LANDING_ZONE.md`, `docs/MIGRATION_TOOLS.md` and `docs/CUTOVER.md`. It does not replace them. It adds the gates that matter in 2027, when most workloads arriving in Azure are expected to feed, call, or become AI workloads within a year of landing.

## 1. CAF waves revisited for AI readiness

The original wave logic in this repo is still sound: assess, land, migrate in waves, cut over with a freeze and rollback criteria. What changes in 2027 is wave ordering.

Actionable changes:

- Re-score every workload in `templates/workload-assessment.md` with two new fields: AI consumer (which model, copilot, or agent will use this system) and AI producer (does this system generate data that a model will train on, index, or retrieve from). Add both fields before wave planning, not after migration.
- Wave 0 is now platform only: hub-spoke or Virtual WAN, Entra ID federation, Policy and Defender baselines from `docs/LANDING_ZONE.md`, plus the AI landing zone controls in section 3 below. No application wave starts until Wave 0 passes its policy compliance check.
- Wave 1: identity, data sources, and integration systems that AI workloads depend on. Wave 2: the applications themselves. Wave 3: AI workloads that consume migrated data. Do not invert Waves 1 and 3 to hit a demo date.
- Exit criterion per wave: dependency visualization from `docs/ASSESSMENT.md` shows no unresolved calls back to on-prem systems that were supposed to retire in that wave.

## 2. Data readiness gate before AI waves

A migrated database is not automatically AI-ready data. Before any workload enters an AI wave, it must pass this gate. Record the result in the workload assessment template.

Checklist:

- Classification: every table, file share, and blob source migrated with Azure Migrate or Database Migration Service has a sensitivity label that matches the Data sensitivity field in the assessment template. Unlabelled data blocks the wave.
- Quality: owner named for each data source, freshness SLA in hours, and a known list of duplicates, null-heavy columns, and stale records. If no owner will sign, the data can migrate for application use but cannot be indexed for retrieval or used for fine-tuning.
- Lineage and consent: source system, retention period, and any consent or residency limit are written down. Data that cannot legally or contractually be sent to a model endpoint stays out of prompts, indexes, and training sets.
- Shape for retrieval: documents have stable IDs, timestamps, and access control lists that can be mapped to Entra ID groups. If access control cannot be mapped, retrieval will leak or hide data, so fix it on-prem or during migration, not after go-live.
- Gate decision: pass, pass for application use only, or fail. The migration lead and the data owner both sign. No verbal passes.

## 3. Landing zone for AI workloads

Extend the platform landing zone in `docs/LANDING_ZONE.md` with a separate application landing zone for AI workloads, in its own subscription under the existing management group structure.

Actionable setup:

- GPU quota lead times: request GPU and AI service quota in the target region at wave planning time, not at build time. Quota approvals and capacity in popular regions can take weeks. File the request with the expected model, context size, and peak tokens or GPU hours, keep the approval ticket linked in the wave plan, and re-check quota one week before cutover.
- Private endpoints for model endpoints: Azure OpenAI, Azure AI Search, and any hosted model endpoint get private endpoints inside the spoke virtual network, with public network access disabled. DNS zones for each service are linked to the hub, following the hub-spoke pattern already in this repo. No model call should leave the virtual network to a public endpoint.
- Identity: workloads call model endpoints with managed identity, not stored keys. Keys, if used for a short pilot, live in Key Vault with rotation set and an expiry date on the pilot.
- Guardrails as platform, not per app: content filtering, logging of prompts and completions to a central Log Analytics workspace, and Policy rules that deny public AI endpoints are set once in the platform subscription and inherited. Individual app teams do not opt out.
- Egress control: route AI spoke egress through the hub firewall so calls to external model APIs are visible, logged, and can be blocked by policy.

## 4. AI-assisted discovery and assessment

Use AI tooling to speed up the assessment work in `docs/ASSESSMENT.md`, but keep humans accountable for the disposition decision.

Actionable practice:

- Feed Azure Migrate inventory, dependency visualization exports, and CMDB data into an assistant to draft the first pass of each workload assessment: proposed disposition (rehost, replatform, modernize, retire), likely Azure target services, and missing information. A named engineer reviews and edits every draft before it enters wave planning.
- Ask the assistant to cluster workloads by shared dependencies and shared data sources. Use the clusters as candidate waves, then validate them against business freeze windows and the cutover discipline in `docs/CUTOVER.md`.
- Use the assistant to flag risk patterns: end-of-support operating systems and databases, clear-text protocols between tiers, hard-coded addresses, and licences that may not transfer to Azure. Each flag becomes a tracked risk or a tested non-issue, never an ignored note.
- Keep the raw inventory and the assistant output in the migration record. If a disposition is challenged later, you need to show what data it was based on. Do not paste sensitive inventory, credentials, or personal data into a public model endpoint; use the private endpoints from section 3.

## 5. FinOps for model spend after migration

Traditional migration FinOps tracks compute, storage, and licence cost per workload. After migration, model spend becomes a separate, fast-moving cost line that needs its own controls.

Actionable controls:

- Tagging: every AI resource carries the same tags as its parent workload (workload, owner, cost centre, environment) plus a model tag naming the deployment. Untagged model spend is reviewed weekly until it reaches zero.
- Budgets and alerts: set a monthly budget per AI subscription in Azure Cost Management with alerts at 50, 80, and 100 percent. Route alerts to the workload owner and the platform team, not to a shared mailbox nobody reads.
- Unit cost, not just total cost: report cost per 1,000 requests, per active user, or per business transaction for each AI workload. A rising total with a flat unit cost is growth; a rising unit cost is a prompt, retrieval, or model choice problem.
- Model right-sizing reviews: monthly, compare each deployment against a smaller or cheaper model on a fixed test set drawn from real prompts. Move traffic only if quality holds. Log the decision in the workload record.
- Idle and experiment cleanup: dev and pilot deployments expire by default after 30 days unless the owner renews them in writing. Provisioned throughput that sits idle for two review cycles is scaled down or switched to pay-as-you-go.
- Showback from day one: publish per-workload model spend alongside the migrated infrastructure cost from the original business case, so the total cost of the migrated workload stays honest after AI features are added.

## How to apply this update

1. Add the two AI fields from section 1 to `templates/workload-assessment.md` for every workload not yet migrated.
2. Apply the data readiness gate in section 2 before scheduling any AI wave.
3. Build the AI landing zone controls in section 3 in Wave 0.
4. Use AI-assisted drafts for assessment as described in section 4, with a named reviewer.
5. Turn on the FinOps controls in section 5 before the first production model call, not at the first invoice.
