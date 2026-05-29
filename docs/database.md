# Database Notes

## Database Choice

Use PostgreSQL for all initial services.

```text
order-service      -> order_db
inventory-service  -> inventory_db
payment-service    -> payment_db
```

For local development, these databases can run inside one PostgreSQL container.

## Database Ownership Rule

Each service owns its own database.

Rules:

- `order-service` reads and writes only `order_db`.
- `inventory-service` reads and writes only `inventory_db`.
- `payment-service` reads and writes only `payment_db`.
- Services must not join tables across databases.
- Cross-service communication happens through APIs or Kafka events.

## Existing Scripts

### order_db

Current script:

```text
database/order-db/V1__create_order_tables.sql
```

Tables:

- `orders`
- `order_items`
- `idempotency_keys`
- `outbox_events`

## Pending Scripts

To be added later:

- `database/inventory-db/V1__create_inventory_tables.sql`
- `database/payment-db/V1__create_payment_tables.sql`

