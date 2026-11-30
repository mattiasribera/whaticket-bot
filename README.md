# whaticket-bot

Extensión de [WhaTicket](https://github.com/canove/whaticket) (sistema de tickets sobre WhatsApp) con bots conversacionales, moderación de grupos, reenvío automático, mensajes programados y un agente de IA.

## Origen y alcance

Este repositorio parte del código abierto de **WhaTicket** de [canove](https://github.com/canove/whaticket), publicado bajo licencia MIT (ver [`LICENSE`](LICENSE)). La base —tickets, colas, contactos, usuarios, conexión con WhatsApp mediante whatsapp-web.js o whaileys— es trabajo del proyecto original. El README original se conserva en [`docs/UPSTREAM_README.md`](docs/UPSTREAM_README.md).

Los módulos descritos a continuación son el aporte propio de este fork, agregados en el commit `0a9a23e`.

## Módulos agregados

Cada módulo tiene modelo Sequelize con su migración, servicios y rutas REST en el backend; todos salvo el agente de IA tienen además una página de administración en el frontend.

- **FlowBot**: bots con menú jerárquico (nodos de menú, mensaje y redirección), activados por palabras clave, con sesiones que expiran, comando `#` para volver al menú y vista previa desde la interfaz. Guía de uso en [`docs/FLOWBOT.md`](docs/FLOWBOT.md) y referencia de la API en [`docs/FLOWBOT-API.md`](docs/FLOWBOT-API.md).
- **Bot Cajero** (moderación y asistencia en grupos):
  - Bienvenida a nuevos participantes, reglas antispam que borran mensajes, respuestas automáticas a preguntas frecuentes y modo silencio por franja horaria.
  - Comandos en el grupo (`ayuda`, `reglas`, `horarios`, `partidos`) y comandos privados para administradores (`/warn`, `/ban`, `/mute`, `/recordar`, `/encuesta`, `/sorteo`, `/stats`, `/export`, entre otros).
  - Recordatorios, mensajes para reactivar grupos inactivos, stickers, alertas a administradores y registro de acciones.
- **Reenvío automático**: reenvía imágenes de un grupo de origen a un grupo de destino, agrupando las imágenes recientes por cercanía en el tiempo y con pausa entre envíos; guarda un historial de reenvíos.
- **Reglas de bot**: respuestas automáticas por palabra clave o expresión regular.
- **Mensajes programados** y **tareas cron** configurables desde la interfaz.
- **Agente de IA**: usa un modelo compatible con la API de chat completions para decidir acciones, con herramientas para enviar mensajes, consultar datos y gestionar reglas de bot; sus instrucciones se gestionan con la API REST (`/agent-instructions`).

## Stack

- **Backend**: Node.js, TypeScript, Express, Sequelize (MySQL/MariaDB), Socket.IO, whatsapp-web.js y whaileys
- **Frontend**: React 16, Material UI 4, Vite
- **Infraestructura**: Docker Compose (backend, frontend con Nginx y MariaDB)

## Ejecutar localmente

Requisitos: Node.js 18 o superior, MySQL o MariaDB, y Chrome/Chromium si se usa el proveedor whatsapp-web.js.

### Backend

```bash
cd backend
cp .env.example .env    # completar base de datos, JWT y, opcionalmente, AI_API_KEY / AI_MODEL
npm install
npm run build
npx sequelize db:migrate
npx sequelize db:seed:all
npm start
```

Para desarrollo: `npm run dev`.

### Frontend

```bash
cd frontend
cp .env.example .env    # URL del backend
npm install
npm run dev
```

Después de iniciar sesión, conectar un número de WhatsApp escaneando el código QR desde la sección de conexiones.

### Docker

```bash
cp .env.example .env
docker compose up -d --build
```

## Estado

En desarrollo.

- Los módulos nuevos no tienen pruebas automatizadas; las pruebas existentes (`backend/src/__tests__`) son las del proyecto original y cubren servicios de usuario.
- El agente de IA llama a un endpoint fijo definido en `AiAgentService.ts`; cambiar de proveedor requiere modificar el código.
- WhatsApp no permite clientes no oficiales; usar este sistema puede provocar el bloqueo del número.

## Licencia

MIT, heredada del proyecto original. Ver [`LICENSE`](LICENSE).
