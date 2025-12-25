# toAPI - Docs

This repository aims to consentrated all the documenation related to the ```toapi.app```

### Domain Specific Language (DSL)

This defines the API \ Workflow contract to be used by toAPI.app.

* High-level tags:
   * ```id: "customer-enrich-and-route"``` - represents a unique identification for this API\Workflow.
   * ```labels``` - are tags in the workflow.
   * ```triggers``` - configuration what starts this API\Workflow.
   * ```schemas``` - definition of input \ output to be used during the API\Workflow.
   * ```policies``` - policies control the flow, settings retries, timeouts, rate limit, auth, idempotency and error strategy (dqls).
   * ```steps``` - step list to be used by API\Workflow.

* Trigger types (MVP-friendly)
   * http: request/response (API Gateway)
   * queue: message consumer  + ack/nack
   * cron: schedule (maybe after MVP)
   * webhook: is HTTP with signature and extra validation.

* Step Types (MVP)
  * validate - (schema + rules)
  * transform - (map/patch/templating)
  * call_http - (sync)
  * call_grpc - (sync)
  * persist - (save/load) — uses simple “kv” or postgres/mongo
  * publish_queue
  * respond - (HTTP)
  * branch - (when conditional; it is possible to do without type, only with when attribute)
  * fail - (explicit error)


See a full example below:

```yaml
version: "1.0"
id: "customer-enrich-and-route"
name: "Customer Enrich + Validate + Persist + Fanout"
description: "Recebe request, valida, enriquece, persiste e publica eventos"
labels:
  product: "toapi"
  env: "prod"

triggers:
  - id: "http_main"
    type: "http"
    method: "POST"
    path: "/v1/orders"
    auth:
      type: "api_key"
      header: "x-api-key"
      secretRef: "secrets.orders_api_key"
    input:
      contentType: "application/json"
      body:
        schemaRef: "#/schemas/CreateOrderRequest"
    response:
      onSuccess:
        status: 201
        body:
          json:
            orderId: "${ctx.steps.persist_order.output.id}"
            status: "CREATED"
      onError:
        status: 400
        body:
          json:
            error: "${ctx.error.message}"
            code: "${ctx.error.code}"

schemas:
  CreateOrderRequest:
    type: "object"
    required: ["userId", "items"]
    properties:
      userId: { type: "string", minLength: 1 }
      items:
        type: "array"
        minItems: 1
        items:
          type: "object"
          required: ["sku", "qty"]
          properties:
            sku: { type: "string" }
            qty: { type: "integer", minimum: 1 }

policy:
  timeoutMs: 3000
  retry:
    maxAttempts: 2
    backoffMs: 200
    jitter: true
    retryOn: ["timeout", "5xx", "network"]
  rateLimit:
    scope: "trigger"
    keyExpr: "${ctx.trigger.headers['x-api-key']}"
    rps: 50
  idempotency:
    enabled: true
    keyExpr: "${ctx.trigger.headers['Idempotency-Key']}"
  observability:
    tracing: true
    metrics: true
    logs: true
    sampleRate: 1.0

steps:
  - id: "validate_in"
    type: "validate"
    input:
      schemaRef: "#/schemas/CreateOrderRequest"
      dataExpr: "${ctx.trigger.body}"
    onError:
      code: "VALIDATION_ERROR"
      message: "Invalid request"

  - id: "enrich_user"
    type: "call_http"
    when: "${ctx.trigger.body.userId != null}"
    policy:
      timeoutMs: 1500
      retry:
        maxAttempts: 3
        backoffMs: 150
        retryOn: ["timeout", "5xx", "network"]
    request:
      method: "GET"
      url: "https://customer.service/v1/users/${ctx.trigger.body.userId}"
      headers:
        x-trace-id: "${ctx.trace.traceId}"
    output:
      saveAs: "customer"   # escreve em ctx.steps.enrich_user.output.customer

  - id: "build_order_doc"
    type: "transform"
    input:
      json:
        userId: "${ctx.trigger.body.userId}"
        items: "${ctx.trigger.body.items}"
        customerTier: "${ctx.steps.enrich_user.output.body.tier}"
        createdAt: "${now()}"
    output:
      saveAs: "orderDoc"

  - id: "persist_order"
    type: "persist"
    action: "insert"
    store:
      type: "mongo"
      databaseRef: "stores.main_mongo"
      collection: "orders"
    input:
      documentExpr: "${ctx.steps.build_order_doc.output}"
    output:
      saveAs: "persistResult" # ctx.steps.persist_order.output

  - id: "publish_event"
    type: "publish_queue"
    policy:
      dlq:
        enabled: true
        queueRef: "queues.orders_events_dlq"
      retry:
        maxAttempts: 5
        backoffMs: 300
        retryOn: ["timeout", "5xx", "network", "broker_unavailable"]
    queueRef: "queues.orders_events"
    message:
      keyExpr: "${ctx.steps.persist_order.output.id}"
      headers:
        eventType: "OrderCreated"
        traceId: "${ctx.trace.traceId}"
      payload:
        json:
          orderId: "${ctx.steps.persist_order.output.id}"
          userId: "${ctx.trigger.body.userId}"
          tier: "${ctx.steps.enrich_user.output.body.tier}"

  - id: "respond"
    type: "respond"
    response:
      status: 201
      body:
        json:
          orderId: "${ctx.steps.persist_order.output.id}"
          ok: true
```
