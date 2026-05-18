# tpv-restaurante

Sistema TPV (Terminal Punto de Venta) para restaurante, construido como proyecto de portfolio para demostrar dominio del stack:

**Java 21 · Spring Boot 3.3 · Spring WebFlux · Kafka Streams · JPA · PostgreSQL · OpenAPI 3.1 · Liquibase · Maven multi-módulo**

---

## Arquitectura

```
Tablet camarero / Dashboard maître / TPV caja
           │
    ┌──────▼──────┐
    │  tpv-api    │  Spring WebFlux — REST + SSE — OpenAPI spec
    └──────┬──────┘
           │ produce eventos
    ┌──────▼──────┐
    │    Kafka    │  Tópicos: orders · kitchen-status · table-state-changelog · payments
    └──────┬──────┘
           │ consume / procesa
    ┌──────▼──────┐
    │ tpv-streams │  Kafka Streams — KTables de estado · topologías · alertas
    └──────┬──────┘
           │ persiste / notifica
    ┌──────┬──────┬──────┐
    │orders│tables│billing│  JPA → PostgreSQL
    └──────┴──────┴──────┘
```

## Módulos Maven

| Módulo         | Responsabilidad                                          |
|----------------|----------------------------------------------------------|
| `tpv-domain`   | Records, enums y eventos compartidos (sin Spring)        |
| `tpv-api`      | WebFlux: endpoints REST + SSE, producer Kafka, OpenAPI   |
| `tpv-streams`  | Kafka Streams: KTables de mesas, topologías de cocina    |
| `tpv-orders`   | Consumidor Kafka + persistencia JPA de pedidos           |
| `tpv-tables`   | Consumidor Kafka + histórico de ocupación de mesas       |
| `tpv-billing`  | Tickets, splits con transaccionalidad ACID               |
| `tpv-infra`    | docker-compose (Kafka + PostgreSQL + Kafka UI)           |

## Tópicos Kafka

| Tópico                    | Productor      | Consumidor                     |
|---------------------------|----------------|--------------------------------|
| `orders`                  | tpv-api        | tpv-streams                    |
| `kitchen-status`          | tpv-streams    | tpv-orders · tpv-api (SSE)     |
| `table-state-changelog`   | tpv-streams    | tpv-tables · tpv-api (SSE)     |
| `payments`                | tpv-api        | tpv-streams · tpv-billing      |
| `blocked-splits`          | tpv-streams    | tpv-billing                    |

## Arrancar en local

### Prerequisitos
- Java 21+
- Docker + Docker Compose
- Maven 3.9+

### 1. Infraestructura

```bash
cd tpv-infra
docker compose up -d
```

Servicios disponibles:
- PostgreSQL: `localhost:5432`
- Kafka: `localhost:9092`
- Kafka UI: `http://localhost:8090`

### 2. Compilar todo

```bash
./mvnw clean install -DskipTests
```

### 3. Arrancar servicios (orden recomendado)

```bash
# Terminal 1 — Streams primero (necesita Kafka listo)
cd tpv-streams && ./mvnw spring-boot:run

# Terminal 2 — Orders consumer
cd tpv-orders && ./mvnw spring-boot:run

# Terminal 3 — Tables consumer
cd tpv-tables && ./mvnw spring-boot:run

# Terminal 4 — Billing consumer
cd tpv-billing && ./mvnw spring-boot:run

# Terminal 5 — API gateway (último, expone los endpoints)
cd tpv-api && ./mvnw spring-boot:run
```

### 4. API

Swagger UI: http://localhost:8080/swagger-ui.html

Endpoints principales:
```
POST   /api/orders                   → Crear pedido
GET    /api/tables                   → Estado de todas las mesas
PATCH  /api/tables/{id}/status       → Cambiar estado de mesa
GET    /api/kitchen/stream           → SSE: eventos de cocina en tiempo real
GET    /api/tables/stream            → SSE: cambios de estado de mesas en tiempo real
POST   /api/billing/close            → Cerrar ticket de mesa
POST   /api/billing/split            → Dividir cuenta entre comensales
```

## Fases de desarrollo

- [x] **Fase 1** — Infraestructura, módulos Maven, dominio, docker-compose
- [ ] **Fase 2** — Flujo de pedidos end-to-end (orders → Kafka → Streams → JPA)
- [ ] **Fase 3** — Dashboard reactivo SSE (kitchen stream + table stream)
- [ ] **Fase 4** — Facturación y splits ACID

## Decisiones técnicas relevantes

**¿Por qué WebFlux devuelve 202 y no 200 al crear un pedido?**
Porque el 202 es honesto: el API publicó el evento en Kafka pero no sabe aún si la cocina lo procesó.

**¿Por qué KTable y no consultar Postgres para el estado de la mesa?**
La KTable mantiene el estado agregado en memoria, versionado por Kafka. Kafka Streams actualiza el estado de la mesa 4 sin hacer ninguna query.

**¿Por qué JPA para billing y no solo Kafka?**
Los splits requieren transaccionalidad ACID estricta: que la suma de pagos parciales sea exactamente igual al total del ticket, sin race conditions si dos comensales pagan al mismo milisegundo.
