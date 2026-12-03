# Peaceful World — Engineering Efficiency Standard

Status: ACTIVE organization-wide baseline (2026-10-08). This standard complements, and does not override, repository-specific release and safety contracts.

## Scope and accounting

The organization has independent GitHub repositories. A workflow, AGENTS.md rule, or branch configuration in website-lab does **not** automatically apply to another repository or to stale branches that have not incorporated the updated default branch.

Keep two consumption categories separate:
- **GitHub Actions**: runner minutes, artifact storage and workflow runs. Optimize triggers, repeat jobs, preview builds, installation overhead and retention.
- **AI-assisted development**: model requests, premium-model allowances, context and review effort. Optimize task routing, repeated investigations and unnecessary councils.

Do not claim verified account-level billing savings without actual billing/usage access.

## Outcome First — Autonomous Execution

Owner-approved operating rule (2026-12-03). Applies to ChatGPT, Work, Codex, Claude Code and other engineering agents working on Peaceful World repositories.

- Prioritize completing the requested outcome, development speed, reliability, and the owner's time.
- Never expand the approved task scope independently.
- Follow Native First — Automation Second — AI Work Last: prefer existing native capabilities, then straightforward automation, then agent work.
- Execute all available operations autonomously.
- Never repeat requests for information or approvals already provided.
- Use one responsible executor whenever possible.
- Reuse existing tests, artifacts, decisions, and verified evidence.
- Never introduce redundant audits, builds, beta releases, or approval stages.
- Verify requested user-facing functionality before extensive technical QA.
- Block a release only for concrete material risks or mandatory requirements.
- Move non-blocking improvements to the backlog.
- Never let unrelated blockers delay independent operations.
- Request owner intervention only when technically unavoidable.
- Complete and deliver immediately once acceptance criteria are satisfied.

Owner time, computational resources, and delivery speed are explicit quality criteria.

Before adding a step, check whether it materially advances the approved outcome, is actually needed for acceptance or safety, and has not already been completed. If a necessary operation is blocked, state the specific dependency and the minimum owner action once; continue independent work. Do not turn this decision rule into a new approval gate, audit, or report.

Preserve mandatory security, data integrity, required checks, signed native build authorization, and separate public release authorization. Reuse approval only within its actual scope and retain protected environment and branch controls. This policy does not grant new access or authorize production changes. Risk-based QA and repository-specific release contracts remain in force; there is no artificial runner-minute cap or release freeze.

## AI / agent model selection

1. Use the lowest-cost model and reasoning effort reliably sufficient for the task.
2. Lightweight models: routine edits, formatting, docs, deterministic preflights.
3. Mid-tier models: bounded implementation, routine review, regression follow-up.
4. Strong engineering models: multi-repository architecture/CI, complex debugging and security/release-sensitive code.
5. Highest-cost models: exceptional architecture or high-risk ambiguity, not routine code edits.
6. After discovery is settled, continue deterministic implementation on a cheaper capable model where practical.
7. Before any new expensive run, inspect current main, prior accepted decisions, existing PR/check results and available evidence. Reuse prior QA rather than rerun it unchanged.
8. Do not launch duplicate high-cost reviews or councils without a distinct decision question. Include the recommended model and reasoning level in Work/Codex instructions.
9. Stay within natural plan limits; do not silently assume extra credit purchases.

The detailed website implementation policy remains in website-lab/docs/AI_MODEL_EFFICIENCY_POLICY.md.

## Live website preview deliverables (mandatory)

For any Peaceful World website creation or redesign task, **the deliverable for owner review is a verified live GitHub Pages staging URL**, not a downloadable HTML file, ZIP, local browser screenshot or GitHub code view. Use the existing `website-lab` preview-only PR → merge → Pages pipeline, keep staging `noindex,nofollow`, and check the served link before presenting it. Reuse the same preview route for rapid iterations. Do not deploy feature branches directly to GitHub Pages or create another hosting service. A staging merge must not trigger a `peaceful-world.org` production release; that remains separately owner-gated.

Avoid expensive repeated full reviews for routine page work: make a bounded edit, run relevant QA, confirm staging, obtain the owner's release decision and ship the approved canonical version. See [AI Agent Operating Model](AI_AGENT_OPERATING_MODEL_V1.md) and `website-lab/AGENTS.md`.

## CI / GitHub Actions default

- Prefer short, deterministic source or contract checks on PRs and **surface-scoped** tests when the touched surface is known.
- Preserve full regression for shared runtimes, build/release infrastructure, security, data/analytics, global routing, unknown diffs or explicit owner request. Unknown scope must fail closed to full.
- Skip heavy checks for verified documentation-only changes, but **preserve required status checks**: if branch protection requires a job, prefer a cheap passing classifier job plus conditional heavy job over making the whole required workflow disappear.
- Cancel superseded PR runs with concurrency/cancel-in-progress; avoid cancelling an already authorized production release.
- Avoid duplicate browser suites in both QA and preview pipelines when a tested exact artifact can safely be reused; preserve reproducibility.
- Add timeout-minutes, minimum necessary permissions, and short artifact retention. Do not add Actions just for a cosmetic check that existing fast QA covers.
- Ignore changes to purely internal instructions/docs in **deployment** workflows when those files do not change deployed bytes.
- Keep branch checks, release controls and proven product-specific QA intact. No forced pushes, secret exposure, or production/publishing bypasses to save minutes.

## Repository-specific boundaries

- **website-lab** is the source and staging for peaceful-world.org. Its chat-native Release v2, exact-artifact gate, scoped/full classification and owner approval apply **only** to the website.
- **peaceful-world.org** is generated-only production. Do not modify its public tree to propagate these instructions.
- **5** is the independent 5 Practice source/PWA/native app. Preserve its own i18n, consent, timers, Android/iOS and Pages checks and release approvals.
- **5-preview** is a preview/deployment surface; avoid production-equivalent checks for docs-only edits.
- **true-cost-of-war** preserves calculation/evidence checks and approved loader/preview routes; its existing Tilda-related paths must not be deleted merely because the primary site has migrated.
- **atlas-of-peace** and **peaceful-garden** should not get large CI suites before they have a concrete, maintained application/test surface.
- **true-cost-of-war-assets** contains release assets; protect immutable/history-sensitive release files.

## Verification and reporting

For each repository, record: existing triggers, expensive suites, concurrency, deploy behavior, what changed, and remaining caveats. Submit changes as small PRs, validate YAML and available status checks, and avoid deploying or merging production-affecting changes without an explicit release decision. Measure savings using Actions usage data if accessible; otherwise describe only expected reductions, not fabricated numbers.
