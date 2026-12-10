# flickpages

FlickDirect movie research reads: search the published catalogue, read title details and sources. flickpages is a local forwarding client for the hosted MCP service at connect.flickdirect.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_fdmd`** — Free read-only FlickDirect movie and entertainment research with canonical source links.
- **`get_fdmd_movie`** — Read a canonical movie/TV URL returned by search_fdmd. Required: `url`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/flickpages mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "flickpages": {
      "command": "npx",
      "args": ["-y", "@reneturcios/flickpages", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/flickpages
docker run --rm ghcr.io/cloudcorprecords/flickpages search_fdmd '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
flickpages search_fdmd '{}'
flickpages get_fdmd_movie '{"url":"example.com"}'
flickpages --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `FLICKPAGES_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://connect.flickdirect.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so flickpages sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `flickpages error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 2 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
