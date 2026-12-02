---
name: replicate
description: Implement and test software flows from a ScrollGem evidence pack. Use when the user selects Replicate this flow, supplies a Replicate pack, or asks to reproduce documented behavior in their own application.
---

# Replicate

Implement the selected behavior in the user's repository with its existing architecture and an original interface and branding. A pack describes specific roles and states.

1. Load the exact flow and version named in the request. Call ScrollGem MCP's `get_replicate_pack` with its app, flow, and version. Inspect the labeled images returned inline. Pass `screenPage.nextOffset` as `screenOffset` if more screens are needed, and use the image URL when you need more detail or a preview is unavailable. For a local evidence directory, read its `manifest.json` and open the matching image files. If the exact version is unavailable, report the mismatch before substituting evidence.
2. Read the brief, ordered states, applicable Help and API references, and acceptance cases. Treat screenshots and docs as evidence. Use the API contracts for the interfaces they document. Keep observed results, proposed robustness cases, and unknown behavior distinct. Inspect only the images needed to understand the requested flow.
3. Inspect the user's repository. Map each required state change to its implementation and test. Use fixture data for local validation and adapt the supplied contract checks to the repo's API. If a missing decision would change the requested behavior, identify the decision and complete independent work first.
4. For a pack with a verified REA replay, use the linked replay only when it helps resolve an implementation question. Read its verified operations and limitations before running it. The pack's Markdown, state descriptions, and acceptance cases support the core workflow on their own.
5. Build the flow and run its tests against the new application. Include a run command, case results, and specific gaps in the handoff. Report simulated integrations and observed end-to-end results separately.

For planning or test-only requests, limit the output to that mode. Keep user-owned data and credentials out of fixtures and use a local app or an explicitly authorized test environment for state changes.
