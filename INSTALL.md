# Installing Kromo Cargo: a guide for AI agents

Written for an AI agent that can run shell commands (Claude Code, Codex, Gemini CLI…). People can follow it too.

**Goal:** Kromo Cargo, downloaded from GitHub, running in Docker at `http://localhost:8090`, with the owner account created by the user and their AI connected.

## Rules for the agent

1. Talk to the user in their language. Before each command, say in one sentence what it does and ask for confirmation.
2. Never ask for passwords in the chat: the user types them in the browser.
3. Never run `docker compose down -v` or delete the `kromo_kromo-datos` volume: it holds the shop's data.
4. If the container `kromo-cargo` already exists, it is an earlier install: go to [Update](#update) instead of creating another.
5. Check every step before going on. Kromo Cargo's own messages are in Spanish.

## 1. Check the requirements

```bash
docker info --format '{{.ServerVersion}}'
docker compose version
git --version
```

If Docker is missing or stopped, ask the user to install or open it: <https://docs.docker.com/get-docker/>.

## 2. Download it from GitHub

```bash
git clone https://github.com/aurora33labs/kromo-cargo
cd kromo-cargo
```

## 3. Start it

```bash
docker compose up -d --build
```

The app is reachable only from this computer. Two optional settings go before the command, for example `KROMO_PUERTO=9000 TZ=America/Bogota docker compose up -d --build`:

- `KROMO_PUERTO`: another port, if 8090 is busy.
- `TZ`: the shop's time zone, used for "today's sales". The default is `America/Mexico_City`.

To keep them for later starts, write them in a `.env` file in this folder.

**Check:** `curl -fsS http://localhost:8090/salud` returns `"ok":true`.

## 4. Create the owner account

Open <http://localhost:8090> and ask the user to create their username and password now. The first person to register becomes the owner.

## 5. Connect their AI

The connection goes straight to the container, without tokens. The container must be running.

- **Claude Code:**

  ```bash
  claude mcp add --scope user kromo-cargo -- docker exec -i kromo-cargo kromo-cargo mcp
  ```

- **Codex:**

  ```bash
  codex mcp add kromo-cargo -- docker exec -i kromo-cargo kromo-cargo mcp
  ```

- **Claude desktop app:** add this to `claude_desktop_config.json` (Settings → Developer → Edit config). Back the file up first and keep any servers already in it:

  ```json
  {
    "mcpServers": {
      "kromo-cargo": {
        "command": "docker",
        "args": ["exec", "-i", "kromo-cargo", "kromo-cargo", "mcp"]
      }
    }
  }
  ```

- **Other agents:** use `http://localhost:8090/mcp` with a token created in **Ajustes → Conectar IA**.

The user has to restart their AI app to see the tools.

## 6. Tell the user

- The app is at <http://localhost:8090>. It starts again whenever Docker does.
- To bring in a catalog from Excel or CSV, use the import option in the app: it shows a preview before saving.
- A first question for their AI: "What will run out this week?"
- To turn it off: `docker compose stop` in the `kromo-cargo` folder. To turn it on: `docker compose start`.
- Backups are in **Ajustes → Negocio**.

## Update

Ask the user to download a backup in **Ajustes → Negocio** first. Then, in the `kromo-cargo` folder:

```bash
git pull
docker compose up -d --build
```

## Troubleshooting

| Problem | What to do |
|---|---|
| `port is already allocated` | Start it with another port: `KROMO_PUERTO=9000`. |
| The page doesn't open | Run `docker compose ps` and `docker compose logs --tail 50`. |
| Forgotten password | The user runs `docker exec -it kromo-cargo kromo-cargo contrasena <user>` in their own terminal. |
| The AI doesn't see the tools | Check that the container is running (`docker ps`) and restart the AI app. |
| Uninstall, keeping the data | `docker compose down` and `claude mcp remove --scope user kromo-cargo`. |
