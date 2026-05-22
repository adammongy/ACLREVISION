# S1-INFRA Technical Evaluation Guide

**Project:** Amazon M3 Microservices  
**Branch scope:** S1-INFRA  
**Based on:** latest uploaded `M3(5).zip` and the M3 description PDF  
**Main idea:** S1-INFRA is the infrastructure foundation around `user-service` and the platform entry point.

---

## 1. What S1-INFRA Means

S1-INFRA is **not** a normal business feature like:

- Get user order summary
- Deactivate user
- Top buyers report
- Find users by language

Those are S1 feature branches.  
**S1-INFRA is the technical infrastructure that makes those features work correctly in M3.**

In simple terms, S1-INFRA adds and configures:

1. **API Gateway**
   - One public entry point for the system.
   - Routes requests to the correct microservice.

2. **JWT validation at the gateway**
   - The gateway checks the token before forwarding requests.
   - It forwards user identity information to backend services.

3. **Kubernetes deployment for the gateway**
   - Gateway runs as a pod.
   - It is exposed externally using NodePort `30080`.

4. **User-service Kubernetes configuration**
   - User-service connects to its own PostgreSQL database.
   - User-service gets Feign URLs, MongoDB URI, RabbitMQ config, Redis config, and JWT secret.

5. **Monitoring**
   - Prometheus scrapes `user-service` metrics.
   - Grafana displays dashboards.
   - Loki stores logs.

6. **MongoDB infrastructure**
   - MongoDB remains a shared NoSQL instance in M3.
   - Services use their own collections inside the shared MongoDB.

---

## 2. Why S1-INFRA Exists in M3

In M1/M2, the project was closer to a monolith-style system with shared infrastructure and many direct DB connections.

In M3, the system moves toward real microservices:

- Each service owns its own PostgreSQL database.
- Services communicate through Feign and RabbitMQ.
- API Gateway becomes the single entry point.
- Observability is required through Prometheus, Grafana, and logs.
- Kubernetes is used to deploy the system locally on MiniKube.

S1-INFRA gives `user-service` and the platform the infrastructure needed for this new architecture.

---

## 3. High-Level Architecture

```text
Client / Postman / Browser
        |
        v
API Gateway :8080
NodePort: 30080 in Kubernetes
        |
        |-- /api/users/**, /api/auth/**       --> user-service
        |-- /api/products/**                  --> product-service
        |-- /api/orders/**, /api/order-items/** --> order-service
        |-- /api/shipments/**                 --> shipping-service
        |-- /api/transactions/**              --> billing-service
```

Monitoring/logging flow:

```text
user-service / api-gateway / other services
        |
        |-- /actuator/prometheus --> Prometheus
        |
        |-- logs via Loki4j ------> Loki
                                  |
                                  v
                               Grafana
```

MongoDB flow:

```text
user-service --------> MongoDB shared instance
product-service -----> MongoDB shared instance
order-service -------> MongoDB shared instance
shipping-service ----> MongoDB shared instance
billing-service -----> MongoDB shared instance
```

Each service owns its own collections logically, even though the MongoDB instance itself is shared.

---

# 4. S1-INFRA File Map

## Core files

| File | Role |
|---|---|
| `M3/pom.xml` | Adds `api-gateway` as a Maven module |
| `api-gateway/pom.xml` | Gateway dependencies and packaging |
| `ApiGatewayApplication.java` | Starts the gateway application |
| `JwtGatewayFilter.java` | Validates JWT and forwards headers |
| `api-gateway/application.yml` | Defines gateway routes and actuator exposure |
| `api-gateway/Dockerfile` | Builds gateway container image |
| `k8s/api-gateway/api-gateway-configmap.yaml` | Gateway environment variables |
| `k8s/api-gateway/api-gateway-deployment.yaml` | Runs gateway in Kubernetes |
| `k8s/api-gateway/api-gateway-service.yaml` | Exposes gateway through NodePort `30080` |
| `k8s/secrets/jwt-secret.yaml` | Shared JWT secret |
| `k8s/configmaps/user-service-configmap.yaml` | Runtime config for user-service |
| `k8s/deployments/user-service-deployment.yaml` | Runs user-service in Kubernetes |
| `user-service/src/main/resources/application.yml` | User-service local/default app config |
| `user-service/src/main/resources/logback-spring.xml` | User-service console + Loki logging |
| `k8s/monitoring/prometheus/prometheus-configmap.yaml` | Prometheus scrape config |
| `k8s/monitoring/grafana/dashboards/user-dashboard.json` | User-service dashboard |
| `k8s/monitoring/grafana/grafana-datasources.yaml` | Grafana data sources: Prometheus and Loki |
| `k8s/monitoring/grafana/grafana-dashboard-provider.yaml` | Auto-loads dashboard JSON files |
| `k8s/monitoring/loki/*` | Loki log storage infrastructure |
| `k8s/secrets/mongo-secret.yaml` | MongoDB credentials |
| `k8s/services/mongo-svc.yaml` | MongoDB Kubernetes service |
| `k8s/statefulsets/mongo-statefulset.yaml` | Runs MongoDB as a StatefulSet |
| `k8s/pvcs/mongo-pvc.yaml` | Extra MongoDB persistent volume claim |

---

# 5. Root Maven Project

## File

```text
M3/pom.xml
```

## Important part

```xml
<modules>
    <module>contracts</module>
    <module>user-service</module>
    <module>product-service</module>
    <module>order-service</module>
    <module>shipping-service</module>
    <module>billing-service</module>
    <module>api-gateway</module>
</modules>
```

## What it does

This tells Maven that `api-gateway` is part of the full multi-module project.

Before M3, the system had the main backend services.  
In M3, `api-gateway` becomes a new module.

## How to explain it

> The root `pom.xml` registers `api-gateway` as part of the Maven build, so it can be compiled, packaged, and deployed like the other services.

## Possible evaluator question

**Q: Why add `api-gateway` to the root `pom.xml`?**  
**A:** Because Maven needs to know the gateway is part of the multi-module project. Without it, `mvn clean package` from the root would not build the gateway module.

---

# 6. API Gateway Module

---

## 6.1 `api-gateway/pom.xml`

## File

```text
M3/api-gateway/pom.xml
```

## What it does

This file defines the dependencies needed by the gateway.

Important dependencies:

### Spring Cloud Gateway

```xml
<artifactId>spring-cloud-starter-gateway-server-webflux</artifactId>
```

Purpose:

- Enables Spring Cloud Gateway.
- Allows route definitions.
- Forwards requests to backend services.
- Runs on WebFlux/reactive stack.

### Spring Boot Actuator

```xml
<artifactId>spring-boot-starter-actuator</artifactId>
```

Purpose:

- Enables `/actuator/health`.
- Enables `/actuator/prometheus`.
- Used by Kubernetes probes and Prometheus.

### JJWT

```xml
<artifactId>jjwt-api</artifactId>
<artifactId>jjwt-impl</artifactId>
<artifactId>jjwt-jackson</artifactId>
```

Purpose:

- Parses and validates JWT tokens.
- Used by `JwtGatewayFilter`.

### WebFlux starter

```xml
<artifactId>spring-boot-starter-webflux</artifactId>
```

Purpose:

- Provides WebFlux runtime support.
- Gateway works on reactive infrastructure.

### Spring Boot Maven Plugin

```xml
<artifactId>spring-boot-maven-plugin</artifactId>
```

Purpose:

- Repackages the module as a runnable Spring Boot JAR.
- Sets the main class:
  `com.team02.amazon.gateway.ApiGatewayApplication`.

## How to explain it

> `api-gateway/pom.xml` gives the gateway the libraries needed for routing, JWT validation, actuator health/metrics endpoints, and packaging as a runnable service.

## Possible evaluator question

**Q: Why does the gateway use WebFlux?**  
**A:** Spring Cloud Gateway is built on reactive WebFlux, not traditional Spring MVC. That is why the gateway module uses the WebFlux stack.

---

## 6.2 `ApiGatewayApplication.java`

## File

```text
M3/api-gateway/src/main/java/com/team02/amazon/gateway/ApiGatewayApplication.java
```

## What it does

This is the main Spring Boot class:

```java
@SpringBootApplication
public class ApiGatewayApplication {
    public static void main(String[] args) {
        SpringApplication.run(ApiGatewayApplication.class, args);
    }
}
```

## How to explain it

> This class starts the API Gateway application. It is the entry point of the gateway service.

## Possible evaluator question

**Q: Does this class contain route logic?**  
**A:** No. It only starts the application. The route logic is in `application.yml`, and JWT logic is in `JwtGatewayFilter`.

---

# 7. Gateway Routing

---

## File

```text
M3/api-gateway/src/main/resources/application.yml
```

## What it does

This file defines route rules for the gateway.

Current routes:

```yaml
/api/users/**,/api/auth/**          -> http://user-service:8080
/api/products/**                    -> http://product-service:8080
/api/orders/**,/api/order-items/**  -> http://order-service:8080
/api/shipments/**                   -> http://shipping-service:8080
/api/transactions/**                -> http://billing-service:8080
```

## How routing works

When a request reaches the gateway:

1. Gateway checks the path.
2. It finds the matching route.
3. It applies the `JwtGatewayFilter`.
4. It forwards the request to the matching service.

Example:

```http
GET /api/users/1
```

goes to:

```text
http://user-service:8080/api/users/1
```

Example:

```http
GET /api/transactions/7
```

goes to:

```text
http://billing-service:8080/api/transactions/7
```

## Important technical detail

Every route has:

```yaml
filters:
  - JwtGatewayFilter
```

That means every route passes through your custom JWT filter.

But the filter itself bypasses:

- `/api/auth`
- `/actuator`
- `/health`

So login/register and health checks can work without an existing token.

## Actuator exposure

The file exposes:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "health,info,prometheus,gateway"
```

This enables:

```text
/actuator/health
/actuator/info
/actuator/prometheus
/actuator/gateway
```

## How to explain it

> `application.yml` is the routing map of the gateway. It tells the gateway which backend service should receive each URL path.

## Possible evaluator questions

**Q: Why route `/api/auth/**` to user-service?**  
**A:** Authentication endpoints like login/register belong to user-service, so the gateway forwards auth requests there.

**Q: Why is `/api/transactions/**` routed to billing-service?**  
**A:** Billing-service owns transaction endpoints, so the gateway forwards transaction requests to it.

**Q: Why is the JWT filter listed on `/api/auth/**` if auth should be public?**  
**A:** The filter is applied globally to the route, but inside `JwtGatewayFilter`, `/api/auth` is explicitly bypassed.

---

# 8. JWT Gateway Filter

---

## File

```text
M3/api-gateway/src/main/java/com/team02/amazon/gateway/filter/JwtGatewayFilter.java
```

This is the most important S1-INFRA code file.

## What it does

`JwtGatewayFilter` checks incoming requests before they reach the backend services.

It performs:

1. Correlation ID handling
2. Public path bypass
3. Authorization header validation
4. JWT parsing
5. Claim extraction
6. Header forwarding
7. Unauthorized JSON response

---

## 8.1 It is a Gateway filter factory

The class extends:

```java
AbstractGatewayFilterFactory<JwtGatewayFilter.Config>
```

That means it can be used in route config like this:

```yaml
filters:
  - JwtGatewayFilter
```

The `name()` method returns:

```java
return "JwtGatewayFilter";
```

This matches the YAML filter name.

---

## 8.2 It reads the JWT secret

```java
@Value("${jwt.secret}")
private String jwtSecret;
```

The secret comes from:

```yaml
jwt:
  secret: ${JWT_SECRET:iXD9sF+UJvTkbMwx/bggmk/QOLq0xmVgyGGvVVvSEdY=}
```

In Kubernetes, `JWT_SECRET` comes from:

```text
k8s/secrets/jwt-secret.yaml
```

## Why this matters

The service that creates the token and the gateway that validates it must use the same secret.

If the secrets differ:

```text
Valid token from user-service -> rejected by gateway
```

---

## 8.3 It creates or forwards `X-Correlation-ID`

The filter checks:

```java
exchange.getRequest().getHeaders().getFirst("X-Correlation-ID")
```

If missing, it creates:

```java
UUID.randomUUID().toString()
```

Then it forwards the ID downstream.

## Why this matters

`X-Correlation-ID` is used for tracing.

Example flow:

```text
Gateway -> user-service -> order-service
```

If all logs contain the same correlation ID, debugging becomes easier.

---

## 8.4 It bypasses public paths

The filter allows these paths without requiring JWT:

```java
path.startsWith("/api/auth")
path.endsWith("/health")
path.startsWith("/actuator")
```

This means:

- Login/register can work without a token.
- Kubernetes can check health without a token.
- Prometheus can scrape metrics without a token.

## Important explanation

Auth endpoints must be public because the user does not have a token before login.

---

## 8.5 It checks the Authorization header

For protected paths, it expects:

```http
Authorization: Bearer <jwt>
```

Code logic:

```java
if (authHeader == null || !authHeader.startsWith("Bearer ")) {
    return unauthorized(exchange, "Missing or invalid Authorization header");
}
```

If missing, it returns `401 Unauthorized`.

---

## 8.6 It parses the JWT token

The filter extracts the token:

```java
String token = authHeader.substring(7);
```

Then parses it:

```java
Claims claims = Jwts.parser()
        .setSigningKey(jwtSecret.getBytes())
        .build()
        .parseClaimsJws(token)
        .getBody();
```

This validates the token signature using the shared secret.

## Technical note

The code uses the JJWT parser API. The dependency is included in `api-gateway/pom.xml`.

---

## 8.7 It extracts claims

The filter reads:

```java
String userId = String.valueOf(claims.get("uid"));
String role = claims.get("role", String.class);
```

Meaning the JWT should include:

```text
uid
role
```

Example token payload:

```json
{
  "uid": 1,
  "role": "CUSTOMER"
}
```

## Important evaluation note

If the JWT generated by `user-service` does not include `uid` and `role`, the gateway will not be able to correctly forward `X-User-Id` and `X-User-Role`.

---

## 8.8 It forwards user headers

After validating the token, it mutates the request:

```java
.header("X-User-Id", userId)
.header("X-User-Role", role)
.header("X-Correlation-ID", correlationId)
```

Then forwards it.

## Why this matters

Backend services can know:

- Who is making the request.
- What role they have.
- What trace ID belongs to the request.

---

## 8.9 It returns JSON for unauthorized requests

If token validation fails, it returns:

```json
{
  "status": 401,
  "error": "Unauthorized",
  "message": "...",
  "path": "..."
}
```

This is better than a blank 401 response.

---

## How to explain `JwtGatewayFilter`

> `JwtGatewayFilter` is the gateway security layer. It lets public auth and actuator requests pass, validates Bearer JWT tokens for protected requests, extracts the user ID and role from the token, forwards them as headers, and adds a correlation ID for tracing.

---

# 9. Gateway Dockerfile

## File

```text
M3/api-gateway/Dockerfile
```

## Content idea

```dockerfile
FROM eclipse-temurin:25-jdk
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

## What it does

This packages the gateway as a container image.

Steps:

1. Use Java 25 runtime image.
2. Set `/app` as working directory.
3. Copy gateway JAR into the container.
4. Expose port `8080`.
5. Run the JAR.

## How to explain it

> The Dockerfile lets Kubernetes run the API Gateway as a containerized Spring Boot service.

---

# 10. Gateway Kubernetes Files

---

## 10.1 Gateway ConfigMap

## File

```text
M3/k8s/api-gateway/api-gateway-configmap.yaml
```

## What it contains

```yaml
SPRING_APPLICATION_NAME: api-gateway
USER_SERVICE_URI: http://user-service:8080
PRODUCT_SERVICE_URI: http://product-service:8080
ORDER_SERVICE_URI: http://order-service:8080
SHIPPING_SERVICE_URI: http://shipping-service:8080
BILLING_SERVICE_URI: http://billing-service:8080
```

## What it does

It stores non-secret runtime configuration for the gateway.

## Important note

In the current `api-gateway/application.yml`, the service URLs are hardcoded:

```yaml
uri: http://user-service:8080
```

not using:

```yaml
uri: ${USER_SERVICE_URI:http://user-service:8080}
```

So the ConfigMap exists and is injected into the pod, but the route config currently does not depend on it.

## How to explain it safely

> The ConfigMap provides service URI environment variables for the gateway. The current route file already points to the same Kubernetes service names directly, so routing works, but using `${USER_SERVICE_URI:...}` would make the ConfigMap more actively used.

---

## 10.2 Gateway Deployment

## File

```text
M3/k8s/api-gateway/api-gateway-deployment.yaml
```

## What it does

It creates the API Gateway pod.

Important parts:

```yaml
name: api-gateway
namespace: amazon
replicas: 1
image: 02-cybercrew-amazon-api-gateway:latest
imagePullPolicy: Never
containerPort: 8080
```

## Key explanation

### `imagePullPolicy: Never`

This means Kubernetes will use a local image already built inside Minikube.

This is common in local MiniKube projects.

If the image is missing, the pod will fail with `ErrImageNeverPull`.

### `envFrom`

```yaml
envFrom:
  - configMapRef:
      name: api-gateway-config
```

This loads all ConfigMap values as environment variables.

### JWT secret

```yaml
env:
  - name: JWT_SECRET
    valueFrom:
      secretKeyRef:
        name: jwt-secret
        key: JWT_SECRET
```

This loads the JWT secret from Kubernetes Secret.

### Readiness probe

```yaml
readinessProbe:
  httpGet:
    path: /actuator/health
    port: 8080
```

Kubernetes uses this to know when the pod is ready to receive traffic.

### Liveness probe

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health
    port: 8080
```

Kubernetes uses this to know whether the pod should be restarted.

## How to explain it

> The gateway deployment runs one gateway pod, injects configuration and JWT secret, exposes container port 8080, and uses `/actuator/health` for health checks.

---

## 10.3 Gateway Service

## File

```text
M3/k8s/api-gateway/api-gateway-service.yaml
```

## What it does

It exposes the gateway outside the cluster.

Important part:

```yaml
type: NodePort
nodePort: 30080
```

## How it works

Inside the cluster:

```text
api-gateway:8080
```

Outside the cluster:

```text
http://<minikube-ip>:30080
```

## Why it matters

The client should not call every service separately.

Instead, the client calls the gateway:

```text
http://<minikube-ip>:30080/api/users/1
```

and the gateway forwards internally to:

```text
http://user-service:8080/api/users/1
```

## Possible evaluator question

**Q: Why use NodePort?**  
**A:** In local MiniKube, NodePort is an easy way to expose the gateway externally. It opens port `30080` on the Minikube node.

---

# 11. JWT Secret

## File

```text
M3/k8s/secrets/jwt-secret.yaml
```

## What it does

Stores:

```yaml
JWT_SECRET: <base64 value>
```

The decoded value is the shared JWT secret.

## Why it is a Secret, not a ConfigMap

A JWT secret is sensitive.  
It should not be stored as normal plain config.

## How it is used

The gateway deployment reads it:

```yaml
name: JWT_SECRET
secretKeyRef:
  name: jwt-secret
  key: JWT_SECRET
```

User-service also reads it from the same secret.

## How to explain it

> `jwt-secret.yaml` ensures both user-service and api-gateway use the same signing secret. User-service creates tokens with it, and the gateway validates tokens with it.

---

# 12. User-Service Kubernetes Config

---

## 12.1 User Service ConfigMap

## File

```text
M3/k8s/configmaps/user-service-configmap.yaml
```

## What it contains

Important values:

```yaml
SPRING_DATASOURCE_URL: jdbc:postgresql://user-postgres:5432/amazondb-users
SPRING_DATASOURCE_USERNAME: postgres

SPRING_DATA_REDIS_HOST: redis
SPRING_DATA_REDIS_PORT: 6379
SPRING_DATA_REDIS_PASSWORD: redispass

SPRING_DATA_MONGODB_URI: mongodb://root:rootpass@mongo:27017/amazonmongo?authSource=admin

SPRING_RABBITMQ_HOST: rabbitmq
SPRING_RABBITMQ_PORT: 5672
SPRING_RABBITMQ_USERNAME: guest
SPRING_RABBITMQ_PASSWORD: guest

FEIGN_ORDER_SERVICE_URL: http://order-service:8080
FEIGN_BILLING_SERVICE_URL: http://billing-service:8080

JWT_EXPIRATION_MS: 86400000
```

## What it does

It provides environment variables to user-service.

## Why it matters for S1-INFRA

### Database isolation

```text
user-service -> user-postgres -> amazondb-users
```

User-service connects only to its own database.

### Redis

Used for caching.

### MongoDB

Used for event logging.

### RabbitMQ

Used for publishing and consuming events.

### Feign

User-service needs Feign URLs for:

```text
order-service
billing-service
```

because S1 business features need to call them.

Examples:

- `S1-F3` order summary calls order-service.
- `S1-F4` deactivate user calls order-service active-count.
- `S1-F6` top buyers calls billing-service totals.
- `S1-F9` language preference with minimum orders calls order-service delivered count.

## How to explain it

> The user-service ConfigMap contains non-secret runtime values: database URL, Redis, MongoDB, RabbitMQ, Feign URLs, and JWT expiration.

---

## 12.2 User Service Deployment

## File

```text
M3/k8s/deployments/user-service-deployment.yaml
```

## What it does

Runs user-service as a Kubernetes pod.

Important parts:

```yaml
image: 02-cybercrew-amazon-user-service:latest
imagePullPolicy: Never
containerPort: 8080
```

## Environment sources

```yaml
envFrom:
  - configMapRef:
      name: user-service-configmap
  - secretRef:
      name: user-postgres-secret
```

This loads:

- ConfigMap values.
- PostgreSQL secret values.

JWT secret is loaded separately:

```yaml
env:
  - name: JWT_SECRET
    valueFrom:
      secretKeyRef:
        name: jwt-secret
        key: JWT_SECRET
```

## Health checks

Uses:

```text
/actuator/health
```

for readiness and liveness.

## How to explain it

> The user-service deployment starts user-service with its database config, Feign URLs, RabbitMQ/Mongo/Redis config, and shared JWT secret.

---

# 13. User-Service Application Config

## File

```text
M3/user-service/src/main/resources/application.yml
```

## What it does

This is the default configuration for user-service.

## Important parts

### PostgreSQL

```yaml
spring:
  datasource:
    url: jdbc:postgresql://user-postgres:5432/amazondb-users
```

Purpose:

- User-service connects to its own database.
- Supports M3 database isolation.

### Redis

```yaml
spring:
  data:
    redis:
      host: redis
      port: 6379
      password: redispass
```

Purpose:

- Used for caching.

### RabbitMQ

```yaml
spring:
  rabbitmq:
    host: rabbitmq
    port: 5672
```

Purpose:

- Used for publishing and consuming events.

### MongoDB

```yaml
spring:
  mongodb:
    uri: mongodb://root:rootpass@mongo:27017/amazonmongo?authSource=admin
```

Purpose:

- Used for event logging.

### Feign URLs

```yaml
feign:
  order-service:
    url: ${FEIGN_ORDER_SERVICE_URL:http://order-service:8080}
  billing-service:
    url: ${FEIGN_BILLING_SERVICE_URL:http://billing-service:8080}
```

Purpose:

- Lets user-service call other services over HTTP.
- Avoids cross-service SQL.

### Actuator

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "prometheus,health,info"
```

Purpose:

- Exposes metrics and health endpoints.

## Important note

The Rabbit retry config currently uses:

```yaml
max-retries: 3
```

Many Spring Boot AMQP examples use:

```yaml
max-attempts: 3
```

If retry behavior does not work as expected, this is the property to check.

## How to explain it

> This file configures user-service to connect to its own DB, Redis, MongoDB, RabbitMQ, and other services through Feign, while also exposing metrics for Prometheus.

---

# 14. User-Service Logging

## File

```text
M3/user-service/src/main/resources/logback-spring.xml
```

## What it does

Configures user-service logs.

It has two appenders:

1. Console appender
2. Loki4j appender

---

## 14.1 Console logs

Pattern includes:

```text
%X{X-Correlation-ID:-}%X{correlationId:-}
```

This means logs try to include the correlation ID.

## 14.2 Loki logs

The Loki appender sends logs to:

```text
http://loki.monitoring.svc.cluster.local:3100/loki/api/v1/push
```

Labels:

```text
app=${appName},host=${HOSTNAME}
```

## Why this matters

You can trace logs in Grafana/Loki by:

- service name
- host
- correlation ID

## How to explain it

> `logback-spring.xml` sends user-service logs to both console and Loki, and includes correlation IDs for distributed tracing.

---

# 15. Prometheus Monitoring

---

## 15.1 Prometheus ConfigMap

## File

```text
M3/k8s/monitoring/prometheus/prometheus-configmap.yaml
```

## What it does

It tells Prometheus which services to scrape.

Important S1-INFRA scrape job:

```yaml
- job_name: user-service
  metrics_path: /actuator/prometheus
  static_configs:
    - targets: ['user-service.amazon.svc.cluster.local:8080']
```

## How it works

Prometheus periodically calls:

```text
http://user-service.amazon.svc.cluster.local:8080/actuator/prometheus
```

and collects metrics.

Examples of metrics:

- HTTP request count
- HTTP request duration
- Error counts
- JVM memory
- process/system metrics

## Other scrape jobs

The file also scrapes:

- billing-service
- order-service
- shipping-service
- product-service

But for S1-INFRA, the user-service job is the most important.

## How to explain it

> Prometheus config tells Prometheus to scrape user-service actuator metrics every 15 seconds.

---

## 15.2 Prometheus Deployment / Service / PVC

Files:

```text
M3/k8s/monitoring/prometheus/prometheus-deployment.yaml
M3/k8s/monitoring/prometheus/prometheus-service.yaml
M3/k8s/monitoring/prometheus/prometheus-pvc.yaml
```

## What they do

- Deployment runs Prometheus.
- Service exposes Prometheus.
- PVC stores Prometheus data.

## How to explain it

> These files run Prometheus inside Kubernetes, expose it, and give it persistent storage.

---

# 16. Grafana Monitoring

---

## 16.1 User Dashboard

## File

```text
M3/k8s/monitoring/grafana/dashboards/user-dashboard.json
```

## What it does

This is the dashboard for user-service.

It displays:

- HTTP request rate
- HTTP p95 latency
- JVM memory used
- User-service error count
- User-service activity logs
- Correlation trace logs

## How to explain it

> This dashboard lets us observe user-service performance and logs from Grafana.

---

## 16.2 Grafana Datasources

## File

```text
M3/k8s/monitoring/grafana/grafana-datasources.yaml
```

## What it does

Defines:

```yaml
Prometheus -> http://prometheus.monitoring.svc.cluster.local:9090
Loki       -> http://loki.monitoring.svc.cluster.local:3100
```

## Why this matters

Grafana needs data sources:

- Prometheus for metrics.
- Loki for logs.

## How to explain it

> Grafana datasources connect Grafana to Prometheus and Loki.

---

## 16.3 Grafana Dashboard Provider

## File

```text
M3/k8s/monitoring/grafana/grafana-dashboard-provider.yaml
```

## What it does

Tells Grafana to load dashboards from:

```text
/var/lib/grafana/dashboards
```

## How to explain it

> The dashboard provider lets Grafana automatically load dashboard JSON files like `user-dashboard.json`.

---

## 16.4 Grafana Deployment / Service / PVC

Files:

```text
M3/k8s/monitoring/grafana/grafana-deployment.yaml
M3/k8s/monitoring/grafana/grafana-service.yaml
M3/k8s/monitoring/grafana/grafana-pvc.yaml
```

## What they do

- Deployment runs Grafana.
- Service exposes Grafana UI.
- PVC stores Grafana data.

## How to explain it

> These files run Grafana, expose the dashboard UI, and keep Grafana storage persistent.

---

# 17. Loki Logging

---

## Files

```text
M3/k8s/monitoring/loki/loki-configmap.yaml
M3/k8s/monitoring/loki/loki-statefulset.yaml
M3/k8s/monitoring/loki/loki-service.yaml
M3/k8s/monitoring/loki/loki-pvc.yaml
```

## What Loki does

Loki stores logs.

Prometheus stores metrics.  
Loki stores logs.  
Grafana displays both.

## How it connects to user-service

`user-service/logback-spring.xml` sends logs to:

```text
loki.monitoring.svc.cluster.local:3100
```

Grafana reads logs from Loki.

## How to explain it

> Loki is the log backend. User-service sends logs to Loki, and Grafana displays them next to metrics.

---

# 18. MongoDB Infrastructure

---

## 18.1 Mongo Secret

## File

```text
M3/k8s/secrets/mongo-secret.yaml
```

## What it does

Stores:

```yaml
MONGO_INITDB_ROOT_USERNAME: root
MONGO_INITDB_ROOT_PASSWORD: rootpass
```

## How to explain it

> MongoDB credentials are stored as a Kubernetes Secret.

---

## 18.2 Mongo Service

## File

```text
M3/k8s/services/mongo-svc.yaml
```

## What it does

Creates a Kubernetes service named:

```text
mongo
```

It is headless:

```yaml
clusterIP: None
```

## Why this matters

Services connect to MongoDB using:

```text
mongo:27017
```

Example URI:

```text
mongodb://root:rootpass@mongo:27017/amazonmongo?authSource=admin
```

## How to explain it

> `mongo-svc.yaml` gives MongoDB a stable Kubernetes DNS name.

---

## 18.3 Mongo StatefulSet

## File

```text
M3/k8s/statefulsets/mongo-statefulset.yaml
```

## What it does

Runs MongoDB as a StatefulSet.

Important parts:

```yaml
image: mongo:7
port: 27017
mountPath: /data/db
volumeClaimTemplates:
  storage: 2Gi
```

## Why StatefulSet?

MongoDB is stateful.  
It stores data.

StatefulSet gives:

- stable identity
- stable storage
- safer database deployment pattern than normal Deployment

## How to explain it

> MongoDB is deployed as a StatefulSet because it is a stateful database and needs persistent storage.

---

## 18.4 Mongo PVC

## File

```text
M3/k8s/pvcs/mongo-pvc.yaml
```

## What it does

Creates a standalone PVC for MongoDB.

## Important note

The Mongo StatefulSet already uses `volumeClaimTemplates`, so this standalone PVC may be redundant unless another manifest uses it.

## How to explain it

> The PVC provides persistent storage. In this version, the StatefulSet already creates its own PVC from `volumeClaimTemplates`, so this file may be extra.

---

# 19. Complete Request Flow Example

## Scenario

User wants to call:

```http
GET /api/users/1
Authorization: Bearer <token>
```

## Step-by-step

1. Client sends request to:

```text
http://<minikube-ip>:30080/api/users/1
```

2. Kubernetes sends it to:

```text
api-gateway service
```

3. API Gateway receives the request.

4. Gateway route matches:

```text
/api/users/** -> user-service
```

5. `JwtGatewayFilter` runs.

6. Filter checks if path is public.

```text
/api/users/1 is protected
```

7. Filter checks `Authorization: Bearer <token>`.

8. Filter validates JWT using `JWT_SECRET`.

9. Filter extracts:

```text
uid
role
```

10. Filter adds headers:

```text
X-User-Id
X-User-Role
X-Correlation-ID
```

11. Gateway forwards request to:

```text
http://user-service:8080/api/users/1
```

12. User-service handles request.

13. User-service logs include correlation ID.

14. Prometheus can scrape user-service metrics.

15. Grafana can show metrics/logs.

---

# 20. Testing Commands

## Build gateway JAR

```bash
mvn -pl api-gateway -am clean package -DskipTests
```

## Build Docker image

If using Minikube Docker daemon:

```bash
eval $(minikube docker-env)
docker build -t 02-cybercrew-amazon-api-gateway:latest api-gateway
```

On Windows PowerShell:

```powershell
minikube docker-env | Invoke-Expression
docker build -t 02-cybercrew-amazon-api-gateway:latest .\api-gateway
```

## Apply gateway Kubernetes files

```bash
kubectl apply -f k8s/api-gateway/api-gateway-configmap.yaml
kubectl apply -f k8s/secrets/jwt-secret.yaml
kubectl apply -f k8s/api-gateway/api-gateway-deployment.yaml
kubectl apply -f k8s/api-gateway/api-gateway-service.yaml
```

## Check gateway pod

```bash
kubectl get pods -n amazon
kubectl logs deployment/api-gateway -n amazon
kubectl describe pod -l app=api-gateway -n amazon
```

## Check gateway service

```bash
kubectl get svc api-gateway -n amazon
```

## Access gateway

```bash
minikube ip
```

Then:

```text
http://<minikube-ip>:30080/actuator/health
```

Expected:

```json
{"status":"UP"}
```

## Test public auth route

```bash
curl http://<minikube-ip>:30080/api/auth/login
```

Result depends on method/body, but it should not fail because of missing JWT.

## Test protected route without token

```bash
curl http://<minikube-ip>:30080/api/users/1
```

Expected:

```json
{
  "status": 401,
  "error": "Unauthorized",
  "message": "Missing or invalid Authorization header",
  "path": "/api/users/1"
}
```

## Test protected route with token

```bash
curl -H "Authorization: Bearer <token>" \
     http://<minikube-ip>:30080/api/users/1
```

Expected:

- Gateway validates token.
- Request reaches user-service.

## Check Prometheus target

Port-forward Prometheus if needed:

```bash
kubectl port-forward svc/prometheus 9090:9090 -n monitoring
```

Open:

```text
http://localhost:9090/targets
```

Look for:

```text
user-service
```

## Check Grafana

Port-forward Grafana:

```bash
kubectl port-forward svc/grafana 3000:3000 -n monitoring
```

Open:

```text
http://localhost:3000
```

Check the user-service dashboard.

---

# 21. Common Problems and How to Answer Them

## Problem 1: Gateway returns 401 for every route

Possible causes:

- Missing `Authorization: Bearer <token>`.
- JWT secret mismatch.
- Token does not contain `uid` or `role`.
- Token expired.

How to explain:

> The gateway validates JWT before forwarding. If the token is missing, invalid, expired, or signed with a different secret, the gateway returns 401.

---

## Problem 2: Gateway pod says `ErrImageNeverPull`

Cause:

```yaml
imagePullPolicy: Never
```

means Kubernetes expects the image to already exist inside Minikube.

Fix:

```bash
eval $(minikube docker-env)
docker build -t 02-cybercrew-amazon-api-gateway:latest api-gateway
```

How to explain:

> Since this is local MiniKube, `imagePullPolicy: Never` avoids pulling from Docker Hub. The image must be built locally inside Minikube.

---

## Problem 3: Gateway health probe fails

Check:

- Is actuator dependency included?
- Is `/actuator/health` exposed?
- Is the app running on port 8080?
- Does the pod have errors?

How to explain:

> Kubernetes readiness/liveness probes call `/actuator/health`. If actuator is missing or the service crashes, the pod will not become ready.

---

## Problem 4: Prometheus does not show user-service target

Check:

- `user-service` pod is running.
- `user-service` service exists in namespace `amazon`.
- `management.endpoints.web.exposure.include` includes `prometheus`.
- Prometheus config target is correct:
  `user-service.amazon.svc.cluster.local:8080`.

How to explain:

> Prometheus scrapes the `/actuator/prometheus` endpoint. If the endpoint is not exposed or the service DNS is wrong, the target will be down.

---

## Problem 5: Grafana has dashboard but no data

Possible causes:

- Prometheus datasource not configured.
- Prometheus target is down.
- Time range is wrong.
- No requests were sent yet.

How to explain:

> Grafana only visualizes what Prometheus/Loki collect. If Prometheus has no metrics or Loki has no logs, the dashboard will be empty.

---

## Problem 6: Loki logs do not appear

Check:

- User-service has `logback-spring.xml`.
- Loki service DNS is correct:
  `loki.monitoring.svc.cluster.local`.
- Loki pod is running.
- User-service has Loki4j dependency in its `pom.xml`.
- Network between namespaces works.

How to explain:

> User-service sends logs to Loki using the Loki4j appender. Grafana reads those logs through the Loki datasource.

---

## Problem 7: MongoDB connection fails

Check:

- `mongo-secret` exists.
- `mongo` service exists.
- Mongo pod is running.
- URI uses correct credentials:
  `root/rootpass`.
- URI includes:
  `authSource=admin`.

How to explain:

> MongoDB is a shared NoSQL instance. Services connect using the `mongo` Kubernetes service name and authenticate using the root credentials from `mongo-secret`.

---

# 22. Technical Questions and Short Answers

## Q1: What is S1-INFRA?

S1-INFRA is the infrastructure setup for M3 around user-service and the platform. It includes API Gateway, JWT validation, Kubernetes gateway deployment, user-service config, monitoring, logging, and MongoDB infrastructure.

---

## Q2: Why do we need API Gateway?

Because clients should not call every microservice directly. The gateway gives one entry point and handles routing, security, and request forwarding.

---

## Q3: What does the gateway route?

It routes:

- `/api/users/**` and `/api/auth/**` to user-service
- `/api/products/**` to product-service
- `/api/orders/**` and `/api/order-items/**` to order-service
- `/api/shipments/**` to shipping-service
- `/api/transactions/**` to billing-service

---

## Q4: What does `JwtGatewayFilter` do?

It validates JWT tokens, bypasses auth/actuator endpoints, extracts user ID and role, adds headers, adds correlation ID, and returns 401 for invalid requests.

---

## Q5: Why is `/api/auth/**` bypassed?

Because users need to login/register before they have a JWT token.

---

## Q6: Why is `/actuator/**` bypassed?

Because Kubernetes probes and Prometheus need to access health and metrics endpoints without a user JWT.

---

## Q7: What headers does the gateway add?

- `X-User-Id`
- `X-User-Role`
- `X-Correlation-ID`

---

## Q8: What is `X-Correlation-ID`?

It is a tracing ID used to connect logs from the same request across multiple services.

---

## Q9: Why is `JWT_SECRET` stored as a Kubernetes Secret?

Because it is sensitive. It should not be stored as plain configuration.

---

## Q10: What happens if the gateway and user-service use different JWT secrets?

Tokens generated by user-service will fail validation at the gateway, causing 401 errors.

---

## Q11: Why does gateway use NodePort `30080`?

To expose the gateway outside the MiniKube cluster so Postman/browser can call it.

---

## Q12: Why does user-service have Feign URLs?

Because S1 features call order-service and billing-service using HTTP instead of direct SQL.

---

## Q13: Why does user-service connect to `user-postgres`?

Because in M3, each service has its own PostgreSQL instance. User-service owns `amazondb-users`.

---

## Q14: Why is MongoDB shared?

The M3 requirement keeps NoSQL databases as shared instances to avoid making MiniKube too heavy. Logical ownership is separated by collections/indexes/keyspaces.

---

## Q15: What does Prometheus do?

It collects metrics from `/actuator/prometheus`.

---

## Q16: What does Grafana do?

It displays dashboards using Prometheus metrics and Loki logs.

---

## Q17: What does Loki do?

It stores logs from services so Grafana can display/search them.

---

## Q18: Why use readiness and liveness probes?

Readiness checks if the pod can receive traffic.  
Liveness checks if the pod is alive or should be restarted.

---

# 23. What to Say in Evaluation

Use this answer if asked to summarize S1-INFRA:

> S1-INFRA sets up the infrastructure for user-service and the M3 platform. It adds the API Gateway as the single entry point, routes requests to the correct microservice, validates JWT tokens at the gateway, forwards user identity and correlation headers, deploys the gateway in Kubernetes through NodePort 30080, configures user-service with its isolated database and Feign/RabbitMQ/Mongo/Redis settings, and adds observability with Prometheus, Grafana, and Loki. It also includes MongoDB Kubernetes infrastructure because MongoDB remains a shared NoSQL database for event logging in M3.

---

# 24. Key Files to Memorize

```text
M3/pom.xml

M3/api-gateway/pom.xml
M3/api-gateway/Dockerfile
M3/api-gateway/src/main/java/com/team02/amazon/gateway/ApiGatewayApplication.java
M3/api-gateway/src/main/java/com/team02/amazon/gateway/filter/JwtGatewayFilter.java
M3/api-gateway/src/main/resources/application.yml

M3/k8s/api-gateway/api-gateway-configmap.yaml
M3/k8s/api-gateway/api-gateway-deployment.yaml
M3/k8s/api-gateway/api-gateway-service.yaml

M3/k8s/secrets/jwt-secret.yaml

M3/k8s/configmaps/user-service-configmap.yaml
M3/k8s/deployments/user-service-deployment.yaml
M3/user-service/src/main/resources/application.yml
M3/user-service/src/main/resources/logback-spring.xml

M3/k8s/monitoring/prometheus/prometheus-configmap.yaml
M3/k8s/monitoring/prometheus/prometheus-deployment.yaml
M3/k8s/monitoring/prometheus/prometheus-service.yaml
M3/k8s/monitoring/prometheus/prometheus-pvc.yaml

M3/k8s/monitoring/grafana/dashboards/user-dashboard.json
M3/k8s/monitoring/grafana/grafana-datasources.yaml
M3/k8s/monitoring/grafana/grafana-dashboard-provider.yaml
M3/k8s/monitoring/grafana/grafana-deployment.yaml
M3/k8s/monitoring/grafana/grafana-service.yaml
M3/k8s/monitoring/grafana/grafana-pvc.yaml

M3/k8s/monitoring/loki/loki-configmap.yaml
M3/k8s/monitoring/loki/loki-statefulset.yaml
M3/k8s/monitoring/loki/loki-service.yaml
M3/k8s/monitoring/loki/loki-pvc.yaml

M3/k8s/secrets/mongo-secret.yaml
M3/k8s/services/mongo-svc.yaml
M3/k8s/statefulsets/mongo-statefulset.yaml
M3/k8s/pvcs/mongo-pvc.yaml
```

---

# 25. Final Mental Model

Remember S1-INFRA as five layers:

```text
1. Entry point
   API Gateway

2. Security
   JWT validation + user headers

3. Deployment
   Kubernetes gateway and user-service manifests

4. Observability
   Prometheus + Grafana + Loki

5. Data infrastructure
   user-postgres config + MongoDB shared infra
```

If you can explain those five layers clearly, you can answer most technical and conceptual S1-INFRA questions.
