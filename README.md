# Hi, I'm Brian

Developer in Ghana. I build small, secure web apps, and I publish the tools I made along the way. Everything here runs on your own computer, asks before it changes anything, and is MIT licensed.

## Tools

| | Tool | What it does |
|---|---|---|
| 🧠 | [AI Memory Starter Kit](https://github.com/bmartey/ai-memory-starter-kit) | A memory for your AI coding assistant that lasts between chats, with short codes for the jobs you repeat |
| 🤖 | [Agent Skills](https://github.com/bmartey/agent-skills) | Skills that let an AI coding agent run the tools below for you, asking first. A Claude Code plugin |
| 🛡️ | [Secure App Starter](https://github.com/bmartey/secure-app-starter) | Security standards, an app feature checklist and passkey sign-in, written for you or your AI agent to build to |
| 🔍 | [External Security Check](https://github.com/bmartey/external-security-check) | A read-only outside check of a live website: TLS, post-quantum key exchange, headers, e-mail DNS |
| 🚀 | [Local Release Pipeline](https://github.com/bmartey/local-release-pipeline) | CI, staging and release for small web apps, from your own computer, without connecting to your server |
| 🧹 | [Clean GitHub Copy](https://github.com/bmartey/clean-github-copy) | Publish a clean, general copy of a private project, with nothing private in it |
| 🔐 | [SSL Converter](https://github.com/bmartey/ssl-converter) | Convert certificates and keys between formats. Keys never leave your computer |
| 🌐 | [Domain Search](https://github.com/bmartey/domain-search) | Find the hostnames under your domain and watch their certificates and uptime |

## How they fit together

1. **Plan** an app with Secure App Starter, and keep your AI assistant's context with AI Memory Starter Kit.
2. **Ship** it with Local Release Pipeline.
3. **Check** it from the outside with External Security Check and Domain Search.
4. **Share** your own work safely with Clean GitHub Copy.

Agent Skills puts all of this in reach of an AI coding agent.

## How I build them

- Read-only by default: nothing signs in, tests lockouts or connects to a server without you.
- No secrets in code, logs or commits; every repository is scanned before it is published.
- Tests run on every change, and releases are pinned and can't be changed after publishing.

Found a problem? Open an issue, or report a security issue privately from the repository's Security tab.
