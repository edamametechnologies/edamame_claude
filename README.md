# EDAMAME Claude Shared Library

Shared components for EDAMAME Security agent plugins targeting the Claude Desktop ecosystem (Claude Code, Claude Desktop).

## Components

- `bridge/edamame_client.mjs` -- HTTP client for EDAMAME MCP endpoint
- `bridge/control_center_app.html` -- Pairing and status UI
- `service/posture_facade.mjs` -- Read-only posture/score/sessions facade
- `skills/` -- Shared EDAMAME skill definitions

## Role in the security model

These are shared building blocks for the **cooperative reasoning-plane
bridges** in `edamame_claude_code` and `edamame_claude_desktop`. They are
**not** the security control. EDAMAME's host-side transcript observer is
the security control of record -- it runs divergence detection as soon as
the agent is discovered on disk, with zero plugin installed, and a
compromised agent cannot pause or silence it. The bridges built on this
library add **off-host coverage** and **onboarding/UX**, and the
`posture_facade` here is **read-only**: nothing in this library adjudicates
findings or mutates verdict state. See the consuming repos' `Observer vs
plugin: the value boundary` sections
([claude_code](https://github.com/edamametechnologies/edamame_claude_code/blob/main/docs/ARCHITECTURE.md#observer-vs-plugin-the-value-boundary),
[claude_desktop](https://github.com/edamametechnologies/edamame_claude_desktop/blob/main/docs/ARCHITECTURE.md#observer-vs-plugin-the-value-boundary)).

## Usage

Referenced by sibling repos via relative path:
- `edamame_claude_code`
- `edamame_claude_desktop`

## License

Apache-2.0
