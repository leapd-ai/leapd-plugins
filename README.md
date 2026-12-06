# Leapd plugins

The official Leapd plugin for Claude and Claude Code. Leapd builds and runs a business for its founder: the website, the logo, market research, customers and visibility in search. The plugin lets you do that from a conversation.

The plugin lives in [`plugins/leapd`](plugins/leapd). Its [README](plugins/leapd/README.md) says what it does, how to set it up and what data it sends.

## Install

In Claude, open the Leapd plugin page, add it, then connect Leapd on the plugin's Connectors tab and sign in.

In Claude Code:

```
/plugin marketplace add leapd-ai/leapd-plugins
/plugin install leapd@leapd
```

Then run `/mcp`, pick leapd and sign in.

## Use Leapd without the plugin

The plugin points at Leapd's server, `https://www.leapd.ai/api/mcp`. You can add that address to any app that supports remote MCP servers with OAuth sign-in. The steps for each app are at https://www.leapd.ai/mcp.

## License

MIT. See [LICENSE](LICENSE).
