![Kromo Cargo: tu tienda, operada por tu IA](docs/img/cover.es.png)

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

<p align="center"><a href="https://ko-fi.com/aurora33"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Apóyanos en Ko-fi" height="36"></a></p>

# Kromo Cargo

Inventario y venta rápida para una tienda física. Tú cobras desde la app y tu IA (Claude, Codex, Gemini…) trabaja con los mismos datos: le dices «llegaron 24 refrescos» y lo registra. Todo queda en el historial y se puede deshacer.

![Cómo funciona: tú vendes o le pides a tu IA, sobre los mismos datos y con historial](docs/img/how-it-works.es.png)

## Instálalo con un prompt

Pega esto en un agente de IA que pueda ejecutar comandos en tu computadora (Claude Code, Codex, Gemini CLI…):

```text
Instala Kromo Cargo en mi computadora desde GitHub siguiendo paso a paso https://github.com/aurora33labs/kromo-cargo/blob/main/INSTALL.md. Antes de ejecutar cada comando, explícame qué hará y pídeme confirmación. Al terminar, abre la app y ayúdame a conectarla con mi IA. Háblame en español.
```

## Instálalo a mano

Necesitas [Docker](https://docs.docker.com/get-docker/) y Git.

```bash
git clone https://github.com/aurora33labs/kromo-cargo && cd kromo-cargo
docker compose up -d --build
```

Abre <http://localhost:8090> y crea tu cuenta de inmediato: la primera persona que entra queda como dueña. Tus datos se guardan en tu computadora, en el volumen `kromo-datos` de Docker.

¿Lo quieres en internet? Sigue la guía de [Railway](RAILWAY.md).

## Qué incluye

![Funciones: venta rápida, inventario, etiquetas QR, reportes, importación de Excel y varios usuarios](docs/img/features.es.png)

Está pensado para una sucursal con 1 a 3 usuarios. Todavía **no** incluye devoluciones parciales, corte de caja, clientes o fiado, proveedores, IVA/CFDI ni tickets impresos.

## Conecta tu IA

Con Kromo Cargo encendido, ejecuta esto para Claude Code:

```bash
claude mcp add --scope user kromo-cargo -- docker exec -i kromo-cargo kromo-cargo mcp
```

Para Claude de escritorio y otros agentes, abre **Ajustes → Conectar IA** en la app: ahí está la configuración lista para copiar. Después pregunta: *«¿Qué se me va a acabar esta semana?»*

## Tareas comunes

Ejecuta los comandos dentro de la carpeta `kromo-cargo`.

| Quiero… | Hacer |
|---|---|
| Apagarlo o encenderlo | `docker compose stop` · `docker compose start` |
| Actualizarlo | `git pull && docker compose up -d --build` |
| Usar otro puerto | `KROMO_PUERTO=9000 docker compose up -d` |
| Recuperar mi contraseña | `docker exec -it kromo-cargo kromo-cargo contrasena <usuario>` |
| Respaldar mis datos | En la app: **Ajustes → Negocio** |

## Documentación

- [INSTALL.md](INSTALL.md): instalación paso a paso para un agente de IA (en inglés)
- [Railway](RAILWAY.md): ponerlo en internet
- [Modo servidor](docs/servidor.md): acceso, dominio propio y MCP remoto
- [Desarrollo](docs/desarrollo.md): código, pruebas y releases
- [Seguridad](SECURITY.md): cómo reportar una vulnerabilidad

## Apoya el proyecto

Kromo Cargo es gratis. Si te sirve, [invítanos un café en Ko-fi](https://ko-fi.com/aurora33).

## Licencia

[PolyForm Shield 1.0.0](LICENSE): puedes usar, copiar, modificar y distribuir Kromo Cargo para cualquier fin, **excepto para ofrecer un producto o servicio que compita** con Kromo Cargo o con los servicios que Aurora33 presta usándolo (por ejemplo, instalarlo y mantenerlo a terceros como servicio).

**Permiso adicional:** un negocio que usa Kromo Cargo puede contratar a cualquier persona o empresa para instalar, modificar, alojar o mantener **su propia instalación**, para su uso interno. Eso no cuenta como competir.

No es una licencia open source aprobada por la OSI: el código está a la vista y es gratis de usar, con esa única restricción.
