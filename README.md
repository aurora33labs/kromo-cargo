![Kromo Cargo: your shop, run by your AI](docs/img/cover.png)

<p align="center"><b>English</b> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="https://ko-fi.com/aurora33"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support us on Ko-fi" height="36"></a></p>

# Kromo Cargo

Inventory and quick sales for a physical shop. You sell from the app and your AI (Claude, Codex, Gemini…) works on the same data: tell it "24 sodas arrived" and it records them. Everything stays in the history and can be undone.

The app is in Spanish; you can talk to your AI in any language.

![How it works: you sell or ask your AI, on the same data and with a history](docs/img/how-it-works.png)

## Install it with a prompt

Paste this into an AI agent that can run commands on your computer (Claude Code, Codex, Gemini CLI…):

```text
Install Kromo Cargo on my computer from GitHub by following https://github.com/aurora33labs/kromo-cargo/blob/main/INSTALL.md step by step. Before you run each command, tell me what it does and ask me to confirm. When you finish, open the app and help me connect it to my AI.
```

## Install it by hand

You need [Docker](https://docs.docker.com/get-docker/) and Git.

```bash
git clone https://github.com/aurora33labs/kromo-cargo && cd kromo-cargo
docker compose up -d --build
```

Open <http://localhost:8090> and create your account right away: the first person to enter becomes the owner. Your data stays on your computer, in the `kromo-datos` Docker volume.

Want it on the internet? Follow the [Railway guide](RAILWAY.md) (in Spanish).

## What it includes

![Features: quick sale, stock, QR labels, reports, Excel import and multiple users](docs/img/features.png)

It is designed for one shop with 1 to 3 users. It does **not** include partial returns, cash-drawer closing, customers or store credit, suppliers, taxes and Mexican invoices (IVA/CFDI) or printed receipts yet.

## Connect your AI

With Kromo Cargo running, use this for Claude Code:

```bash
claude mcp add --scope user kromo-cargo -- docker exec -i kromo-cargo kromo-cargo mcp
```

For the Claude desktop app and other agents, open **Ajustes → Conectar IA** (Settings → Connect AI) in the app: the settings are there, ready to copy. Then ask: *"What will run out this week?"*

## Common tasks

Run these commands inside the `kromo-cargo` folder.

| I want to… | Do this |
|---|---|
| Turn it off or on | `docker compose stop` · `docker compose start` |
| Update it | `git pull && docker compose up -d --build` |
| Use another port | `KROMO_PUERTO=9000 docker compose up -d` |
| Reset my password | `docker exec -it kromo-cargo kromo-cargo contrasena <user>` |
| Back up my data | In the app: **Ajustes → Negocio** (Settings → Business) |

## Documentation

- [INSTALL.md](INSTALL.md): step-by-step install for an AI agent
- [Railway](RAILWAY.md): put it on the internet (Spanish)
- [Server mode](docs/servidor.md): sign-in, custom domain and remote MCP (Spanish)
- [Development](docs/desarrollo.md): code, tests and releases (Spanish)
- [Security](SECURITY.md): how to report a vulnerability

## Support the project

Kromo Cargo is free. If it is useful to you, [buy us a coffee on Ko-fi](https://ko-fi.com/aurora33).

## License

[PolyForm Shield 1.0.0](LICENSE): you can use, copy, modify and share Kromo Cargo for any purpose **except offering a product or service that competes** with it or with the services Aurora33 provides using it, such as installing and maintaining it for others as a service.

**Additional permission:** a business that uses Kromo Cargo may hire anyone to install, modify, host or maintain **its own installation** for its internal use. That does not count as competing.

This is not an OSI-approved open source license: the code is visible and free to use, with that single restriction.
