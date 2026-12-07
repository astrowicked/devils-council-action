# Devils Council GitHub Action

> Senior-level AI code review — 4 expert personas review your PR in 48 seconds with line-level findings.

Posts review findings as inline PR comments on the exact lines that need attention. Catches architectural gaps, security issues, over-engineering, and missing operational details automatically on every PR.

## Setup

You need credentials. The old zero-config free tier ran on GitHub Models, which GitHub retired on 2026-07-30, so a run with nothing set now fails with a clear error instead of posting an empty review.

### Free tier (Cloudflare Workers AI)

```yaml
      - uses: astrowicked/devils-council-action@v2
        with:
          cloudflare-account-id: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          cloudflare-api-token: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

A free Cloudflare account gets 10,000 Neurons/day of Workers AI, which covers a quick scan (2 personas, `@cf/openai/gpt-oss-120b`) on most PRs. Create an API token with the **Workers AI Read** permission. We picked Cloudflare because its docs say Workers AI doesn't train on your inputs or keep them, which matters when you're sending private diffs. Override the model with `cloudflare-model`.

---

## Premium Review (full council, 4 personas + bench)

```yaml
      - uses: astrowicked/devils-council-action@v2
        with:
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
```

Add your Anthropic API key for the full experience: all 4 core personas + signal-triggered specialists (Security, FinOps, Air-Gap, Performance) + Council Chair synthesis with inline line-level comments.

---

## Usage

### Review code (default — auto-fetches PR diff)

```yaml
- uses: astrowicked/devils-council-action@v2
  with:
    anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
    # artifact defaults to 'pr-diff' — auto-fetches the PR diff
    # post-as defaults to 'both' — inline comments + summary
```

### Review plans on PR

```yaml
- uses: astrowicked/devils-council-action@v2
  with:
    artifact: '.planning/**/PLAN.md'
    type: plan
    anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
    post-as: comment  # summary only (plans don't map to lines)
```

### AWS Bedrock

```yaml
- uses: astrowicked/devils-council-action@v2
  with:
    provider: bedrock
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    aws-region: us-east-1
```

Or with OIDC (recommended):

```yaml
- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::123456789012:role/github-actions-dc-review
    aws-region: us-east-1

- uses: astrowicked/devils-council-action@v2
  with:
    provider: bedrock
    # Uses ambient credentials from configure-aws-credentials
```

### Block merge on blockers

```yaml
- uses: astrowicked/devils-council-action@v2
  id: review
  with:
    anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}

- name: Fail on blockers
  if: steps.review.outputs.verdict == 'BLOCK'
  run: |
    echo "::error::Devils Council found ${{ steps.review.outputs.blocker-count }} blocker(s)"
    exit 1
```

---

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `artifact` | No | `pr-diff` | Path/glob to review, or `pr-diff` to auto-fetch the PR diff |
| `type` | No | `auto` | Artifact type: `auto`, `plan`, `code-diff`, `rfc` |
| `post-as` | No | `both` | How to post: `inline-review`, `comment`, `both` |
| `provider` | No | `anthropic` | LLM provider: `anthropic` or `bedrock` |
| `model` | No | auto | Model ID (defaults per provider) |
| `anthropic-api-key` | If anthropic | — | Anthropic API key |
| `aws-access-key-id` | If bedrock* | — | AWS access key (skip if using OIDC) |
| `aws-secret-access-key` | If bedrock* | — | AWS secret key (skip if using OIDC) |
| `aws-region` | No | `us-east-1` | AWS region for Bedrock |
| `github-token` | No | `${{ github.token }}` | Token for PR comments (`pull-requests: write` needed) |
| `severity-threshold` | No | `major` | Minimum severity to post: `blocker`, `major`, `minor`, `nit` |
| `max-findings` | No | `20` | Max findings to include |
| `exclude-paths` | No | `*.lock,...` | Comma-separated patterns to exclude from code review |
| `telemetry` | No | `false` | Emit anonymous opt-in usage events. See [Telemetry section](#telemetry-optional). |
| `telemetry-endpoint` | No | `https://dc-telemetry.pub.andyjwoodard.net/v1/events` | Override to self-host your own collector. |

*For Bedrock, use `aws-actions/configure-aws-credentials` with OIDC instead of passing keys directly.

## Outputs

| Output | Description |
|--------|-------------|
| `blocker-count` | Number of BLOCKER findings |
| `major-count` | Number of MAJOR findings |
| `verdict` | Overall: `BLOCK`, `WARN`, or `PASS` |
| `synthesis-path` | Path to SYNTHESIS.md |
| `report-path` | Path to HTML report (if python3 available) |

## What It Catches

The council spawns 4 core personas + signal-triggered specialists:

- **Staff Engineer** — over-engineering, wrong abstractions, YAGNI violations
- **SRE** — missing runbooks, hand-wavy mitigations, operational gaps
- **Product Manager** — scope creep, missing business justification, no success criteria
- **Devil's Advocate** — circular reasoning, unstated assumptions, false confidence
- **Security Reviewer** (auto-triggers on auth/crypto code) — attack vectors, missing controls
- **Junior Engineer** (auto-triggers on code diffs) — comprehension failures, unclear code

## How Findings Appear

### Inline review comments (code review)

Each finding appears as an inline comment on the exact file and line, with severity badge, persona attribution, and the "ask" (what to do about it). Blockers trigger `REQUEST_CHANGES`.

### Summary comment (plans + fallback)

A single PR comment with severity table and collapsible full synthesis. Updated in-place on re-runs (no comment spam).

## Permissions

```yaml
permissions:
  contents: read        # Read repo files
  pull-requests: write  # Post review comments
```

## Telemetry (optional)

Devils Council can emit anonymous, opt-in usage events to a self-hosted
collector so the maintainer can answer adoption + quality questions like:
which personas actually fire, where reviews fail, which prompts produce
false positives, which personas can be retired. **Default: OFF.** No event
is sent unless you set `telemetry: true` AND `DO_NOT_TRACK` is not set on
the runner environment.

> **Note on "contract":** Throughout this section, "contract" means an
> **API contract** — a wire-format commitment about field names, types,
> and additive evolution. It is NOT a legal contract, license, or
> warranty. Devils Council makes no legal promises to operators or users
> beyond what the open-source license already grants.

**What is NEVER sent — by deliberate design.** No source code. No file
paths. No line numbers. No finding text. No model output. No
`SYNTHESIS.md` content. No persona reasoning. No PR titles, branch names,
or comment bodies. No review verdicts in determinative form. No repository
names (only the opaque server-side HMAC of `owner/repo`). The fields
enumerated below are the complete v1 surface; adding any field that could
carry intellectual property, source content, or model-generated text
would be a privacy regression and is rejected on principle.

### Opt in

```yaml
- uses: astrowicked/devils-council-action@v2
  with:
    anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
    telemetry: true
```

### Why opt in

Devils Council is a small project. The only way we know which personas
actually fire, which prompts produce noise, and where reviews fail is the
events you send. With a handful of opted-in operators we can retire
personas no one ever invokes, tune prompts that produce false positives,
and fix error classes that cluster. With zero opted-in operators we're
guessing. We send no code, no finding text, no repo names — just counts,
persona names, and error classes (full schema below).

### `DO_NOT_TRACK` precedence (hard override)

Precedence chain, highest wins:

1. `DO_NOT_TRACK=1` environment variable on the runner — HARD OFF.
2. `telemetry: false` (the default) — OFF.
3. `telemetry: true` AND no `DO_NOT_TRACK` — ON.

If `DO_NOT_TRACK=1` is set on the runner, NO event is sent regardless of
any other config — even if `telemetry: true` is also set. The action logs
`::notice::telemetry: DO_NOT_TRACK honored, no event sent` and continues.

### Event envelope

Every event uses the v1 envelope:

| Field        | Type               | Required | Notes                                                              |
| ------------ | ------------------ | -------- | ------------------------------------------------------------------ |
| `event_type` | string enum        | yes      | One of `review.completed` \| `review.failed`.                      |
| `owner_repo` | string `owner/repo`| yes      | Server HMACs this into `repo_hash` and drops the plaintext. Clients never send a hash. |
| `payload`    | JSON object        | yes      | Per-event shape; see tables below.                                 |

Every payload also carries `schema_version: 1` so future additions are
additive without breaking existing consumers.

### `review.completed` payload fields

| Field              | Type          | Required | Example                                  | Notes                                                                                          |
| ------------------ | ------------- | -------- | ---------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `schema_version`   | integer       | yes      | `1`                                      | Always `1` in v1; additive-only API contract going forward.                                    |
| `ts`               | string (ISO)  | yes      | `2026-05-18T19:03:56.060Z`               | Client-set UTC ISO8601; server also stamps canonical DB time on insert.                        |
| `source`           | enum string   | yes      | `"action"`                               | One of `"action"` \| `"plugin"`.                                                               |
| `runtime`          | enum string   | yes      | `"action-shell"`                         | One of `"action-shell"` \| `"opencode"` \| `"claude-code"`.                                    |
| `client_version`   | string        | yes      | `"v2.3.0"`                               | The action version (or plugin version) emitting the event.                                     |
| `provider`         | enum string   | no       | `"anthropic"`                            | One of `"anthropic"` \| `"bedrock"` \| `"github-models"`. Nullable.                            |
| `model`            | string        | no       | `"claude-sonnet-4-20250514"`             | The model ID used. Nullable.                                                                   |
| `blocker_count`    | integer       | yes      | `0`                                      | Count of BLOCKER-severity findings.                                                            |
| `major_count`      | integer       | yes      | `2`                                      | Count of MAJOR-severity findings.                                                              |
| `minor_count`      | integer       | yes      | `1`                                      | Count of MINOR-severity findings.                                                              |
| `nit_count`        | integer       | yes      | `4`                                      | Count of NIT-severity findings.                                                                |
| `findings_total`   | integer       | yes      | `7`                                      | Total findings produced (pre-threshold filter).                                                |
| `findings_dropped` | integer       | yes      | `0`                                      | Findings filtered by `severity-threshold` or `max-findings`.                                   |
| `triggered_bench`  | array<string> | yes      | `["staff-engineer", "security-reviewer"]`| Persona names whose scorecards had non-empty findings for this run.                            |
| `duration_s`       | number        | yes      | `48`                                     | End-to-end wall-clock for the council review step, in seconds. Falls back to `0` if a pre-review timestamp env var is missing. |

No `verdict` field is sent. Downstream dashboards derive a verdict-like
signal from the counts (`blocker_count > 0` → BLOCK, `major_count > 0` →
WARN, else PASS). Keeping the determination out of the wire payload
removes a future leak vector for the underlying reasoning.

No per-finding text, no source code, no file paths, no PR comment bodies,
no review verdicts in determinative form, and no model-generated content
are sent in `review.completed`.

### `review.failed` payload fields

| Field            | Type         | Required | Example                       | Emitted by v2.3.0? | Notes                                                                                          |
| ---------------- | ------------ | -------- | ----------------------------- | ------------------ | ---------------------------------------------------------------------------------------------- |
| `schema_version` | integer      | yes      | `1`                           | yes                | Same as above.                                                                                 |
| `ts`             | string (ISO) | yes      | `2026-05-18T19:03:56.060Z`    | yes                | Client-set UTC ISO8601.                                                                        |
| `source`         | enum string  | yes      | `"action"`                    | yes                | One of `"action"` \| `"plugin"`.                                                               |
| `runtime`        | enum string  | yes      | `"action-shell"`              | yes                | Same enum as `review.completed`.                                                               |
| `client_version` | string       | yes      | `"v2.3.0"`                    | yes                | Same as `review.completed`.                                                                    |
| `error_class`    | enum string  | yes      | see below                     | partial            | See enum table below — v2.3.0 emits only a subset.                                             |
| `stage`          | enum string  | yes      | `"synthesis"`                 | yes                | One of `"prep"` \| `"persona-run"` \| `"validation"` \| `"synthesis"`.                         |

#### `error_class` enum — what each client version emits

| `error_class` value | Emitted by `devils-council-action@v2.3.0`? | Notes                                                                                                                          |
| ------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `synthesis-failed`  | yes (normal failure path)                  | Emitted when the council step ran but produced no `SYNTHESIS.md` — v2.3.0 catch-all for model-error / no-api-key / runtime errors. |
| `prep-failed`       | yes (failsafe path)                        | Emitted when the telemetry-prep step itself fails (e.g., PyYAML unavailable at runtime). |
| `no-api-key`        | reserved — not emitted by v2.3.0           | Reserved for future client versions that can detect missing API key before invoking the model. |
| `timeout`           | reserved — not emitted by v2.3.0           | Reserved for future client versions that can attribute a timeout to the model call vs. the runner. v2.3.0 reports timeouts as `synthesis-failed`. |
| `model-error`       | reserved — not emitted by v2.3.0           | Reserved for future client versions that parse provider-error JSON. v2.3.0 reports model errors as `synthesis-failed`. |
| `validation-failed` | reserved — not emitted by v2.3.0           | Reserved for future client versions that validate scorecard YAML before synthesis. |

Consumers MUST treat any unknown `error_class` value as the catch-all
"failure of an unspecified subclass" rather than rejecting the event.

No error message strings, no stack traces, no log lines are sent. Only
the classified `error_class` + `stage` enums.

### Fire-and-forget guarantees

- 3-second total time budget on the POST (`curl --max-time 3 --connect-timeout 2`).
- POST failure NEVER blocks the action — the step always exits 0.
- Successful POSTs log nothing; failures log a single `::notice::` annotation.
- The curl stderr is captured to a tmp file and never logged (could contain
  resolved IP or other environment leakage).

### Self-host

The reference endpoint at
`https://dc-telemetry.pub.andyjwoodard.net/v1/events` is one collector,
not a required dependency. Run your own and point the action at it:

```yaml
- uses: astrowicked/devils-council-action@v2
  with:
    anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
    telemetry: true
    telemetry-endpoint: https://telemetry.yourcompany.example/v1/events
```

The collector requires an HMAC secret to boot (see the collector's own
setup docs); without it the service refuses to start.

### Workflow artifact

Every run uploads a `feedback-targets` artifact containing per-finding
metadata (persona, finding_id, severity, category, comment_type) used by
the future reaction-scraper workflow to aggregate quality signal.
Download with:

```bash
gh run download <run-id> --name feedback-targets
```

The artifact is uploaded regardless of `telemetry:` setting (it's local
workflow output, not a network call) and even on review failure (with an
empty `comments[]` array).

## License

MIT
