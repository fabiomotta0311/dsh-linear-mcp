# Linear for DeepSeek Harness

Connects the agent to your Linear workspace through Linear's official MCP server: it can list,
search, create and update issues, projects, documents and comments.

## Which Linear integration should I use?

This is an independent community bundle, not the official DeepSeek Harness connector.
The current DSH release candidate (`0.4.0-rc.2`, verified 2026-12-31) publishes
[`@deepseek-ai/dsh-linear`](https://www.npmjs.com/package/@deepseek-ai/dsh-linear),
which is listed in DSH's official connector catalog and handles OAuth through the
host's shared MCP manager. Prefer that connector for compatible Web/Desktop profiles:

```sh
dsh plugin --profile web add @deepseek-ai/dsh-linear
```

This package is retained as a separate, proxy-based option for existing installations;
compatibility with individual older DSH releases must be checked. Do not enable both
Linear integrations in the same profile: both use the `linear` MCP server name.
When switching, remove this bundle, install the official connector and authorize
through its Linear account page. Existing `mcp-remote` credentials are not migrated.

## Install

```sh
dsh plugin --profile web add dsh-linear-mcp
```

Restart the profile. The first tool call opens a browser tab for the Linear sign-in; after you
approve it, the proxy caches the token in `~/.mcp-auth` and renews it in the background, so the
sign-in happens once per machine.

Requires Node.js on `PATH` (the connection runs through `npx mcp-remote`). Nothing else is
installed into the profile.

## Use

Ask in ordinary language — the agent picks the tool:

- *"open a bug for the login timeout, high priority, in the mobile team"*
- *"what is in progress for me this week?"*
- *"comment on ENG-42 that the migration landed behind a flag"*
- *"summarise the project and post it as a status update"*

## Limitations

- **Your permissions apply.** Anything you cannot do in Linear, the agent cannot either.
- **Writes are real.** Issues, comments and status updates notify teammates as usual.
- **MCP, not a mirror.** There is no local copy and no offline mode; every call reaches Linear.
- **Remote server.** Linear's hosted endpoint receives the request; the token is stored by
  `mcp-remote`, not by this bundle.
- **No API key is bundled.** If your organisation forbids OAuth apps, point the row at a personal
  API key instead (see below) and manage that key yourself.

## Using a personal API key instead of OAuth

Replace the inserted row's config in your profile's `cordis.patch.yml` with a `streamable-http`
transport and a bearer header read from the environment:

```yaml
- replace:
    - id: mcp-linear
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: linear
        transport: streamable-http
        url: https://mcp.linear.app/mcp
        headers:
          Authorization: !!js '`Bearer ${process.env.LINEAR_API_KEY}`'
        toolCallTimeoutMs: 60000
        failOnStartupError: false
```

`LINEAR_API_KEY` at user level, never in the YAML.

## Remove

```sh
dsh plugin --profile web remove dsh-linear-mcp
```

Removing the bundle does not revoke the OAuth grant. The proxy may retain its cached
credentials under `~/.mcp-auth` (the exact layout depends on the installed proxy version).
Revoke the authorization in Linear itself if you no longer need it. If clearing local
credentials, follow the installed proxy's [documentation](https://www.npmjs.com/package/mcp-remote)
and remove only the intended Linear credentials; other MCP connections may share that folder.

## How it works

The bundle inserts one row: `@deepseek-ai/dsh-mcp-client` pointed at
`https://mcp.linear.app/mcp` through `mcp-remote`. The patch is readable in
[`cordis.patch.yml`](cordis.patch.yml) and can be overridden row by row from your own profile
layer.

## Author

Fabio Motta — [github.com/fabiomotta0311](https://github.com/fabiomotta0311).

## License

MIT.
