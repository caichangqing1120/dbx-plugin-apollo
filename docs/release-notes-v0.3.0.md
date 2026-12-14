# Apollo Portal Console 0.3.0

[Issue #1](https://github.com/caichangqing1120/dbx-plugin-apollo/issues/1) adds
`apollo_read_sensitive_config` for reading one exact Apollo key per call.
Sensitive reads are disabled by default on new and existing connections.
The plugin still requests only `host.storage`.

DBX controls the external tool switch in Settings → MCP → Capabilities.
To allow sensitive reads, also enable **Allow MCP and AI to read sensitive
configuration values** on the saved Apollo connection and reconnect.
This permission applies to authorized MCP clients and the built-in AI.
The selected value can enter chat history. In a file namespace, `content`
can contain the entire file. Disable the connection option and reconnect
to revoke access for both surfaces.

Ordinary `apollo_read` previews continue to mask recognized sensitive keys
and now also mask their previous values and file namespace content. A secret
under an ordinary key may still be visible. Apollo permissions still apply.
