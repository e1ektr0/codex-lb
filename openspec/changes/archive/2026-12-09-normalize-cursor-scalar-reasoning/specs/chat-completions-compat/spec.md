## ADDED Requirements

### Requirement: Normalize scalar reasoning effort in Chat Completions
The service MUST accept a top-level string `reasoning` in `/v1/chat/completions` when its trimmed, lowercase value is one of `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`, or `ultra`, and MUST map it to `reasoning: {"effort": "<normalized value>"}` before Responses validation. This MUST apply to both messages-shaped and input-shaped chat requests and both streaming and non-streaming responses. An explicit scalar effort MUST take precedence over effort aliases, matching the existing explicit-object precedence. Canonical object reasoning and existing reasoning-effort aliases MUST retain their behavior. Unknown scalar strings and invalid non-object types without a valid existing alias MUST retain the existing 400 OpenAI invalid-request envelope naming `reasoning`. Trailing-slash routing behavior MUST remain unchanged.

#### Scenario: Cursor supplies a scalar effort
- **WHEN** Cursor submits `model: "gpt-6.2-sol"` with messages and `reasoning: "high"`
- **THEN** the proxy forwards an object containing `effort: "high"`
- **AND** emits the requested Chat Completions response format

#### Scenario: Explicit scalar effort wins over an alias
- **WHEN** the request supplies `reasoning: "medium"` and `reasoning_effort: "high"`
- **THEN** the mapped effort is `medium`

#### Scenario: Invalid reasoning remains a client error
- **WHEN** reasoning is an unknown string, boolean or array without a valid existing alias
- **THEN** the endpoint returns the existing 400 invalid-request envelope naming `reasoning`
