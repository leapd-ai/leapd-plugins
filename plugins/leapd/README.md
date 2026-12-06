# Leapd

Leapd builds and runs a business for its founder. This plugin puts Leapd inside Claude, so you can start from an idea or bring a business you already run, without leaving the conversation.

## What you can do

Ask for three business ideas that fit your skills, each backed by real businesses that already earn money doing something similar. Get a set of logo options and save the one you like. Have any website audited the way search engines and AI assistants read it, or find a business's real competitors. These tools are free with a Leapd account, with a daily limit on each.

Once a business is on Leapd, you can hand work to Jack, your AI co-founder. He changes the website, writes and schedules social posts, makes pictures and videos, runs ads, sends email campaigns and writes articles. His work uses that business's Leapd plan and credits, the same as on leapd.ai.

In Claude Code you can also download your Leapd site's code, edit it on your computer and send the changes to a preview. The live site changes only when you publish from Leapd.

## Set it up

1. Add the plugin.
2. Open the plugin's Connectors tab, connect Leapd and sign in on the Leapd page that opens. If you have no account yet, you create one on that page.
3. Start a new chat and say what you want, for example "Give me three business ideas for a nurse who wants a side income" or "Audit my website and tell me what to fix first".

In Claude Code, run `/mcp` after installing, pick leapd and sign in.

## Skills in this plugin

- `find-a-business-idea`: ideas that fit you, then turning one into a business.
- `start-a-business`: from an idea to a name, a market check and setup on Leapd.
- `grow-a-business`: audit a site, find competitors and set Leapd up for a business you already run.
- `work-with-jack`: pass a request to Jack, send him a file, and follow up on work he started.
- `design-a-logo`: logo options for a business name, and the files for the one you pick.
- `edit-site-code`: download, edit and send back your Leapd site's code from Claude Code.

## Data

The plugin has no code of its own. It holds these skills and the address of Leapd's server, `https://www.leapd.ai/api/mcp`. Everything the tools do happens on Leapd.

You sign in on leapd.ai, and Claude never sees your password. Each tool runs as the account that signed in and can reach only that account's businesses.

What you ask for is sent to Leapd so the tool can run: the idea or website you describe, a request for Jack, or a file you choose to add. A request to Jack is saved in that business's chat on Leapd, the same as a message typed in the Leapd dashboard, and files you add are stored with the business. In Claude Code, the code tools hand Claude a download command and a send command to run in your project folder, and only the files you changed are sent.

To disconnect, remove Leapd from the plugin's Connectors tab.

Privacy policy: https://www.leapd.ai/privacy. Terms: https://www.leapd.ai/terms. Questions: hello@leapd.ai.
