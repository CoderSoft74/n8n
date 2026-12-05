# n8n Self-Hosted — Automatización con IA

Instancia principal de n8n autoalojada con PostgreSQL como backend, node personalizado para WhatsApp y automatización de CI/CD con GitLab.

## Qué hay aquí

- **n8n** con PostgreSQL (no SQLite) como base de datos de la instancia.
- **Node personalizado `n8n-nodes-whatsable` v2.1.2** — integración con la API de Whatsable para envío y recepción de mensajes de WhatsApp.
- **Automatización GitLab** — exportación y respaldo de workflows (`backup_gitlab`, `cicd_n8n`) y métricas de pipelines (`gitlab_metrics`, `gitmetrics`).
- **Limpieza de secretos** — `fix-secrets.py` / `fix-secrets.sh` para sanear secretos en los exports.

## Arranque

```bash
docker-compose up -d
```

| Servicio | Puerto |
|----------|--------|
| n8n | 5678 |
| PostgreSQL | 5432 |

Las credenciales se configuran por variables de entorno (ver `.env.example`). **Nunca subas un `.env` real al repositorio.**

## Estructura de volúmenes

| Directorio | Montaje en el contenedor | Contenido |
|---|---|---|
| `n8ndata/` | `/home/node/.n8n` | Workflows, credenciales, base de datos, nodes personalizados |
| `postgresdata/` | `/var/lib/postgres/data` | Datos de PostgreSQL |

## Instalar otro node personalizado

```bash
cd n8ndata/nodes
npm install <nombre-del-node>
# Reiniciar n8n
docker-compose restart n8n
```

## Notas

- Los archivos JSON de workflows en otros directorios son exports de n8n: impórtalos desde la UI, no los edites a mano.
- `AGENTS.md` documenta el contexto operativo de esta instancia.

## Experiencia detrás

Automatización con n8n y GitLab CI/CD para más de 50 proyectos, con despliegues 85% más rápidos y configuración manual reducida un 70%. También construyo agentes de IA, chatbots e integraciones con la API de WhatsApp.

## Autor

Jovanni Segura Isla — Senior DevOps Engineer | Senior Oracle DBA, 25+ años de experiencia.
