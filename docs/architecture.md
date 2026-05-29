# Order Fulfillment System - Architecture Notes

## Architecture Style

The system uses a microservices architecture.

Initial services:

- `order-service`
- `inventory-service`
- `payment-service`

Deferred services:

- `fulfillment-service`
- `notification-service`

The initial goal is to keep the microservice scope small enough to build, debug, and understand properly.

## Service Responsibilities

### Order Service

Responsibilities:

- Receive create order requests.
- Store order and order item data.
- Manage the order lifecycle.
- Receive inventory and payment result events.
- Update order status based on event outcomes.
- Provide APIs for querying order status.

Owns database:

- `order_db`

Main tables:

- `orders`
- `order_items`
- `outbox_events`
- `idempotency_keys`

Initial order statuses:

- `PENDING`
- `INVENTORY_RESERVED`
- `INVENTORY_REJECTED`
- `PAYMENT_PENDING`
- `PAID`
- `PAYMENT_FAILED`
- `CANCELLED`
- `COMPLETED`

### Inventory Service

Responsibilities:

- Store product inventory.
- Reserve stock when an order is created.
- Reject reservation when stock is insufficient.
- Release reserved stock when payment fails or order is cancelled.
- Protect stock updates from race conditions.

Owns database:

- `inventory_db`

Main tables:

- `products`
- `inventory`
- `stock_reservations`
- `outbox_events`

Important concerns:

- optimistic locking
- pessimistic locking if needed
- stock consistency
- duplicate event handling

### Payment Service

Responsibilities:

- Simulate payment processing.
- Store payment attempts.
- Support multiple payment methods later.
- Publish payment result events.

Owns database:

- `payment_db`

Main tables:

- `payments`
- `outbox_events`

Initial payment statuses:

- `PENDING`
- `SUCCEEDED`
- `FAILED`

Future design pattern:

- Strategy pattern for payment providers, for example `COD`, `CREDIT_CARD_FAKE`, and `WALLET_FAKE`.

### Fulfillment Service

Deferred.

Future responsibilities:

- Consume successful payment events.
- Start fulfillment.
- Mark order as fulfilling or completed.

### Notification Service

Deferred.

Future responsibilities:

- Consume order, inventory, and payment events.
- Send email, SMS, or console notifications.

## High-Level Architecture

```text
Client / API Consumer
        |
        v
+------------------+
|  order-service   |
|  REST API        |
|  order_db        |
+--------+---------+
         |
         | OrderCreatedEvent
         v
+------------------+
|      Kafka       |
+---+----------+---+
    |          |
    |          |
    v          v
+---------------------+      +-------------------+
| inventory-service   |      | payment-service   |
| inventory_db        |      | payment_db        |
+----------+----------+      +---------+---------+
           |                           |
           | InventoryReservedEvent    |
           | InventoryRejectedEvent    |
           | PaymentSucceededEvent     |
           | PaymentFailedEvent        |
           v                           v
        +-------------------------------+
        |             Kafka             |
        +---------------+---------------+
                        |
                        v
                 +--------------+
                 | order-service|
                 | update order |
                 +--------------+
```

## Database Ownership

Each service owns its own database.

```text
order-service
  -> order_db

inventory-service
  -> inventory_db

payment-service
  -> payment_db
```

Rules:

- A service must not directly read or write another service's database.
- Cross-service communication happens through APIs or events.
- For this project, Kafka events are the main communication mechanism for the order flow.

## Main Event Flow

```text
1. Client calls POST /orders on order-service.
   |
   v
2. order-service creates an order with PENDING status.
   |
   v
3. order-service publishes OrderCreatedEvent.
   |
   v
4. inventory-service consumes OrderCreatedEvent.
   |
   v
5. inventory-service tries to reserve stock.
   |
   +--> If reservation succeeds:
   |      publish InventoryReservedEvent
   |
   +--> If reservation fails:
          publish InventoryRejectedEvent
```

```text
6. payment-service consumes InventoryReservedEvent.
   |
   v
7. payment-service creates a payment attempt.
   |
   +--> If payment succeeds:
   |      publish PaymentSucceededEvent
   |
   +--> If payment fails:
          publish PaymentFailedEvent
```

```text
8. order-service consumes result events.
   |
   +--> InventoryReservedEvent:
   |      update order to INVENTORY_RESERVED or PAYMENT_PENDING
   |
   +--> InventoryRejectedEvent:
   |      update order to INVENTORY_REJECTED or CANCELLED
   |
   +--> PaymentSucceededEvent:
   |      update order to PAID
   |
   +--> PaymentFailedEvent:
          update order to PAYMENT_FAILED or CANCELLED
```

## Event List

Initial events:

- `OrderCreatedEvent`
- `InventoryReservedEvent`
- `InventoryRejectedEvent`
- `PaymentSucceededEvent`
- `PaymentFailedEvent`

Future events:

- `OrderCancelledEvent`
- `InventoryReleasedEvent`
- `FulfillmentStartedEvent`
- `OrderCompletedEvent`

## Consistency Model

The system uses eventual consistency between services.

Example:

```text
POST /orders
  -> returns order with PENDING status

Later:
  -> inventory-service reserves stock
  -> payment-service processes payment
  -> order-service updates final status
```

There is no single database transaction across `order-service`, `inventory-service`, and `payment-service`.

Each service manages its own local transaction.

## Outbox Pattern

Each service that publishes events should use an outbox table.

Reason:

- The service updates its own database and inserts an outbox event in the same local transaction.
- A background publisher reads pending outbox events and publishes them to Kafka.
- After successful publish, the event is marked as published.

Example in `order-service`:

```text
Local transaction:
  - insert order
  - insert order_items
  - insert outbox_events row for OrderCreatedEvent

Async publisher:
  - read pending outbox event
  - publish to Kafka
  - mark as published
```

## Idempotency

`order-service` should support idempotency for `POST /orders`.

Client sends:

```text
Idempotency-Key: <unique-key>
```

Expected behavior:

- First request creates the order.
- Repeated request with the same key returns the original result.
- Repeated request must not create duplicate orders.

Kafka consumers should also be idempotent because Kafka delivery is at-least-once.

## Initial API Direction

### Order Service

```text
POST /orders
GET /orders/{orderId}
GET /orders?customerId=&status=
```

### Inventory Service

Initial APIs are optional if inventory updates are event-driven.

Useful admin/test APIs:

```text
POST /products
POST /inventory
GET /inventory/{productId}
```

### Payment Service

Initial APIs are optional if payment starts from events.

Useful test APIs:

```text
GET /payments/{paymentId}
GET /payments?orderId=
```

## Initial Repository Structure

```text
order-fulfillment-system/
  order-service/
  inventory-service/
  payment-service/
  docker-compose.yml
  docs/
    architecture.md
    database.md
    events.md
```

