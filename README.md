# 🗺️ Switchboard — Roadmap Service

Structured learning roadmaps made of assignments and tasks. Integrates with the Workspace Service (to pin roadmaps to workspaces) and Portfolio Service (for user context) via OpenFeign — Eureka handles load balancing so no URLs are hard-coded.

`Java 17` `Spring Boot 3.5.7` `PostgreSQL` `OpenFeign` `Prometheus`

## Architecture

```mermaid
graph LR
    GW["API Gateway"] --> RS["Roadmap Service"]
    RS --> PG[("PostgreSQL")]
    RS -->|Feign lb://| WS["Workspace Service"]
    RS -->|Feign lb://| PS["Portfolio Service"]
```

## Key Decisions
| Decision | Choice | Why |
|---|---|---|
| Service calls | OpenFeign + Eureka | Declarative, load-balanced, no hard-coded URLs |
| Data model | Roadmap → Tasks (1:N) | Simple ordered task list per roadmap assignment |
| Workspace link | `POST /{id}/workspace` | Loose coupling — roadmap doesn't own workspace data |

## Endpoints
```
POST   /api/v1/roadmap/               create assignment
GET    /api/v1/roadmap/               list assignments
GET    /api/v1/roadmap/{id}           get assignment
PUT    /api/v1/roadmap/{id}           update
DELETE /api/v1/roadmap/{id}           delete
POST   /api/v1/roadmap/{id}/workspace link to workspace

POST   /api/v1/tasks/                 create task
GET    /api/v1/tasks/roadmap/{id}     tasks for roadmap
PUT    /api/v1/tasks/{id}             update task
DELETE /api/v1/tasks/{id}             delete task
```

## Running
```bash
./mvnw spring-boot:run
# Needs: PostgreSQL
# Depends on: service-discovery :8761, config-server :8888, workspace-service
```
Swagger UI: `http://localhost:<port>/swagger-ui.html`
