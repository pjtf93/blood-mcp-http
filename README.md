# mcp_http

MCP over HTTP for servers written in [Blood](https://github.com/anomalyco/blood). Blood's own `mcp`
package decides what to answer but only ships a stdio transport; this adds Streamable HTTP on top of
its `http` package.

> **Experimental.** It needs Blood 0.0.23, whose `mcp` and `http` packages are pre-alpha.

It speaks 2026-07-28, 2025-11-25 and 2025-06-18 on one endpoint and keeps no state between requests.

## Add it

```sh
blood pkg add github:pjtf93/blood-mcp-http@v0.1.0 --name mcp_http --caps Clock,Fs,Net,Process,Random,Scheduler
```

It stops and prints the access that `http` and its dependencies need. Add those lines to the `grants`
of your `package.blood` and run it again. If your project already depends on `http`, with its own
grants, nothing else is needed.

## Use

In your `http.App`, route GET, POST and DELETE of `/mcp` (each with its own route id) to:

```blood
match mcp_http.accept(req, config, move session) {
    .Done(response) => response,
    .Ask { exchange, event } => {
        if move event is .CallTool(call) { let _ = exchange.session.reply_tool(call.id, run_tool(call)) }
        mcp_http.finish(move exchange)
    },
}
```

`session` is a new `mcp.Session` for each request. `config.origins` lists the web pages that may call
the server; programs, which send no `Origin`, are always accepted. See `example/main.blood`.

## What it leaves to you

- **Authentication.** There is none. Keep the endpoint on a private network or check the request first.
- Rate limits, and checking tool arguments against their schema.

## What it does not do

- Event streams: progress and log messages are dropped, and there is no `subscriptions/listen`.
- `x-mcp-header`: do not use it in tool schemas, its headers are not checked.
- OAuth.

## Checks

```sh
blood check && blood test
blood build mcp_http_example.main -o /tmp/example && /tmp/example &
npx @modelcontextprotocol/conformance@0.2.0 server --url http://localhost:8931/mcp --scenario http-header-validation
npx @modelcontextprotocol/conformance@0.2.0 server --url http://localhost:8931/mcp --scenario dns-rebinding-protection
```

The full suite also reports failures, because it expects sample tools, resources and prompts that the
example does not have.

## License

[MIT](LICENSE)
