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
