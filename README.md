# EDAMAME Claude Shared Library

Shared components for EDAMAME Security agent plugins targeting the Claude Desktop ecosystem (Claude Code, Claude Desktop).

## Components

- `bridge/edamame_client.mjs` -- HTTP client for EDAMAME MCP endpoint
- `bridge/control_center_app.html` -- Pairing and status UI
- `service/posture_facade.mjs` -- Read-only posture/score/sessions facade
- `skills/` -- Shared EDAMAME skill definitions

## Usage

Referenced by sibling repos via relative path:
- `edamame_claude_code`
- `edamame_claude_desktop`

## License

Apache-2.0
