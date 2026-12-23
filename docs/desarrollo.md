# Desarrollo de Kromo Cargo

Para instalarlo y usarlo, empieza por el [README](../README.es.md).

`packages/core` contiene lo genérico de la línea Kromo y `apps/cargo`, lo específico de Kromo Cargo.

## Base de datos: SQLite o Postgres

El mismo código corre en los dos motores:

| Dónde | Motor | Cómo |
|---|---|---|
| Laptop del cliente | SQLite | Por defecto, un archivo en la carpeta de datos |
| Railway, un proyecto por cliente | SQLite en un Volume, o Postgres | Postgres si existe `DATABASE_URL` |
| SaaS multi-cliente (futuro) | Postgres | `DATABASE_URL` |

- La capa está en `packages/core/src/db.ts`: interfaz `Db` asíncrona, placeholders `?` en ambos motores y transacciones exclusivas (`BEGIN IMMEDIATE` en SQLite, *advisory lock* en Postgres) para que la app y el MCP no se pisen.
- Las fechas se guardan como texto local `AAAA-MM-DD HH:MM:SS` generado en JS. **En un servidor hay que definir `TZ=America/Mexico_City`** (o la zona del negocio); si no, "ventas de hoy" se calcula en UTC.
- Respaldos: el dueño los descarga en *Ajustes → Negocio* (SQLite: `.db`; Postgres: JSON) o con `kromo-cargo respaldo`. Se restauran con `kromo-cargo restaurar <archivo.db>`.

## Desarrollo

```sh
bun install
bun test                         # 128 pruebas con SQLite: acciones, MCP, API, concurrencia, modo servidor, registro, OAuth y contraste de la UI
bun run db:up                    # Postgres local en Docker (puerto 55440, docker-compose.pg.yml)
bun run test:pg                  # las mismas pruebas contra Postgres (una base nueva por prueba)
bun run typecheck
cd apps/cargo
bun src/cli.ts demo              # datos de demostración
bun run dev                      # UI con recarga en http://localhost:4321
bun src/cli.ts mcp               # servidor MCP por stdio
bun run build                    # ejecutable único en dist/kromo-cargo
```

Para no mezclar datos de prueba con los reales: `KROMO_DATA=/tmp/inv bun src/cli.ts …`.

Prueba end-to-end con navegador real + cliente MCP (requiere Chromium de Playwright):

```sh
bun test/e2e/flujo.ts            # CHROME_PATH=… si usas otro Chromium; SHOTS=carpeta para capturas
DATABASE_URL=postgres://…/base_vacia bun test/e2e/flujo.ts   # lo mismo sobre Postgres
bun test/e2e/remoto.ts https://<dominio> <usuario> <contraseña>   # verifica un despliegue (hace el registro si está recién instalado)
bun test/e2e/a11y.ts             # auditoría WCAG 2.2 AA: axe en todas las pantallas (Día y Noche), teclado, reflow a 320 px y texto al 200 %
```

### Accesibilidad y diseño

La UI cumple WCAG 2.2 AA y `test/e2e/a11y.ts` lo verifica en cada cambio.
- **Texto:** base de 16 px. Todos los tamaños están en `rem` (`--fs-*` en `src/ui/styles.css`), así que la UI escala con el tamaño de letra que elija la persona.
- **Colores:** los tokens de los temas Día y Noche están en el mismo archivo, y `test/contraste.test.ts` comprueba que cada par texto/fondo cumpla el contraste mínimo.
- **Logo:** está en `src/ui/assets/`: `logo.svg`, `favicon.svg` y los PNG para iOS y la app instalable.

Contenedor local como en Railway: `docker compose up -d --build`.

## Estructura

```
packages/core/src/
  actions.ts    defineAction(): nombre, descripción, input Zod, kind, roles, confirm, run, undo
  registry.ts   ejecución única: validación, permisos, confirmación en dos pasos, transacción, historial, deshacer
  mcp.ts        cada acción = una herramienta MCP (con anotaciones), más recursos e instrucciones
  http.ts       API generada desde el registro + protección CSRF / DNS rebinding
  auth.ts       sesiones, tokens de acceso, OAuth 2.1 (PKCE, registro dinámico) y limitador de intentos
  db.ts         interfaz Db para SQLite y Postgres, migraciones portables, respaldo antes de migrar
  paths.ts      carpeta de datos por sistema operativo
apps/cargo/src/
  actions/      productos, movimientos (entradas/ventas/ajustes), reportes, etiquetas, importación, negocio
  ui/           React (Bun la empaqueta y la embebe en el ejecutable)
  skill/        SKILL.md que se instala para Claude Code / Codex
  cli.ts        serve · mcp · conectar · desconectar · doctor · demo · respaldo · restaurar · contrasena · pin · salud · actualizar
  config.ts     modo local / servidor, tipo de despliegue (railway · docker · local · gestionado) y dominio propio
  server.ts     UI, API, sesiones, OAuth, MCP remoto y archivos firmados
  conectar.ts   registro del MCP en los 4 clientes (con respaldo de cada config)
site/           landing con "Copiar prompt" + recetas y scripts de instalación
```

### Agregar una acción

Escribe un `defineAction` en `apps/cargo/src/actions/` y regístralo en `app.ts`. Con eso ya tienes la herramienta MCP, el endpoint `POST /api/acciones/<nombre>` y la entrada en el historial. Para que se pueda deshacer, llama `ctx.setUndo(payload)` en `run` y define `undo`. Para pedir confirmación, haz que `confirm` regrese una vista previa.

Reglas del dominio: el stock es la suma de `movimientos` (nunca se edita ni se borra); para quitar un producto se archiva (`activo = 0`).

SQL portable (lo validan las pruebas en ambos motores): `CAST(COUNT(*) AS INTEGER)` en lugar de `COUNT(*)` (Postgres lo regresa como texto), `positivo(expr)` en lugar de `MAX(a, b)` escalar, fechas como parámetro con `ahora()` / `hoy()` (nunca `datetime('now')` ni `now()`), `db.insert()` para obtener el id y `{{pk}}` / `{{ahora}}` en las migraciones.

## Publicar un release

1. Sube la versión en `apps/cargo/package.json`.
2. `git tag v0.1.0 && git push --tags`. El workflow `release.yml` compila para linux x64/arm64, windows x64 y macOS x64/arm64 (firmados ad-hoc en un runner de macOS), y publica los binarios, `checksums.txt` y `version.txt`.

## Sitio

`site/` contiene la landing (`/`) y la receta y los scripts del ejecutable (`/install/`). El prompt de la landing apunta al [INSTALL.md](../INSTALL.md) de GitHub, que instala con Docker. La receta `site/install/cargo.md` es para el ejecutable y necesita un release publicado.

## Limitaciones conocidas

- El ejecutable pesa entre 70 y 95 MB, porque incluye el runtime de Bun, y no tiene firma de desarrollador de Apple ni de Windows.
- Todavía no hay releases publicados: la instalación recomendada es Docker desde GitHub.
- Desde una IA remota no se pueden dar de alta fotos (no tiene acceso a archivos del servidor); se suben desde la UI.
- El template de Railway se publica desde el panel de Railway (pasos en [RAILWAY.md](../RAILWAY.md)); aún no está creado.
- Los conectores de claude.ai y ChatGPT se probaron con el flujo OAuth completo de forma automatizada, pero no contra esos clientes reales: requieren una URL pública.

## Imágenes del README

Se generan con código: edita `docs/img/src/images.html` y ejecuta `docs/img/src/render.sh` (usa Chrome).
