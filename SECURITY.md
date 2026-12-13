# Security policy

## Reporting a vulnerability

Please don't report security problems in public issues, pull requests or discussions. Report them privately through GitHub instead:

1. Open the **Security** tab of this repository.
2. Click **Report a vulnerability**.
3. Describe the problem, how to reproduce it, and the impact you expect.

Only the maintainers can see your report. We'll confirm that we received it, keep you posted while we investigate, and credit you in the published advisory if you'd like.

Please give us a reasonable amount of time to fix the problem before you disclose it. When you test, use only your own FlowLeap account and your own data.

## What's in scope

This repository documents the hosted FlowLeap Patent AI MCP server. Report problems in:

- **The hosted MCP server** at `https://api.flowleap.co/mcp`: authentication and authorization, the OAuth 2.1 sign-in, personal access tokens, access to another user's data, and tool results that leak data they shouldn't.
- **This repository**: `server.json` and the setup instructions in the README, for example a configuration that sends a token to the wrong place.

## What's out of scope

- MCP clients and AI assistants (VS Code, Cursor, Claude, ChatGPT and others). Report those to their vendors.
- Errors or gaps in patent office data. Open a normal issue for those.
- Denial-of-service and load testing, spam, and social engineering.
- Reports from automated scanners with no demonstrated impact.

## Supported versions

We fix security problems in the current hosted server and on the `main` branch of this repository.
