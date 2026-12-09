# Compatibility fix for the pinned live version

The diagnostic captured a Cursor retry at 2026-12-09 13:57:29 UTC using
`gpt-6.2-sol`, messages and scalar `reasoning: "high"`. The conversion failed
with Pydantic `model_type` at `reasoning`, before upstream forwarding.

Use the existing live branch and a derivative of the deployed image. Patch only
the reasoning normalizer in the live requests module so the independently
applied encrypted-include patch remains intact. Restore the branch's ordinary
runtime logging module; this removes temporary chat and Responses validation
diagnostics without changing normal error logging. No conversation archive is
enabled and no payload capture is needed after diagnosis.

Example: `reasoning: " HIGH "` becomes `reasoning: {"effort": "high"}`.
Unknown strings and booleans remain invalid; this is not a blanket coercion.
Recognition is syntactic compatibility, not a promise that every model supports
every effort. Existing model policies and upstream compatibility still apply.

## Delivery evidence — 2026-12-09

- Fork branch: `e1ektr0/codex-lb:exilion-live`.
- Fix commit: `a73c1a81776e026b4385f12b52a1651436e0e98c`.
- Branch policy in `AGENTS.md`: `e6a69f49201d9d8c582ec81257114c39a8ee5899`.
  Workspace skill `codex-lb-update` was updated locally in the AI-root repo.
- 391 targeted mapping, chat-route, Responses-schema, policy and logging tests
  passed. Ruff check/format and focused ty checks passed.
- Strict change validation passed. The owning compatibility spec passes.
  Workspace-wide spec validation still reports 50 passes and 8 failures in
  unchanged capabilities; those failures are not part of this fix.
- Live image: `codex-lb:fix-cursor-scalar-20261209-a73c1a817`; app version
  remains `1.25.0-beta.1`. Container started at 14:16:00 UTC.
- The candidate image passed scalar/object/alias conversion and invalid-value
  checks, retained acceptance of `output.encrypted_content`, and contains
  ordinary runtime logging with no temporary diagnostic hooks/module.
- Container-local and public readiness passed. Two authenticated public
  requests using synthetic content both returned HTTP 200 with an answer:
  scalar `high` with streaming at 14:17:48 UTC, and scalar `medium` without
  streaming at 14:17:49 UTC, both using `gpt-6.2-sol` and Cursor user-agent.
  Stream completion was checked; an initial 200 alone was not counted.
- Live check at 14:18:26 UTC confirmed zero temporary validation diagnostic
  lines since startup. Ordinary error logging remains enabled.
- Live normalizer SHA-256:
  `7a47f458a8466be25213fb8ee84705e5e2c06628a0a98ca807a21f4cd3d69305`.
- Live requests module SHA-256:
  `9db0b6bf534d1a72b9fc29b01a3a3763047120150f7b9e47da4f21d0efb8a92d`.
- Runtime logging module SHA-256:
  `3d3461d654515fdd65e193a3c414d7fe430df70ea792c01f6432aac7c4bfc065`.
- Rollback backup:
  `/opt/codex-lb/docker-compose.yml.backup.cursor-scalar.20261209T141549Z`.
  Restoring it and recreating only the app returns to the preceding diagnostic
  image. No environment, credentials, database or unrelated services changed.
