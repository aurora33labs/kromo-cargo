# Modo servidor

Cómo se comporta Kromo Cargo en Docker y en Railway. Para desplegarlo en Railway, consulta [RAILWAY.md](../RAILWAY.md).

La misma app corre como servicio web cuando existe `KROMO_URL_PUBLICA`, `RAILWAY_PUBLIC_DOMAIN` o `KROMO_MODO=servidor` (la imagen Docker lo trae):

- Escucha en `0.0.0.0:$PORT` y acepta solo su dominio (y `/salud` para el healthcheck).
- **Inicio de sesión obligatorio con usuario y contraseña.** El primer dueño se registra desde la UI. En un equipo donde ya se entró con contraseña, se cambia de cajero con un **PIN de caja** (único por persona).
- **Dominio propio desde la UI** (*Ajustes → Dominio*): se acepta al instante y pasa a ser la URL pública, sin variables.
- Sesiones en cookie HttpOnly guardadas en la base (sobreviven reinicios) y bloqueo de fuerza bruta por IP y global.
- **MCP remoto en `/mcp`** (Streamable HTTP, sin estado):
  - **OAuth 2.1** con PKCE y registro dinámico, para los conectores de claude.ai y ChatGPT. La autorización se da con el usuario y la contraseña de un dueño.
  - **Tokens de acceso** para Claude Code, Gemini CLI y otros agentes.
  - Todo se administra y desconecta en *Ajustes → Conectar IA*.
- Una IA remota no puede leer archivos del servidor: solo usa lo subido a la app o manda el contenido (CSV) directamente. Los PDF y Excel generados se entregan con enlaces firmados que caducan en 1 hora.

La imagen está en `Dockerfile` y la configuración de Railway en `railway.json`.

## Dónde detecta que corre

En Railway y en Docker, la primera persona que abre la app crea la cuenta del dueño ("Crea tu cuenta"); no hay variables obligatorias. La app detecta dónde corre (`RAILWAY_*`, `/.dockerenv`, o `KROMO_DESPLIEGUE`). Con eso adapta las instrucciones de *Ajustes → Conectar IA* y muestra, solo en local y en Docker, un aviso discreto para ofrecer la versión en la nube (tarjeta en *Ajustes → Negocio* y un aviso como máximo una vez por semana). `KROMO_DESPLIEGUE=gestionado` oculta la promoción y el enlace de apoyo (Ko-fi).
