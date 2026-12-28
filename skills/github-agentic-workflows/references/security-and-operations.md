# Security And Operations

Use this reference when a workflow needs security review, authentication design, or day-two operations.

## Security Model Summary

GitHub Agentic Workflows uses six named security layers that work together to contain a confused or compromised agent:

1. **Compile-time validation**: Schema validation, expression allowlisting, action pinning, and security scanners reject misconfigurations before deployment. Run `gh aw validate --strict` and `gh aw compile` to enforce this layer locally.
2. **Sandboxed agent**: The agent runs read-only by default inside an isolated container, and the Agent Workflow Firewall (AWF) restricts egress to an explicit domain allowlist. Cloud Hypervisor microVMs are an optional, stronger boundary.
3. **Credential isolation**: An API proxy holds tokens so the agent never sees them. Write credentials exist only in separate, gated jobs.
4. **Integrity filtering**: Untrusted GitHub content is filtered before the agent sees it. Integrity policies can filter by author trust and merge status. See [https://github.github.com/gh-aw/reference/integrity/](https://github.github.com/gh-aw/reference/integrity/).
5. **Threat detection**: A separate job scans proposed changes for prompt injection, leaked credentials, and malicious code patterns before they are applied.
6. **Safe outputs**: The agent cannot write to GitHub directly. A separate job with scoped write permissions applies only what the workflow explicitly permits.

These describe the default security model. Review custom steps and integrations separately.

Professional use starts by assuming prompts, tools, and repository content can be adversarial or misleading.

## Least-Privilege Defaults

Prefer these defaults unless the workflow has a concrete reason to differ:

1. `permissions: read-all` or explicit read permissions.
2. Safe outputs for issues, comments, labels, pull requests, reviews, dispatch, and agent assignment.
3. Minimal `toolsets:` rather than broad GitHub or shell access.
4. `strict: true`.
5. `network.allowed` with `defaults` plus the smallest extra ecosystem or custom domains set.

Avoid direct `contents: write`, `issues: write`, or `pull-requests: write` on the agentic execution path when a safe output can model the same outcome.

## Safe Outputs

Safe outputs are the core professional pattern for repository writes.

Key points:

1. The agent runs read-only and emits a structured artifact describing its intended actions.
2. Before any output is applied, a dedicated threat detection job runs an AI-powered scan of the agent's proposed changes. It checks for prompt injection attacks, leaked credentials, and malicious code patterns. Findings follow the configured block or review policy, so check that policy instead of assuming every finding fails the run.
3. After the threat detection gate, a separate job with scoped write permissions applies only what the workflow explicitly permits: hard limits per operation (such as a maximum of one issue per run), required title prefixes, and label constraints. The agent requests; a gated job decides. See [https://github.github.com/gh-aw/reference/threat-detection/](https://github.github.com/gh-aw/reference/threat-detection/) for the full threat-detection reference.
4. Common outputs include `create-issue`, `add-comment`, `add-labels`, `create-pull-request`, `dispatch-workflow`, `call-workflow`, `assign-to-agent`, and `create-agent-session`.
5. `noop`, `missing-tool`, and `missing-data` are critical truthfulness and reliability tools.
6. `staged: true` is the safest rollout mode for new write-heavy workflows.

Professional prompt rule:

```text
If no action is needed, the agent MUST call noop with a concise explanation.
```

Without an emitted safe output, a safe-output workflow can fail at runtime even when analysis was correct.

## Network Policy

Use `network:` as both an egress control and a content-sanitization allowlist.

Recommended pattern:

```yaml
network:
  allowed:
    - defaults
    - node
    - "api.example.com"
```

Guidance:

1. Prefer ecosystem identifiers such as `node`, `python`, `containers`, or `github`.
2. Add custom domains explicitly.
3. Use blocked domains when privacy or compliance requires it.
4. Treat `(redacted)` URLs as a signal that the allowlist is incomplete.
5. Keep the firewall enabled in production.
6. If the installed compiler rejects custom domains in strict mode, keep the firewall narrow and fetch the needed sources in deterministic setup steps so the agent reads local files instead of making ad hoc outbound requests.

## Authentication

Engine authentication:

1. Copilot: `COPILOT_GITHUB_TOKEN` (fine-grained PAT) or the `copilot-requests` Actions permission.
2. Claude: `ANTHROPIC_API_KEY`.
3. Codex: `OPENAI_API_KEY`.
4. Gemini: `GEMINI_API_KEY`.
5. Antigravity: refer to the Antigravity engine documentation for the engine key and secret.
6. Pi: refer to the Pi engine documentation for the required secret.

Additional authentication is usually required for:

1. Cross-repository reads or writes.
2. GitHub Projects operations.
3. Remote GitHub tool mode.
4. Assigning Copilot or creating advanced safe outputs.

Use a GitHub App when possible for short-lived, scoped tokens. Copilot engine authentication accepts either a fine-grained PAT in `COPILOT_GITHUB_TOKEN` or the `copilot-requests` permission when running in supported GitHub Actions contexts.

## Public Repository Safety

Public repositories need extra care.

1. Keep GitHub lockdown mode enabled for workflows that inspect user-generated content unless the workflow is explicitly low-risk.
2. Use restrictive safe outputs and approval controls for anything that can modify repository state.
3. Keep network policy narrow.
4. Review threat-detection prompts or steps for code-changing workflows.

If lockdown is blocking legitimate external contributor scenarios, change the workflow design before disabling protection.

## Observability And Operations

Use the CLI to manage production quality:

```bash
gh aw status
gh aw logs <workflow>
gh aw audit <run-id>
gh aw health
```

Use these signals:

1. Success rate and trend.
2. Token usage and AI Credits (AIC) cost.
3. Firewall denials and blocked domains.
4. Tool usage and missing-tool events.
5. Threat-detection outcomes.
6. Safe-output previews versus actual writes.

Cost control starts with visibility: use `gh aw logs` and `gh aw audit` to find runs consuming the most time, tokens, and AI Credits, then tighten prompts, triggers, and model choices before spend drifts upward. Documented guardrails (1 AIC is $0.01):

1. `max-ai-credits`: per-run cap, 1,000 AIC by default.
2. `max-turns`: stops a runaway run. Verify engine support and placement against the installed schema.
3. `max-daily-ai-credits`: per-workflow 24-hour limit, 5,000 AIC by default; over budget, the agent is skipped.

For optimization over time, compare cost with outcomes so lower spend still produces useful accepted results. See [https://github.github.com/gh-aw/reference/cost-management/](https://github.github.com/gh-aw/reference/cost-management/) for the full cost-management reference and [https://github.github.com/gh-aw/reference/outcomes/](https://github.github.com/gh-aw/reference/outcomes/) for outcome tracking.

GH-AW supports OpenTelemetry export of traces and token data to OTLP backends:

1. Configure `observability.otlp` endpoints and supply headers from secrets. A default endpoint without headers fails the agent job, while delivery failures do not fail the workflow.
2. Use `gh aw env otel --org <ORG>` for organization-level configuration.
3. Compact session log export is opt-in through `GH_AW_OTLP_LOGS_ENABLED=true`.

See [https://github.github.com/gh-aw/reference/open-telemetry/](https://github.github.com/gh-aw/reference/open-telemetry/).

## Operational Hygiene

1. Keep workflows small and single-purpose.
2. Use shared imports only when reuse is real and maintained.
3. Pin or review CLI versions deliberately in controlled environments.
4. Use `gh aw update` for sourced workflows and `gh aw upgrade` for repository-wide modernization.
5. Treat `.lock.yml` files as build artifacts that must stay in sync with compile-time changes.
6. Re-run validation and verbose compile output after a CLI upgrade before concluding that a workflow shape is still valid.
7. Treat organization and repository variables as cooperative defaults, not locked policy. Enforce with environments, rulesets, and GitHub Actions policies.