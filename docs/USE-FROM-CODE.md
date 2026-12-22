# Use it from code or an agent

[Back to the front page](../README.md)

## Ask it from code or an agent

No key needed. Demo answers are cacheable at the edge (`GET`), your own
documents use `POST` against a private workspace.

```sh
curl -s 'https://voice-memory-beige.vercel.app/api/public/answer?case=health&q=Has%20creatinine%20gone%20up%20since%20September%3F'
# {"lead":{"verdict":"NOT_COMPARABLE","text":"I can't compare your two Creatinine results: ...",
#          "citations":[{"title":"a-2026-10-amended.pdf","quote":"| Creatinine | 106 | μmol/L | 62-115 |  |", ...}]}}
```

Pass `lead.text` and its citations on as given; only `LATEST` and
`COMPARED` state a value. Full contract: [`site/openapi.json`](../site/openapi.json),
summary for language models: [`site/llms.txt`](../site/llms.txt).

With `VM_CLOSEST_LINE=on` (off in production), an abstention may carry
`closest`: the sentence a reworded question most plausibly points at, as a
pointer, never the answer. It stays off because on outside data it is right
65 to 82% of the time when shown (see [docs/PARAPHRASE-RETRIEVAL.md](PARAPHRASE-RETRIEVAL.md)).

### As an MCP server

Both transports offer `ask_records`, `list_cases`, `create_workspace` and
`workspace_status`. Local stdio also offers `add_document_text` and, when
allowed folders are configured, `upload_document`. No keys.

**Remote (nothing to install):** add
`https://voice-memory-beige.vercel.app/api/public/mcp` as a custom connector
(Streamable HTTP, MCP 2025-06-18, stateless JSON). It calls the engine's own
public API, so the same rate limits and refusals apply. It does not offer document imports: this stateless transport cannot ask
the person to confirm a disclosure. It can ask the fictional demo cases or
an existing workspace; it cannot add documents through MCP HTTP.

**Local (stdio):** `mcp/server.mjs`, zero dependencies.

```json
{
  "mcpServers": {
    "voice-memory": {
      "command": "node",
      "args": ["/path/to/voice-memory/mcp/server.mjs"]
    }
  }
}
```

`upload_document` reads a local file, so an agent misled by a prompt could
try to send anything on disk. It is off, and not even listed, until
`VM_MCP_UPLOAD_ROOTS=/path/a:/path/b` names the folders it may read. Even
then it only accepts PDF, DOCX, PNG, JPEG, TXT and MD files under 4 MB, never
from a hidden folder (`.ssh`, `.aws`, ...), judged by the real path after
symlinks, and it asks the person before each file leaves the computer
(MCP elicitation: file name, size, path and destination). A client that
cannot ask is refused, including when the legacy `VM_MCP_UPLOAD_CONFIRM=off`
variable is set. `add_document_text` also requires elicitation, showing the
text, name, destination and short-lived retention before anything is sent.
`VM_API_BASE` points it at another deployment.

Checked with the official MCP SDK client over stdio (direct and through a
symlink) and Streamable HTTP, and with Claude Code (`claude mcp list`:
Connected). Regression tests: `tests/mcp.test.mjs`.
