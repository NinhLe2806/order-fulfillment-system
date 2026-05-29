# Order Fulfillment System

Order Fulfillment System is a Java/Spring Boot learning project focused on building a realistic backend using a microservices architecture.

## Architecture

Initial services:

- `order-service`
- `inventory-service`
- `payment-service`

Deferred services:

- `fulfillment-service`
- `notification-service`

Each service owns its own PostgreSQL database:

- `order-service` -> `order_db`
- `inventory-service` -> `inventory_db`
- `payment-service` -> `payment_db`

Cross-service communication will use Kafka events.

## Current Status

This repository currently contains early architecture and database design notes.

Implemented so far:

- architecture draft for the microservices design
- initial `order_db` schema script

Not implemented yet:

- Spring Boot service code
- Docker Compose setup
- Kafka setup
- Redis setup
- CI/CD pipeline

## Repository Structure

```text
order-fulfillment-system/
  database/
    order-db/
      V1__create_order_tables.sql
  docs/
    architecture.md
    database.md
  README.md
```

## Main Order Flow

```text
POST /orders
  -> order-service creates order with PENDING status
  -> order-service publishes OrderCreatedEvent
  -> inventory-service reserves stock
  -> inventory-service publishes inventory result event
  -> payment-service processes payment after inventory reservation
  -> payment-service publishes payment result event
  -> order-service updates final order status
```

## Documents

- [Architecture Notes](docs/architecture.md)
- [Database Notes](docs/database.md)

