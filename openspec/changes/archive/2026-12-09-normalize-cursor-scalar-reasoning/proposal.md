# Normalize Cursor scalar reasoning

## Why
Cursor 3.33.38 submits `reasoning: "high"` for GPT-6.2 Sol through Chat
Completions. The live adapter rejects that scalar during Responses conversion.

## What Changes
- Normalize recognized scalar reasoning efforts to the canonical object.
- Keep object reasoning and existing aliases compatible, including precedence.
- Reject unrecognized scalars rather than inventing an effort.
- Remove temporary validation diagnostics from the deployed image.

## Impact
- Affected capability: chat-completions-compat.
- No schema, configuration, dependency or upstream-routing changes.
- Deliver on the existing `e1ektr0/codex-lb` branch `exilion-live`.
