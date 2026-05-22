# S3-READDB Evaluation Guide — Amazon M3 Project

This guide explains **S3-READDB** thoroughly, step by step, using the latest `M3(5).zip` structure you shared. It is written so you can answer both **technical questions** and **conceptual evaluation questions**.

---

## 0. Quick Summary

**S3-READDB** is the part of M3 where **order-service becomes the official owner and provider of order read data**.

In M1/M2, multiple services could read the same shared PostgreSQL database. For example:

- `user-service` could query `orders` directly to calculate a user's order summary.
- `product-service` could query `order_items` directly to calculate product sales.
- `billing-service` could query order items directly to validate an order.
- `shipping-service` could query orders directly to check whether an order exists.

In M3, this is no longer allowed.

Each service owns its own PostgreSQL database. That means:

```text
user-service    owns user-postgres
product-service owns product-postgres
order-service   owns order-postgres
shipping-service owns shipping-postgres
billing-service owns billing-postgres
```

So, if another service needs order information, it must call **order-service** using HTTP/Feign.

In one sentence:

> S3-READDB exposes order read endpoints from order-service so other services can get order data without directly connecting to the order database.

---

## 1. Why S3-READDB Exists

### The old problem

Before M3, the system had one shared PostgreSQL database. That made it easy to write SQL joins like:

```sql
SELECT *
FROM orders
JOIN order_items ON order_items.order_id = orders.id
JOIN products ON products.id = order_items.product_id;
```

But this breaks microservice independence because one service becomes dependent on another service's tables.

For example:

- `product-service` should not know the internal structure of `orders`.
- `user-service` should not query `orders`.
- `order-service` should not query `products` or `shipping_addresses`.

### The M3 solution

M3 says:

```text
A service can read/write only its own PostgreSQL database.
```

Therefore:

- `order-service` reads `orders` and `order_items`.
- `product-service` reads `products` and `product_reviews`.
- `user-service` reads `users` and `shipping_addresses`.
- `billing-service` reads `transactions`.
- `shipping-service` reads `shipments`.

If a service needs data owned by another service, it uses:

```text
Feign for synchronous reads
RabbitMQ for asynchronous write side effects
```

S3-READDB focuses mainly on the **Feign/read side** for order data.

---

## 2. What S3-READDB Must Provide

Order-service must expose endpoints that other services need.

### User-service needs order-service for:

| Need | Endpoint |
|---|---|
| User order summary | `GET /api/orders/user/{userId}/summary` |
| Active order count before deactivation | `GET /api/orders/user/{userId}/active-count` |
| Delivered/completed order count for language preference feature | `GET /api/orders/user/{userId}/count` |

### Product-service needs order-service for:

| Need | Endpoint |
|---|---|
| Product sales summary | `GET /api/orders/product/{productId}/sales?startDate=&endDate=` |
| Pending order count before discontinuing product | `GET /api/orders/product/{productId}/pending-count` |
| Units sold for top-rated products | `GET /api/orders/product/{productId}/units-sold` |
| Recent sales count for low-stock alert | `GET /api/orders/product/{productId}/recent-sales-count?days=` |
| Verify that a user purchased a product before reviewing it | `GET /api/orders/user/{userId}/has-purchased/{productId}` |

### Shipping/billing/other services need order-service for:

| Need | Endpoint |
|---|---|
| Get order by ID | `GET /api/orders/{orderId}` |
| Get order items | `GET /api/orders/{orderId}/items` |

So S3-READDB mainly means:

```text
Create read endpoints in order-service.
Create DTOs for responses.
Create Feign client methods in contracts.
Use order-service repository queries that only read order-owned tables.
```

---

## 3. High-Level Architecture

### Request flow example: user-service order summary

```text
Client
  |
  v
API Gateway
  |
  v
user-service
  |
  | Feign call
  v
order-service
  |
  v
order-postgres
```

The important part:

```text
user-service does NOT connect to order-postgres.
```

Instead:

```text
user-service -> OrderServiceClient -> order-service endpoint -> OrderReadService -> OrderRepository -> order-postgres
```

### Request flow example: product-service product sales

```text
Client
  |
  v
API Gateway
  |
  v
product-service
  |
  | Feign call
  v
order-service
  |
  v
order-postgres
```

Again:

```text
product-service does NOT join order_items directly.
```

---

## 4. Main S3-READDB File List

These are the most important files.

### Core order-service files

```text
M3/order-service/src/main/java/com/team02/amazon/order/service/OrderReadService.java
M3/order-service/src/main/java/com/team02/amazon/order/controller/OrderController.java
M3/order-service/src/main/java/com/team02/amazon/order/repository/OrderRepository.java
M3/order-service/src/main/java/com/team02/amazon/order/model/Order.java
M3/order-service/src/main/java/com/team02/amazon/order/model/OrderItem.java
M3/order-service/src/main/java/com/team02/amazon/order/model/OrderStatus.java
```

### Shared DTO files

```text
M3/contracts/src/main/java/com/team02/amazon/contracts/dto/OrderDTO.java
M3/contracts/src/main/java/com/team02/amazon/contracts/dto/OrderItemDTO.java
M3/contracts/src/main/java/com/team02/amazon/contracts/dto/OrderSummaryDTO.java
M3/contracts/src/main/java/com/team02/amazon/contracts/dto/ProductSalesAggregateDTO.java
```

### Shared Feign files

```text
M3/contracts/src/main/java/com/team02/amazon/contracts/feign/OrderServiceClient.java
M3/contracts/src/main/java/com/team02/amazon/contracts/feign/ProductServiceClient.java
M3/contracts/src/main/java/com/team02/amazon/contracts/feign/UserServiceClient.java
M3/contracts/src/main/java/com/team02/amazon/contracts/feign/ShippingServiceClient.java
M3/contracts/src/main/java/com/team02/amazon/contracts/feign/BillingServiceClient.java
```

### Related S3 refactor files

```text
M3/order-service/src/main/java/com/team02/amazon/order/service/OrderService.java
M3/order-service/src/main/java/com/team02/amazon/order/service/Neo4jCoProductService.java
M3/order-service/src/main/java/com/team02/amazon/order/config/FeignCorrelationConfig.java
M3/order-service/src/main/java/com/team02/amazon/order/config/FeignAuthForwardConfig.java
M3/order-service/src/main/java/com/team02/amazon/order/OrderServiceApplication.java
```

### Event-related files

```text
M3/contracts/src/main/java/com/team02/amazon/contracts/events/OrderPlacedEvent.java
M3/contracts/src/main/java/com/team02/amazon/contracts/events/OrderItemPayload.java
M3/contracts/src/main/java/com/team02/amazon/contracts/events/OrderCompletedEvent.java
M3/contracts/src/main/java/com/team02/amazon/contracts/events/OrderCancelledEvent.java

M3/order-service/src/main/java/com/team02/amazon/order/messaging/publishers/OrderEventPublisher.java
M3/order-service/src/main/java/com/team02/amazon/order/config/OrderEventConfig.java
M3/order-service/src/main/java/com/team02/amazon/order/messaging/consumers/PaymentEventConsumer.java
```

### Configuration and Kubernetes files

```text
M3/order-service/src/main/resources/application.yml
M3/k8s/configmaps/order-service-configmap.yaml
M3/k8s/secrets/order-postgres-secret.yaml
M3/k8s/pvcs/order-postgres-pvc.yaml
M3/k8s/services/order-postgres-svc.yaml
M3/k8s/statefulsets/order-postgres-statefulset.yaml
M3/k8s/deployments/order-service-deployment.yaml
M3/k8s/services/order-service-svc.yaml
```

---

# Part A — Core S3-READDB Code

---

## 5. `OrderReadService.java`

Path:

```text
M3/order-service/src/main/java/com/team02/amazon/order/service/OrderReadService.java
```

### Purpose

`OrderReadService` is the **main business logic class** for S3-READDB.

It answers read-only questions about orders, such as:

- What is this user's order summary?
- How many active orders does this user have?
- How many delivered/paid orders does this user have?
- How many units of a product were sold?
- Did a user buy a certain product?
- What items are inside an order?

It does **not** create, update, or delete orders.

### Main constants

The file defines completed statuses:

```java
private static final Collection<OrderStatus> COMPLETED_STATUSES = List.of(
        OrderStatus.DELIVERED,
        OrderStatus.PAID
);
```

Meaning:

```text
For read calculations, DELIVERED and PAID count as completed orders.
```

It also defines active statuses:

```java
private static final Collection<OrderStatus> ACTIVE_STATUSES = List.of(
        OrderStatus.PENDING,
        OrderStatus.CONFIRMED,
        OrderStatus.SHIPPED,
        OrderStatus.PAYMENT_PENDING
);
```

Meaning:

```text
These orders are still active and should block user deactivation.
```

### Method: `getOrder(Long orderId)`

Returns one order as `OrderDTO`.

Flow:

```text
1. Find order by ID from orderRepository.
2. If not found, throw 404 "Order not found".
3. Convert internal Order entity into OrderDTO.
4. Return DTO.
```

Used by:

```text
GET /api/orders/{orderId}
```

Why DTO?

Because other services should receive a clean contract object, not the internal JPA entity.

### Method: `getOrderItems(Long orderId)`

Returns items for one order.

Flow:

```text
1. Load order with orderItems using findWithOrderItemsById.
2. If order does not exist, throw 404.
3. Sort items by itemOrder.
4. Convert each OrderItem to OrderItemDTO.
5. Return list.
```

Used by:

```text
GET /api/orders/{orderId}/items
```

Why sorting?

Because item order matters. If items were added in sequence, billing or UI may need a stable item order.

### Method: `getUserOrderSummary(Long userId)`

Returns:

```text
totalOrders
completedOrders
cancelledOrders
totalSpent
averageOrderValue
```

Flow:

```text
1. Find all orders for userId.
2. totalOrders = size of the list.
3. completedOrders = count where status is DELIVERED or PAID.
4. cancelledOrders = count where status is CANCELLED.
5. totalSpent = sum totalAmount only for completed orders.
6. averageOrderValue = totalSpent / completedOrders.
7. Return OrderSummaryDTO.
```

Used by:

```text
GET /api/orders/user/{userId}/summary
```

Called by:

```text
user-service S1-F3
```

Important conceptual point:

`user-service` should not calculate this by querying `orders`. It calls order-service.

### Method: `getActiveOrderCount(Long userId)`

Returns count of active orders.

Active statuses are:

```text
PENDING
CONFIRMED
SHIPPED
PAYMENT_PENDING
```

Flow:

```text
1. Ask repository to count orders for userId where status is in ACTIVE_STATUSES.
2. Convert long to int.
3. Return the count.
```

Used by:

```text
GET /api/orders/user/{userId}/active-count
```

Called by:

```text
user-service S1-F4
```

Business meaning:

If active count is greater than 0, user-service should not deactivate the user.

### Method: `getDeliveredOrderCount(Long userId)`

Returns count of completed orders for the user.

In this implementation, completed means:

```text
DELIVERED or PAID
```

Used by:

```text
GET /api/orders/user/{userId}/count
```

Called by:

```text
user-service S1-F9
```

Business meaning:

User-service can filter users by language preference and minimum order count without querying order tables.

### Method: `getProductSales(Long productId, LocalDate startDate, LocalDate endDate)`

Returns:

```text
productId
totalUnitsSold
totalRevenue
averageSellingPrice
```

Flow:

```text
1. Validate dates.
2. Convert startDate to start of day.
3. Convert endDate to end of day.
4. Sum quantity for completed orders in range.
5. Sum revenue for completed orders in range.
6. averageSellingPrice = totalRevenue / totalUnitsSold.
7. Return ProductSalesAggregateDTO.
```

Used by:

```text
GET /api/orders/product/{productId}/sales?startDate=...&endDate=...
```

Called by:

```text
product-service S2-F3
```

Important:

Only orders with status `DELIVERED` or `PAID` count as completed.

### Method: `getPendingOrderCountForProduct(Long productId)`

Counts order items for the product where the order is still `PENDING`.

Used by:

```text
GET /api/orders/product/{productId}/pending-count
```

Called by:

```text
product-service S2-F4
```

Business meaning:

Before product-service discontinues a product, it needs to know whether the product appears in pending orders.

### Method: `getUnitsSold(Long productId)`

Sums all units sold for a product across completed orders.

Used by:

```text
GET /api/orders/product/{productId}/units-sold
```

Called by:

```text
product-service S2-F6
```

Business meaning:

Product-service uses this to build top-rated product reports with sales count.

### Method: `getRecentSalesCount(Long productId, int days)`

Counts units sold for a product during the last `days`.

Flow:

```text
1. Validate days > 0.
2. Calculate since = now minus days.
3. Sum quantities for completed orders delivered after that time.
4. Return int.
```

Used by:

```text
GET /api/orders/product/{productId}/recent-sales-count?days=30
```

Called by:

```text
product-service S2-F9
```

Business meaning:

Product-service uses this for low-stock alerts.

### Method: `hasUserPurchasedProduct(Long userId, Long productId)`

Returns boolean.

Flow:

```text
1. Check whether there is at least one order for this user.
2. The order must have status DELIVERED or PAID.
3. The order must contain the productId in order_items.
4. Return true or false.
```

Used by:

```text
GET /api/orders/user/{userId}/has-purchased/{productId}
```

Called by:

```text
product-service S2-F7 and S2-F8
```

Business meaning:

A user should only review a product if they purchased it.

### Helper: `safeBigDecimal(Double value)`

Converts `Double` from the entity into `BigDecimal`.

Why?

DTOs use `BigDecimal` for money to avoid floating-point problems in service contracts.

### Helper: `zeroIfNull(Long value)`

Avoids null sum results from SQL aggregate queries.

SQL `SUM(...)` can return null if there are no rows. This helper converts null to zero.

---

## 6. `OrderController.java`

Path:

```text
M3/order-service/src/main/java/com/team02/amazon/order/controller/OrderController.java
```

### Purpose

`OrderController` exposes order-service functionality as REST endpoints.

For S3-READDB, its job is:

```text
Receive HTTP requests -> call OrderReadService -> return DTO response.
```

### Constructor injection

`OrderController` uses:

```text
OrderService
OrderReadService
Neo4jCoProductService
```

Meaning:

- `OrderService` handles older write/business features.
- `OrderReadService` handles new S3 read endpoints.
- `Neo4jCoProductService` handles co-purchase recording.

### S3-READDB endpoint: `GET /api/orders/{id}`

Method:

```java
getOrderById(@PathVariable Long id)
```

Returns:

```text
OrderDTO
```

Purpose:

Other services can check whether an order exists and read basic order info.

### S3-READDB endpoint: `GET /api/orders/{orderId}/items`

Method:

```java
getOrderItems(@PathVariable Long orderId)
```

Returns:

```text
List<OrderItemDTO>
```

Purpose:

Billing-service or other services can validate order items without touching order tables.

### S3-READDB endpoint: `GET /api/orders/user/{userId}/summary`

Method:

```java
getUserOrderSummary(@PathVariable Long userId)
```

Returns:

```text
OrderSummaryDTO
```

Purpose:

Supports user-service order summary.

### S3-READDB endpoint: `GET /api/orders/user/{userId}/active-count`

Method:

```java
getUserActiveOrderCount(@PathVariable Long userId)
```

Returns:

```text
Integer
```

Purpose:

Supports user deactivation rule.

### S3-READDB endpoint: `GET /api/orders/user/{userId}/count`

Method:

```java
getUserDeliveredOrderCount(@PathVariable Long userId)
```

Returns:

```text
Long
```

Purpose:

Supports filtering users by language preference + minimum orders.

### S3-READDB endpoint: `GET /api/orders/user/{userId}/has-purchased/{productId}`

Method:

```java
hasUserPurchasedProduct(Long userId, Long productId)
```

Returns:

```text
Boolean
```

Purpose:

Supports product review verification.

### S3-READDB endpoint: `GET /api/orders/product/{productId}/sales`

Method:

```java
getProductSales(productId, startDate, endDate)
```

Returns:

```text
ProductSalesAggregateDTO
```

Purpose:

Supports product sales summary.

### S3-READDB endpoint: `GET /api/orders/product/{productId}/pending-count`

Returns:

```text
Integer
```

Purpose:

Supports product discontinue feature.

### S3-READDB endpoint: `GET /api/orders/product/{productId}/units-sold`

Returns:

```text
Long
```

Purpose:

Supports top-rated product report.

### S3-READDB endpoint: `GET /api/orders/product/{productId}/recent-sales-count?days=30`

Returns:

```text
Integer
```

Purpose:

Supports low-stock alert report.

---

## 7. `OrderRepository.java`

Path:

```text
M3/order-service/src/main/java/com/team02/amazon/order/repository/OrderRepository.java
```

### Purpose

`OrderRepository` is the database access layer for order-service.

It reads from order-service owned tables.

Core owned tables:

```text
orders
order_items
```

### Important repository method: `findWithOrderItemsById`

```java
@EntityGraph(attributePaths = {"orderItems"})
Optional<Order> findWithOrderItemsById(Long id);
```

Purpose:

Loads the order and its items together.

Why important?

Without this, accessing `order.getOrderItems()` may cause lazy-loading issues or extra queries.

### Method: `findByUserId`

```java
List<Order> findByUserId(Long userId);
```

Purpose:

Used to build user order summary.

### Method: `countByUserIdAndStatusIn`

```java
long countByUserIdAndStatusIn(Long userId, Collection<OrderStatus> statuses);
```

Purpose:

Used for:

- active order count
- delivered/completed order count

### Query: `sumUnitsSoldForProduct(productId, statuses, startDate, endDate)`

Purpose:

Counts how many units of a product were sold in a date range.

It joins:

```text
OrderItem -> Order
```

This is allowed because both are owned by order-service.

### Query: `sumRevenueForProduct(...)`

Purpose:

Calculates product revenue from:

```text
quantity * priceAtPurchase
```

Important concept:

It uses `priceAtPurchase`, not current product price.

That is correct because product prices can change later.

### Query: `countPendingOrderItemsForProduct`

Purpose:

Counts product occurrences inside pending orders.

Used by product-service before discontinuing a product.

### Query: `sumRecentUnitsSoldForProduct`

Purpose:

Counts product units sold after a calculated date.

Used for recent sales.

### Query: `hasUserPurchasedProduct`

Purpose:

Checks if a user has a completed order containing a product.

Used for product reviews.

### Important note about current repository

The repository still contains some methods touching `shipments` and `transactions`:

```text
existsShipmentByOrderId
markShipmentDelivered
createPendingTransaction
existsTransactionByOrderId
```

These are not part of pure S3-READDB. They belong more to the S3 event/saga refactor. In a perfect final M3 design, cross-service write effects should be replaced by Feign/events. However, for the S3-READDB evaluation, the key thing is that the **read endpoints** use order-owned tables and are exposed through Feign.

---

# Part B — Domain Model Files

---

## 8. `Order.java`

Path:

```text
M3/order-service/src/main/java/com/team02/amazon/order/model/Order.java
```

### Purpose

Represents one row in the `orders` table.

Important fields:

```text
id
userId
shippingAddressId
status
totalAmount
metadata
orderedAt
createdAt
deliveredAt
orderItems
```

### M3 concept: `userId` is a Long

In M1/M2, there may have been a JPA relationship to User.

In M3, order-service should not have a JPA relation to user-service entities.

So it stores:

```java
private Long userId;
```

Meaning:

```text
The order knows the user's ID, but it does not load the User entity.
```

### M3 concept: `shippingAddressId` is a Long

Same idea:

```java
private Long shippingAddressId;
```

The actual shipping address belongs to user-service.

Order-service only stores the ID.

### Relationship to order items

Order can still have:

```text
List<OrderItem> orderItems
```

This is allowed because `OrderItem` belongs to order-service.

This is an intra-service relationship.

---

## 9. `OrderItem.java`

Path:

```text
M3/order-service/src/main/java/com/team02/amazon/order/model/OrderItem.java
```

### Purpose

Represents one item inside an order.

Important fields:

```text
id
order
productId
quantity
priceAtPurchase
itemOrder
metadata
```

### M3 concept: `productId` is a Long

Product data belongs to product-service.

So order-service stores only:

```java
private Long productId;
```

It does not have:

```java
@ManyToOne Product product
```

This is correct for database isolation.

### `priceAtPurchase`

This is important.

Order items store the price at the time of purchase.

Why?

Product prices can change later. Old orders should still keep the original price.

---

## 10. `OrderStatus.java`

Path:

```text
M3/order-service/src/main/java/com/team02/amazon/order/model/OrderStatus.java
```

### Purpose

Defines possible order states.

Expected values include:

```text
PENDING
CONFIRMED
SHIPPED
DELIVERED
CANCELLED
RETURNED
PAYMENT_PENDING
PAID
PAYMENT_FAILED
REFUNDED
```

### Why new statuses matter

M3 adds payment saga states:

```text
PAYMENT_PENDING
PAID
PAYMENT_FAILED
REFUNDED
```

These are used by payment event consumers.

### How statuses are used in S3-READDB

`OrderReadService` classifies statuses like this:

```text
Completed = DELIVERED, PAID
Active = PENDING, CONFIRMED, SHIPPED, PAYMENT_PENDING
Cancelled = CANCELLED
```

---

# Part C — Shared Contracts

---

## 11. Why the `contracts` module matters

The `contracts` module contains shared DTOs, Feign clients, and event records.

This prevents each service from inventing its own version of the same request/response object.

Example:

`user-service` and `order-service` both need to agree on what an `OrderSummaryDTO` looks like.

So the DTO lives in:

```text
contracts
```

---

## 12. `OrderDTO.java`

Path:

```text
M3/contracts/src/main/java/com/team02/amazon/contracts/dto/OrderDTO.java
```

Fields:

```java
Long id
Long userId
Long shippingAddressId
String status
BigDecimal totalAmount
LocalDateTime orderedAt
LocalDateTime deliveredAt
Map<String, Object> metadata
```

Used by:

```text
GET /api/orders/{orderId}
```

Purpose:

Gives other services basic order details.

Why status is `String`:

It decouples the client from the order-service enum class. The receiving service does not need the actual `OrderStatus` enum to understand the status name.

---

## 13. `OrderItemDTO.java`

Path:

```text
M3/contracts/src/main/java/com/team02/amazon/contracts/dto/OrderItemDTO.java
```

Fields:

```java
Long id
Long orderId
Long productId
Integer quantity
BigDecimal priceAtPurchase
Integer itemOrder
Map<String, Object> metadata
```

Used by:

```text
GET /api/orders/{orderId}/items
```

Purpose:

Lets other services inspect order items.

Example use:

Billing-service can verify whether a transaction references valid order items.

---

## 14. `OrderSummaryDTO.java`

Path:

```text
M3/contracts/src/main/java/com/team02/amazon/contracts/dto/OrderSummaryDTO.java
```

Fields:

```java
Long totalOrders
Long completedOrders
Long cancelledOrders
BigDecimal totalSpent
BigDecimal averageOrderValue
```

Used by:

```text
GET /api/orders/user/{userId}/summary
```

Purpose:

Gives user-service order summary without direct database access.

---

## 15. `ProductSalesAggregateDTO.java`

Path:

```text
M3/contracts/src/main/java/com/team02/amazon/contracts/dto/ProductSalesAggregateDTO.java
```

Fields:

```java
Long productId
Long totalUnitsSold
BigDecimal totalRevenue
BigDecimal averageSellingPrice
```

Used by:

```text
GET /api/orders/product/{productId}/sales
```

Purpose:

Gives product-service sales aggregates.

---

## 16. `ProductDTO.java`

Path:

```text
M3/contracts/src/main/java/com/team02/amazon/contracts/dto/ProductDTO.java
```

Relevant fields in current version:

```java
Long id
String name
String description
BigDecimal price
Integer stockQuantity
String category
Double averageRating
Boolean active
Map<String, Object> metadata
```

Used by order-service when it calls product-service.

Important examples:

- `price()` is used in order estimate and add-items.
- `stockQuantity()` is used in confirm order.
- `active()` is used in recommendations/co-purchase filtering.
- `metadata()` can contain brand or extra product details.

---

## 17. `ShippingAddressDTO.java`

Path:

```text
M3/contracts/src/main/java/com/team02/amazon/contracts/dto/ShippingAddressDTO.java
```

Used by order-service when confirming an order.

Order-service calls:

```text
GET /api/users/{userId}/addresses/{addressId}
```

If user-service returns the address, order-service can confirm it exists and belongs to that user.

If user-service returns 404, order-service rejects confirmation.

---

# Part D — Feign Clients

---

## 18. `OrderServiceClient.java`

Path:

```text
M3/contracts/src/main/java/com/team02/amazon/contracts/feign/OrderServiceClient.java
```

### Purpose

This is how other services call order-service.

It maps Java methods to HTTP calls.

Example:

```java
@GetMapping("/api/orders/user/{userId}/summary")
OrderSummaryDTO getUserOrderSummary(@PathVariable("userId") Long userId);
```

When another service calls:

```java
orderServiceClient.getUserOrderSummary(1L);
```

Feign sends:

```http
GET /api/orders/user/1/summary
```

### Important methods

```java
getUserOrderSummary(userId)
getActiveOrderCount(userId)
getTotalOrderCount(userId)
getProductSales(productId, startDate, endDate)
getPendingOrderCountForProduct(productId)
getUnitsSold(productId)
getRecentSalesCount(productId, days)
hasUserPurchasedProduct(userId, productId)
getOrder(orderId)
getOrderItems(orderId)
```

### Why this file matters

It is the official contract that other services use to access order read data.

Without it, each service would write raw HTTP code or incorrectly query the database.

---

## 19. `ProductServiceClient.java`

Path:

```text
M3/contracts/src/main/java/com/team02/amazon/contracts/feign/ProductServiceClient.java
```

### Purpose

Order-service uses this to call product-service.

Important methods:

```java
getProduct(id)
getProductExists(id)
getProductsBatch(ids)
```

Used by:

```text
confirmOrder
estimateOrder
addItemsToOrder
recordCoPurchase
getRecommendations
```

### Important endpoint style

Current batch endpoint:

```java
@GetMapping("/api/products/batch")
List<ProductDTO> getProductsBatch(@RequestParam("ids") List<Long> ids);
```

This means the HTTP request looks like:

```text
GET /api/products/batch?ids=1,2,3
```

---

## 20. `UserServiceClient.java`

Path:

```text
M3/contracts/src/main/java/com/team02/amazon/contracts/feign/UserServiceClient.java
```

### Purpose

Order-service uses this to call user-service.

Important methods:

```java
getUser(id)
getShippingAddress(userId, addressId)
```

Used especially in:

```text
confirmOrder
```

### Why important

Order-service should not query `shipping_addresses`.

It asks user-service:

```text
Does address 3 belong to user 2?
```

User-service answers through HTTP.

---

## 21. `ShippingServiceClient.java` and `BillingServiceClient.java`

These are shared Feign clients for the wider M3 system.

They are not the core of S3-READDB, but they support the full microservice communication model.

### `ShippingServiceClient`

Relevant methods:

```java
getActiveShipmentForOrder(orderId)
getShipmentIdsForOrder(orderId)
```

### `BillingServiceClient`

Relevant methods:

```java
getUserTransactionTotal(userId, startDate, endDate)
getUserOrderCount(userId, startDate, endDate)
```

---

# Part E — Related Service Refactors

S3-READDB is mainly about read endpoints, but your branch also includes code that prevents order-service from reading other services' databases.

---

## 22. `OrderService.java`

Path:

```text
M3/order-service/src/main/java/com/team02/amazon/order/service/OrderService.java
```

### Purpose

This class handles normal order operations, not just read endpoints.

Important methods:

```text
createOrder
confirmOrder
estimateOrder
deliverOrder
addItemsToOrder
cancelOrder
getOrderDetails
getRecommendations
```

### Why it is related to S3-READDB

Some old methods used to touch other services' data directly.

S3/M3 changes them to use Feign and events.

---

## 23. `confirmOrder(...)`

Endpoint:

```text
PUT /api/orders/{orderId}/confirm?shippingAddressId={addressId}
```

### Old M1/M2 behavior

Order-service used to:

```text
query shipping_addresses table
query products table
update product stock directly
```

This violates M3 isolation.

### New M3 behavior

Flow:

```text
1. Load the order from order-postgres.
2. Confirm order is PENDING.
3. Call user-service using UserServiceClient to validate shipping address.
4. Call product-service using ProductServiceClient to validate each product and stock.
5. Calculate totalAmount from order item quantity * priceAtPurchase.
6. Set shippingAddressId.
7. Set order status to CONFIRMED.
8. Save the order locally.
9. Publish order.placed event.
```

Important:

Stock is not deducted directly by order-service.

Instead:

```text
order-service publishes order.placed
product-service consumes it and deducts stock in product-postgres
```

### Why this is correct

Because product stock belongs to product-service.

Order-service only confirms the order and emits an event.

---

## 24. `estimateOrder(...)`

Endpoint:

```text
POST /api/orders/estimate
```

### Old behavior

Order-service queried product prices directly.

### New behavior

Order-service calls:

```java
productServiceClient.getProductsBatch(productIds)
```

Then calculates locally:

```text
itemCount
subtotal
discountApplied
shippingCost
estimatedTotal
```

### Business rules

```text
1–5 items: 0% discount
6–15 items: 5% discount
>15 items: 10% discount
shipping = 50 if subtotal < 500
shipping = 0 if subtotal >= 500
```

---

## 25. `addItemsToOrder(...)`

Endpoint:

```text
POST /api/orders/{orderId}/items
```

### Old behavior

Order-service queried product table for price/existence.

### New behavior

Order-service calls product-service batch endpoint.

Flow:

```text
1. Load order with items.
2. Ensure order is PENDING.
3. Extract product IDs from request.
4. Call product-service batch endpoint.
5. For each requested item:
   - validate product exists
   - validate price exists
   - create OrderItem
   - set productId
   - set quantity
   - set priceAtPurchase from ProductDTO.price
   - set itemOrder
   - set metadata
6. Save order.
```

---

## 26. `getRecommendations(...)`

Endpoint:

```text
GET /api/orders/recommendations?productId={id}&limit={n}
```

### What it does

It recommends products that were often bought together.

### Data sources

```text
Neo4j -> candidate product IDs and scores
product-service -> product details
```

### Flow

```text
1. Validate productId.
2. Check seed product exists using productServiceClient.getProduct(productId).
3. Query Neo4j for bought-together recommendations.
4. Query reverse recommendations.
5. Collect candidate IDs.
6. Call product-service batch endpoint.
7. Keep only active products.
8. Sort candidates by score.
9. Build ProductRecommendationDTO.
10. Return limited result.
```

### Why this is M3-compliant

Order-service does not query product table directly.

It uses product-service.

---

## 27. `Neo4jCoProductService.java`

Path:

```text
M3/order-service/src/main/java/com/team02/amazon/order/service/Neo4jCoProductService.java
```

Endpoint:

```text
POST /api/orders/{orderId}/record-co-purchase
```

### Purpose

Records relationships in Neo4j:

```text
Product A BOUGHT_TOGETHER Product B
```

### Flow

```text
1. Load delivered order with items.
2. Confirm order status is DELIVERED.
3. Extract distinct product IDs from items.
4. If fewer than 2 products, mark order recorded and stop.
5. Call product-service batch endpoint.
6. Keep active products.
7. Check if order was already recorded.
8. Mark order recorded.
9. Create/update Neo4j edges for every unordered pair.
10. Log INTERACTION_RECORDED to MongoDB.
```

### Why this is M3-compliant

The product enrichment comes from:

```java
ProductServiceClient.getProductsBatch(productIds)
```

not from a local product table.

---

# Part F — Events

---

## 28. Why events matter in S3

M3 separates synchronous reads from asynchronous writes.

### Reads

Use Feign.

Example:

```text
order-service -> product-service to read product stock
```

### Write side effects

Use RabbitMQ events.

Example:

```text
order-service should not update product stock directly.
order-service publishes order.placed.
product-service consumes it and updates stock.
```

---

## 29. `OrderPlacedEvent.java`

Path:

```text
M3/contracts/src/main/java/com/team02/amazon/contracts/events/OrderPlacedEvent.java
```

Fields:

```java
Long orderId
Long userId
Long shippingAddressId
List<OrderItemPayload> items
```

Published when:

```text
Order is confirmed.
```

Routing key:

```text
order.placed
```

Consumed by:

```text
product-service to deduct stock
shipping-service to prepare shipment slot
```

---

## 30. `OrderItemPayload.java`

Fields:

```java
Long productId
Integer quantity
Double priceAtPurchase
```

Purpose:

Describes each item in `OrderPlacedEvent` and `OrderCancelledEvent`.

---

## 31. `OrderCompletedEvent.java`

Fields:

```java
Long orderId
Long userId
Long shippingAddressId
Double totalAmount
```

Published when:

```text
Order is delivered/completed.
```

Routing key:

```text
order.completed
```

Other services use it for cache invalidation, billing flow, etc.

---

## 32. `OrderCancelledEvent.java`

Fields:

```java
Long orderId
Long userId
List<OrderItemPayload> restoredItems
String reason
```

Published when:

```text
Order is cancelled.
```

Routing key:

```text
order.cancelled
```

Product-service can restore stock based on restored items.

---

## 33. `OrderEventPublisher.java`

Path:

```text
M3/order-service/src/main/java/com/team02/amazon/order/messaging/publishers/OrderEventPublisher.java
```

### Purpose

Sends events to RabbitMQ.

Methods:

```java
publishOrderPlaced(Object event)
publishOrderCompleted(Object event)
publishOrderCancelled(Object event)
```

All publish to exchange:

```text
order.events
```

With routing keys:

```text
order.placed
order.completed
order.cancelled
```

---

## 34. `OrderEventConfig.java`

Path:

```text
M3/order-service/src/main/java/com/team02/amazon/order/config/OrderEventConfig.java
```

### Purpose

Defines RabbitMQ topology for order-service.

Important constants:

```text
ORDER_EXCHANGE = order.events
PAYMENT_EXCHANGE = payment.events
SHIPPING_EXCHANGE = shipment.events
ORDER_SAGA_FEEDBACK_QUEUE = order.saga-feedback
ORDER_SAGA_FEEDBACK_DLQ = order.saga-feedback.dlq
ORDER_SAGA_FEEDBACK_DLX = order.saga-feedback.dlx
```

### Why DLQ matters

If a message fails after retries, it should not be endlessly requeued.

It goes to a dead-letter queue.

This is important for reliable event handling.

---

## 35. `PaymentEventConsumer.java`

Path:

```text
M3/order-service/src/main/java/com/team02/amazon/order/messaging/consumers/PaymentEventConsumer.java
```

### Purpose

Consumes payment events and updates order status.

Events:

```text
payment.initiated -> PAYMENT_PENDING
payment.completed -> PAID
payment.failed -> PAYMENT_FAILED, then publish order.cancelled
payment.refunded -> REFUNDED
```

This is more related to S3-EVENTS than pure S3-READDB, but it completes the order-service M3 behavior.

---

# Part G — Feign Configuration

---

## 36. `OrderServiceApplication.java`

Path:

```text
M3/order-service/src/main/java/com/team02/amazon/order/OrderServiceApplication.java
```

Important annotation:

```java
@EnableFeignClients(basePackages = "com.team02.amazon.contracts.feign")
```

Purpose:

Tells Spring to scan Feign clients in the contracts module.

Without it, `ProductServiceClient`, `UserServiceClient`, etc. would not be registered as Spring beans.

---

## 37. `FeignCorrelationConfig.java`

Path:

```text
M3/order-service/src/main/java/com/team02/amazon/order/config/FeignCorrelationConfig.java
```

### Purpose

Forwards `X-Correlation-ID` in outgoing Feign calls.

Why?

If one request travels through multiple services, the same correlation ID helps trace it in logs.

Example:

```text
Gateway -> order-service -> product-service
```

The same correlation ID should appear in all logs.

---

## 38. `FeignAuthForwardConfig.java`

Path:

```text
M3/order-service/src/main/java/com/team02/amazon/order/config/FeignAuthForwardConfig.java
```

### Purpose

Forwards authentication and correlation headers from the incoming request to outgoing Feign calls.

It forwards:

```text
Authorization
X-Correlation-ID
```

Why?

When order-service calls product-service or user-service, those downstream services may still require the same Bearer token or context.

---

# Part H — Configuration and Kubernetes

---

## 39. `order-service/src/main/resources/application.yml`

### Purpose

Configures order-service.

### Database isolation

```yaml
spring:
  datasource:
    url: ${SPRING_DATASOURCE_URL:jdbc:postgresql://order-postgres:5432/amazondb-orders}
```

Meaning:

```text
order-service connects to order-postgres, not shared postgres.
```

This is required by M3.

### Feign URLs

```yaml
feign:
  user-service:
    url: ${FEIGN_USER_SERVICE_URL:http://user-service:8080}
  product-service:
    url: ${FEIGN_PRODUCT_SERVICE_URL:http://product-service:8080}
  order-service:
    url: ${FEIGN_ORDER_SERVICE_URL:http://order-service:8080}
  shipping-service:
    url: ${FEIGN_SHIPPING_SERVICE_URL:http://shipping-service:8080}
  billing-service:
    url: ${FEIGN_BILLING_SERVICE_URL:http://billing-service:8080}
```

Meaning:

```text
order-service can call other services using Feign.
```

### RabbitMQ

```yaml
spring:
  rabbitmq:
    host: ${SPRING_RABBITMQ_HOST:rabbitmq}
```

Meaning:

```text
order-service can publish and consume events.
```

### Redis

```yaml
spring:
  data:
    redis:
      host: redis
      port: 6379
```

Meaning:

```text
M2 caches remain available.
```

### MongoDB

```yaml
spring:
  mongodb:
    uri: mongodb://root:rootpass@mongo:27017/amazonmongo?authSource=admin
```

Meaning:

```text
Mongo event logging remains available.
```

### Actuator

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "prometheus,health,info,mappings"
```

Meaning:

```text
Health, metrics, and mapping endpoints are exposed.
```

---

## 40. `order-service-configmap.yaml`

Path:

```text
M3/k8s/configmaps/order-service-configmap.yaml
```

### Purpose

Provides environment variables to order-service in Kubernetes.

Important values:

```text
SPRING_DATASOURCE_URL=jdbc:postgresql://order-postgres:5432/amazondb-orders
FEIGN_USER_SERVICE_URL=http://user-service:8080
FEIGN_PRODUCT_SERVICE_URL=http://product-service:8080
FEIGN_SHIPPING_SERVICE_URL=http://shipping-service:8080
FEIGN_BILLING_SERVICE_URL=http://billing-service:8080
SPRING_RABBITMQ_HOST=rabbitmq
SPRING_DATA_REDIS_HOST=redis
```

Simple explanation:

> This file gives order-service the correct service URLs and DB URL when running in MiniKube.

---

## 41. `order-postgres-secret.yaml`

Path:

```text
M3/k8s/secrets/order-postgres-secret.yaml
```

Contains:

```text
POSTGRES_DB=amazondb-orders
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
```

Purpose:

Provides database credentials for order-postgres.

---

## 42. `order-postgres-pvc.yaml`

Path:

```text
M3/k8s/pvcs/order-postgres-pvc.yaml
```

Purpose:

Gives persistent storage to the order database.

If the pod restarts, data should not disappear.

---

## 43. `order-postgres-svc.yaml`

Path:

```text
M3/k8s/services/order-postgres-svc.yaml
```

Purpose:

Creates a Kubernetes service named:

```text
order-postgres
```

So order-service can connect to:

```text
order-postgres:5432
```

It is headless in this version:

```yaml
clusterIP: None
```

This fits StatefulSet patterns.

---

## 44. `order-postgres-statefulset.yaml`

Path:

```text
M3/k8s/statefulsets/order-postgres-statefulset.yaml
```

Purpose:

Runs the PostgreSQL database for order-service.

Important parts:

```text
image: postgres:17
POSTGRES_DB from order-postgres-secret
POSTGRES_USER from order-postgres-secret
POSTGRES_PASSWORD from order-postgres-secret
PGDATA=/var/lib/postgresql/data/pgdata
volumeClaimTemplates storage: 2Gi
```

Why StatefulSet?

Databases need stable storage and identity. StatefulSet is more appropriate than Deployment for database pods.

---

## 45. `order-service-deployment.yaml`

Path:

```text
M3/k8s/deployments/order-service-deployment.yaml
```

Purpose:

Runs order-service in Kubernetes.

It loads:

```text
order-service-config
order-postgres-secret
jwt-secret
```

Meaning:

Order-service gets:

```text
DB URL
DB username/password
Feign URLs
JWT secret
RabbitMQ/Redis config
```

---

## 46. `order-service-svc.yaml`

Path:

```text
M3/k8s/services/order-service-svc.yaml
```

Purpose:

Creates Kubernetes service name:

```text
order-service
```

Other services and the gateway call:

```text
http://order-service:8080
```

This is how Feign URLs work inside the cluster.

---

# Part I — Endpoint-by-Endpoint Technical Explanation

---

## 47. `GET /api/orders/user/{userId}/summary`

### Called by

```text
user-service S1-F3
```

### Returns

```text
OrderSummaryDTO
```

### Calculation

```text
totalOrders = all orders for userId
completedOrders = orders with status DELIVERED or PAID
cancelledOrders = orders with status CANCELLED
totalSpent = sum totalAmount for completed orders
averageOrderValue = totalSpent / completedOrders
```

### Why it exists

user-service should not query order tables.

---

## 48. `GET /api/orders/user/{userId}/active-count`

### Called by

```text
user-service S1-F4
```

### Returns

```text
int
```

### Counts statuses

```text
PENDING
CONFIRMED
SHIPPED
PAYMENT_PENDING
```

### Why it exists

User-service needs to know whether a user has active orders before deactivation.

If count > 0, user-service blocks deactivation.

---

## 49. `GET /api/orders/user/{userId}/count`

### Called by

```text
user-service S1-F9
```

### Returns

```text
long
```

### Counts

```text
DELIVERED
PAID
```

### Why it exists

User-service filters users by language preference and minimum completed orders.

---

## 50. `GET /api/orders/product/{productId}/sales`

### Called by

```text
product-service S2-F3
```

### Returns

```text
ProductSalesAggregateDTO
```

### Parameters

```text
startDate
endDate
```

### Calculation

```text
totalUnitsSold = sum quantity
totalRevenue = sum quantity * priceAtPurchase
averageSellingPrice = totalRevenue / totalUnitsSold
```

Only completed statuses count:

```text
DELIVERED
PAID
```

---

## 51. `GET /api/orders/product/{productId}/pending-count`

### Called by

```text
product-service S2-F4
```

### Returns

```text
int
```

### Counts

Order items for this product whose order status is:

```text
PENDING
```

### Why it exists

Product-service should not discontinue a product if it appears in pending orders.

---

## 52. `GET /api/orders/product/{productId}/units-sold`

### Called by

```text
product-service S2-F6
```

### Returns

```text
long
```

### Counts

Sum of quantity for completed orders.

Used for top-rated product report.

---

## 53. `GET /api/orders/product/{productId}/recent-sales-count?days=30`

### Called by

```text
product-service S2-F9
```

### Returns

```text
int
```

### Counts

Units sold in the last N days.

Used for low-stock alert.

---

## 54. `GET /api/orders/user/{userId}/has-purchased/{productId}`

### Called by

```text
product-service S2-F7 / S2-F8
```

### Returns

```text
boolean
```

### Checks

```text
User has at least one DELIVERED or PAID order containing productId.
```

### Why it exists

Product reviews should only be allowed for verified purchases.

---

## 55. `GET /api/orders/{orderId}`

### Called by

```text
shipping-service
billing-service
product-service
other services
```

### Returns

```text
OrderDTO
```

### Purpose

Allows other services to check/read order details without DB access.

---

## 56. `GET /api/orders/{orderId}/items`

### Called by

```text
billing-service / S5-related validation
```

### Returns

```text
List<OrderItemDTO>
```

### Purpose

Allows validation of order items.

---

# Part J — Testing and Verification

---

## 57. Compile check

From project root:

```powershell
mvn -pl order-service -am clean compile -DskipTests
```

This compiles:

```text
contracts
order-service
dependencies needed by order-service
```

---

## 58. Test endpoints locally

If order-service runs on port 8080:

```bash
curl http://localhost:8080/api/orders/1
curl http://localhost:8080/api/orders/1/items
curl http://localhost:8080/api/orders/user/1/summary
curl http://localhost:8080/api/orders/user/1/active-count
curl http://localhost:8080/api/orders/user/1/count
curl http://localhost:8080/api/orders/user/1/has-purchased/1
curl "http://localhost:8080/api/orders/product/1/sales?startDate=2026-03-01&endDate=2026-03-31"
curl http://localhost:8080/api/orders/product/1/pending-count
curl http://localhost:8080/api/orders/product/1/units-sold
curl "http://localhost:8080/api/orders/product/1/recent-sales-count?days=30"
```

If using gateway:

```text
http://<minikube-ip>:30080/api/orders/...
```

---

## 59. Kubernetes apply order

Typical apply order:

```powershell
kubectl apply -f k8s/secrets/order-postgres-secret.yaml
kubectl apply -f k8s/statefulsets/order-postgres-statefulset.yaml
kubectl apply -f k8s/services/order-postgres-svc.yaml
kubectl apply -f k8s/configmaps/order-service-configmap.yaml
kubectl apply -f k8s/deployments/order-service-deployment.yaml
kubectl apply -f k8s/services/order-service-svc.yaml
```

If PVC is manually used:

```powershell
kubectl apply -f k8s/pvcs/order-postgres-pvc.yaml
```

Note: the StatefulSet in the current ZIP uses `volumeClaimTemplates`, so the standalone PVC may be redundant.

---

## 60. Verify database isolation

A strong evaluation answer:

> Order-service connects only to `order-postgres:5432/amazondb-orders`. Other services call order-service through `OrderServiceClient` instead of connecting to order-postgres. The read endpoints use `OrderReadService` and `OrderRepository`, and the repository queries only order-owned entities for these S3 read functions.

How to verify in code:

```text
order-service/application.yml -> datasource points to order-postgres
OrderReadService -> calls OrderRepository
OrderRepository S3 methods -> query Order and OrderItem
contracts/feign/OrderServiceClient -> exposes the same endpoints to other services
```

---

# Part K — Common Evaluation Questions and Answers

---

## Q1. What is S3-READDB?

**Answer:**

S3-READDB is the order-service read database refactor in M3. It makes order-service expose read endpoints for user/order/product-related order data, so other services can call order-service through Feign instead of directly querying the order database.

---

## Q2. Why can't user-service query orders directly anymore?

**Answer:**

Because in M3 each service has its own PostgreSQL database. `orders` belong to order-service, so user-service must call order-service using Feign. This preserves database isolation.

---

## Q3. What class contains the main read logic?

**Answer:**

`OrderReadService.java`.

It calculates user summaries, active counts, product sales, units sold, recent sales, purchase verification, and order items.

---

## Q4. What class exposes the endpoints?

**Answer:**

`OrderController.java`.

It maps HTTP endpoints to `OrderReadService` methods.

---

## Q5. What class performs database queries?

**Answer:**

`OrderRepository.java`.

For S3-READDB, the important queries are based on `Order` and `OrderItem`.

---

## Q6. What does `OrderServiceClient.java` do?

**Answer:**

It is a shared Feign client in the contracts module. Other services use it to call order-service endpoints as Java methods.

---

## Q7. What statuses count as completed?

**Answer:**

In this implementation:

```text
DELIVERED
PAID
```

---

## Q8. What statuses count as active?

**Answer:**

```text
PENDING
CONFIRMED
SHIPPED
PAYMENT_PENDING
```

---

## Q9. Why does product sales use `priceAtPurchase`?

**Answer:**

Because product prices can change later. Revenue for old orders must be calculated using the price at the time the order was placed.

---

## Q10. Why use DTOs instead of returning entities?

**Answer:**

DTOs are stable service contracts. They hide internal JPA details and let other services receive only the fields they need.

---

## Q11. What happens if `startDate` is after `endDate` in product sales?

**Answer:**

`OrderReadService` throws a `400 BAD_REQUEST` with message `startDate cannot be after endDate`.

---

## Q12. What happens if `days <= 0` for recent sales?

**Answer:**

`OrderReadService` throws a `400 BAD_REQUEST` with message `days must be greater than 0`.

---

## Q13. How does S3-F2 confirm order avoid direct product DB updates?

**Answer:**

Order-service verifies products and stock through Feign, but after confirming the order it publishes `order.placed`. Product-service consumes that event and updates product stock in its own database.

---

## Q14. Which file publishes `order.placed`?

**Answer:**

`OrderEventPublisher.java`.

The `confirmOrder` method in `OrderService.java` builds an `OrderPlacedEvent` and calls the publisher.

---

## Q15. Why does `Neo4jCoProductService` call product-service?

**Answer:**

Neo4j only stores relationship data and product IDs. To enrich recommendations or validate product details, order-service calls product-service using `ProductServiceClient`.

---

## Q16. What is the role of `FeignCorrelationConfig`?

**Answer:**

It forwards `X-Correlation-ID` when order-service makes outgoing Feign calls, so logs can be traced across services.

---

## Q17. What is the role of `FeignAuthForwardConfig`?

**Answer:**

It forwards the `Authorization` header and `X-Correlation-ID` from the incoming request to downstream Feign calls.

---

## Q18. How is order-service deployed with its own DB?

**Answer:**

Kubernetes uses:

```text
order-postgres-secret.yaml
order-postgres-svc.yaml
order-postgres-statefulset.yaml
order-service-configmap.yaml
order-service-deployment.yaml
```

The configmap points order-service to:

```text
jdbc:postgresql://order-postgres:5432/amazondb-orders
```

---

## Q19. How can you prove S3-READDB is working?

**Answer:**

Run endpoints like:

```text
GET /api/orders/user/1/summary
GET /api/orders/product/1/sales?startDate=2026-03-01&endDate=2026-03-31
```

Then explain that results come from order-service through HTTP/Feign, not direct cross-service SQL.

---

## Q20. What is the most important evaluation sentence?

**Answer:**

> S3-READDB makes order-service the only owner of order read data. It exposes read endpoints through `OrderController`, calculates responses in `OrderReadService`, queries order-owned tables through `OrderRepository`, and lets other services consume those endpoints using `OrderServiceClient` Feign methods.

---

# Part L — Possible Issues / Things to Be Aware Of

---

## 61. RabbitMQ retry property

In `application.yml`, the current config has:

```yaml
max-retries: 3
```

Spring Boot commonly expects:

```yaml
max-attempts: 3
```

This is more relevant to event consumers than pure S3-READDB, but it is worth knowing if RabbitMQ retry behavior is discussed.

---

## 62. Repository still contains some cross-service-looking methods

`OrderRepository` still has methods related to shipments and transactions.

These are not part of the pure S3 read endpoints. If asked, you can say:

> The S3-READDB endpoints themselves use order-owned tables. Some remaining saga-related methods may belong to S3-EVENTS cleanup, but the read endpoints and Feign contracts satisfy the read DB isolation goal.

---

## 63. ProductDTO uses `active`, not `status`

Your current `ProductDTO` has:

```java
Boolean active
Map<String, Object> metadata
```

not:

```java
String status
String brand
```

So recommendation filtering uses:

```java
product.active() != null && product.active()
```

and brand may be extracted from metadata if needed.

---

# Final Mental Model

Think of S3-READDB as four layers:

```text
1. Endpoint layer:
   OrderController

2. Business read layer:
   OrderReadService

3. Database query layer:
   OrderRepository

4. Shared communication layer:
   contracts DTOs + OrderServiceClient
```

And the main rule:

```text
Other services do not read order tables.
They call order-service.
```

If you remember this, you can answer most conceptual questions.

---

# One-Minute Evaluation Explanation

> S3-READDB is the order-service read isolation implementation. In M3, every service owns its own database, so user-service and product-service can no longer query `orders` or `order_items` directly. We solved this by adding read endpoints in order-service for user summaries, active order counts, delivered order counts, product sales, pending product counts, units sold, recent sales, purchase verification, order details, and order items. These endpoints are exposed in `OrderController`, implemented in `OrderReadService`, backed by `OrderRepository`, and consumed by other services through the shared `OrderServiceClient` Feign interface. The DTOs live in the contracts module so all services share the same response shapes. Order-service also uses Feign to read product and user data where needed, and RabbitMQ events for write side effects like stock deduction. Kubernetes gives order-service its own `order-postgres` database, completing the database isolation requirement.
