# APM Manifest And Lockfile Notes

Use this file when the request involves editing `apm.yml`, understanding canonical dependency forms, or explaining what `apm.lock.yaml` guarantees.

## apm.yml essentials

Minimum required fields:

```yaml
name: my-project
version: 1.0.0
```

Useful optional top-level fields:

```yaml
description: Shared AI-native project setup
author: Contoso
targets: [copilot, claude]
type: hybrid
scripts:
  review: codex review.prompt.md
dependencies:
  apm: []
  mcp: []
compilation:
  target: all
  exclude:
    - apm_modules/**
```

Use the `targets` list to name the harnesses the team shares. If an existing manifest uses the singular `target`, check the manifest schema before rewriting it.

## Dependency guidance

Prefer these patterns:

* Use `owner/repo` for a full GitHub-hosted package with rules, skills, prompts, hooks, and MCP config.
* Use `owner/repo/path/to/skill` for a single skill, plugin, or agent stored in a repo subdirectory.
* Reference individual agent files directly with their full path including the file extension, e.g. `owner/repo/agents/name.agent.md`.
* Append `#ref` to any GitHub path form when you need a pinned tag or branch, e.g. `owner/repo/plugins/name#v2.1`.
* A `#ref` can also be a semver range, e.g. `contoso/review-skills#^1.2.0`; the lockfile records the resolved tag and commit.
* Use a plain path string for Azure DevOps (`dev.azure.com/org/project/_git/path`) or Bitbucket (`bitbucket.org/team/repo#ref`) when no extra options are needed — the same shorthand style as GitHub.
* Use the `git:` object form for GitLab, Gitea, self-hosted git, or any non-GitHub host that needs explicit `path`, `ref`, or `alias` options alongside a full `https://` URL.
* Use pinned refs for team-critical dependencies that must not drift unexpectedly.
* Use local paths only for short-lived development loops.

Examples:

```yaml
dependencies:
  apm:
    # Full package (rules, skills, prompts, hooks)
    - microsoft/apm-sample-package
    # Single skill by subdirectory path
    - anthropics/skills/skills/frontend-design
    # Plugin with a pinned tag
    - github/awesome-copilot/plugins/context-engineering#v2.1
    # Individual agent file
    - github/awesome-copilot/agents/api-architect.agent.md
    # Azure DevOps plain-string shorthand
    - dev.azure.com/acme/platform/_git/prompts/review.prompt.md
    # Bitbucket plain-string shorthand with ref
    - bitbucket.org/team/agent-rules#main
    # GitLab or Gitea with git: object form (full URL + path + ref + alias)
    - git: https://gitlab.com/acme/repo.git
      path: instructions/security
      ref: v2.0
      alias: acme-sec
    # Gitea self-hosted
    - git: https://gitea.example.com/team/repo.git
      path: instructions/style
      ref: main
  mcp:
    - io.github.github/github-mcp-server
    - name: internal-knowledge-base
      registry: false
      transport: http
      url: "${KNOWLEDGE_BASE_URL}"
      env:
        KB_TOKEN: "${KB_TOKEN}"
```

Write MCP secrets as `${VAR}` references, never literal values. APM translates them into each harness's syntax and writes the harness-specific MCP files (for example `.mcp.json`, `.cursor/mcp.json`, `.codex/config.toml`), so declare servers in `apm.yml` instead of hand-editing those files.

## Lockfile rules

Treat `apm.lock.yaml` as the exact resolved state of the dependency graph.

Key properties:

* It records resolved commits, refs, and content hashes.
* It tracks direct and transitive dependency depth.
* It records `deployed_files`, which drive safe uninstall and prune behavior.
* It records `resolved_ref`, `resolved_commit`, and per-file `deployed_file_hashes` (`sha256:...`), which expose drift in deployed files.
* It should be committed for reproducible installs across developers and CI.

Operational consequences:

* `apm install` without `--update` prefers the lockfile.
* `apm install --update` or `apm deps update` re-resolves and refreshes the lockfile.
* `apm pack` reads from the lockfile and expects the listed deployed files to exist on disk.
* `apm uninstall` and `apm prune` remove only files tracked in the lockfile’s deployed file manifest.

## Policy governance

APM enforces two layers of MCP server security:

1. **Default behavior (no configuration needed):** a self-defined MCP server introduced by a package dependency is held back until it is declared in `dependencies.mcp` or approved. No opt-in is required.
2. **Policy layer (optional, org-level):** `apm-policy.yml` can add further restrictions on top of the default block, such as limiting which MCP registries or dependency sources are allowed.

`apm-policy.yml` inheritance flows enterprise → org → repo and is tighten-only (a downstream policy can only add restrictions, never relax them).

Key points:
* An `executables:` policy section can require approval before hooks and MCP servers deploy; an inventory can be exported as CycloneDX or SPDX on demand. Verify exact syntax in the Governance Guide.
* `apm config set policy-source` plus an administrator's machine policy applies the same rules to `apm install -g` on developer machines. Verify exact syntax in the Governance Guide.
* In CI, `apm install --frozen` fails when `apm.yml` and `apm.lock.yaml` disagree, and `apm audit --ci` checks the repository against policy.
* Policy is enforced automatically at `apm install`; no extra command is needed.
* Transitive MCP servers that violate policy are blocked before they reach disk.
* See the [Governance Guide](https://microsoft.github.io/apm/enterprise/governance-guide/) for enterprise configuration.

## Official reference map

Use the official APM docs in this order when deeper details are needed:

* Targets matrix (harness support): `https://microsoft.github.io/apm/reference/targets-matrix/`
* Quick start: `https://microsoft.github.io/apm/quickstart/`
* CLI commands: `https://microsoft.github.io/apm/reference/cli-commands/`
* Manifest schema: `https://microsoft.github.io/apm/reference/manifest-schema/`
* Dependencies and lockfile guide: `https://microsoft.github.io/apm/guides/dependencies/`
* Compilation guide: `https://microsoft.github.io/apm/guides/compilation/`
* Pack and distribute guide: `https://microsoft.github.io/apm/guides/pack-distribute/`
* Governance guide: `https://microsoft.github.io/apm/enterprise/governance-guide/`