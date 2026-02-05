# Module 12: Integration Framework - External Integrations Specification

## Overview

This document defines how the Integration Framework module integrates with external systems, including OpenAPI specification generation, API gateway integration, partner API consumption, AI/LLM services for connector generation, and the events published by this module.

---

## 1. OpenAPI Specification Generation

### 1.1 Specification Overview

The Integration Framework automatically generates and maintains an OpenAPI 3.0 specification that documents all available API endpoints.

### 1.2 Specification Structure

```yaml
openapi: 3.0.3
info:
  title: LOS Integration Framework API
  description: Enterprise-grade API for Loan Origination System integrations
  version: 1.0.0
  contact:
    name: API Support
    email: api-support@los.example.com
    url: https://docs.los.example.com/support
  license:
    name: Proprietary
    url: https://los.example.com/license
  x-logo:
    url: https://cdn.los.example.com/logo.png
    altText: LOS Logo

servers:
  - url: https://api.los.example.com/v1
    description: Production
  - url: https://api.staging.los.example.com/v1
    description: Staging
  - url: https://sandbox.api.los.example.com/v1
    description: Sandbox

tags:
  - name: API Clients
    description: API client registration and management
  - name: API Keys
    description: API key lifecycle management
  - name: Webhooks
    description: Webhook subscription management
  - name: Connectors
    description: Connector marketplace and configuration
  - name: AI Generation
    description: AI-powered connector generation
  - name: Sandboxes
    description: Sandbox environment management
  - name: Analytics
    description: Usage analytics and reporting

security:
  - bearerAuth: []
  - apiKeyAuth: []
```

### 1.3 Dynamic Specification Generation

```yaml
# Connector-specific endpoints are dynamically added
/connectors/{connector_slug}/execute/{operation}:
  post:
    summary: Execute connector operation
    description: Dynamically generated based on connector configuration
    tags:
      - Connectors
    parameters:
      - name: connector_slug
        in: path
        required: true
        schema:
          type: string
      - name: operation
        in: path
        required: true
        schema:
          type: string
    requestBody:
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ConnectorRequest_{connector_slug}_{operation}'
    responses:
      '200':
        description: Operation successful
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ConnectorResponse_{connector_slug}_{operation}'
```

### 1.4 Specification Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /integrations/openapi` | Full OpenAPI specification (JSON) |
| `GET /integrations/openapi.yaml` | Full OpenAPI specification (YAML) |
| `GET /integrations/openapi/webhooks` | Webhook event schemas only |
| `GET /integrations/openapi/connectors` | Connector schemas only |
| `GET /integrations/openapi/connectors/{slug}` | Specific connector schema |

### 1.5 Specification Generation Rules

1. **Automatic Updates**: Spec regenerated when connectors are added/modified
2. **Version Tracking**: Spec version increments with changes
3. **Schema Validation**: All generated schemas validated before publishing
4. **Caching**: Spec cached for 5 minutes, invalidated on changes
5. **Diff Generation**: Change diff available for version comparison

---

## 2. Kong/API Gateway Integration

### 2.1 Gateway Architecture

```
                                    ┌─────────────────────┐
                                    │    Kong Gateway     │
                                    │  (Rate Limiting,    │
                                    │   Auth, Routing)    │
                                    └──────────┬──────────┘
                                               │
              ┌────────────────────────────────┼────────────────────────────────┐
              │                                │                                │
    ┌─────────▼─────────┐          ┌──────────▼──────────┐          ┌─────────▼─────────┐
    │  Integration API  │          │   Connector Gateway  │          │   Webhook Worker  │
    │     Service       │          │      Service         │          │     Service       │
    └───────────────────┘          └──────────────────────┘          └───────────────────┘
```

### 2.2 Kong Service Configuration

```yaml
# Kong declarative configuration
_format_version: "2.1"
_transform: true

services:
  - name: integration-api
    url: http://integration-api.internal:8080
    connect_timeout: 5000
    write_timeout: 60000
    read_timeout: 60000
    retries: 3
    routes:
      - name: integration-api-route
        paths:
          - /v1/integrations
        strip_path: false
        preserve_host: true
    plugins:
      - name: rate-limiting
        config:
          minute: 1000
          hour: 10000
          policy: redis
          redis_host: redis.internal
          hide_client_headers: false

      - name: key-auth
        config:
          key_names: ["X-API-Key", "apikey"]
          hide_credentials: true

      - name: jwt
        config:
          uri_param_names: []
          cookie_names: []
          claims_to_verify:
            - exp
            - nbf
          maximum_expiration: 86400

      - name: request-transformer
        config:
          add:
            headers:
              - X-Request-Start:$(ngx.now())

      - name: correlation-id
        config:
          header_name: X-Correlation-ID
          generator: uuid
          echo_downstream: true

      - name: prometheus
        config:
          per_consumer: true

      - name: request-size-limiting
        config:
          allowed_payload_size: 10
          size_unit: megabytes

  - name: connector-gateway
    url: http://connector-gateway.internal:8080
    connect_timeout: 10000
    write_timeout: 120000
    read_timeout: 120000
    retries: 2
    routes:
      - name: connector-execution-route
        paths:
          - /v1/connectors
        methods:
          - POST
        strip_path: false
```

### 2.3 Rate Limiting Plugin Configuration

```yaml
plugins:
  - name: rate-limiting-advanced
    service: integration-api
    config:
      # Tier-based rate limiting
      limit:
        - second: 5
          minute: 100
          hour: 2000
          day: 25000
      identifier: consumer
      window_type: sliding
      sync_rate: 1
      strategy: redis
      redis:
        host: redis-cluster.internal
        port: 6379
        database: 1
        cluster_addresses:
          - redis-1.internal:6379
          - redis-2.internal:6379
          - redis-3.internal:6379
      hide_client_headers: false

      # Custom header for tier override
      header_name: X-Rate-Limit-Tier
```

### 2.4 Consumer Configuration

```yaml
consumers:
  - username: tenant_{tenant_id}
    custom_id: "{tenant_id}"
    tags:
      - tier:professional
    plugins:
      - name: rate-limiting
        config:
          minute: 500
          hour: 10000
          day: 100000

  - username: api_client_{client_id}
    custom_id: "{client_id}"
    tags:
      - tier:standard
      - tenant:{tenant_id}
```

### 2.5 Gateway Synchronization

```python
# Pseudo-code for Kong synchronization
class KongSynchronizer:
    async def sync_api_client(self, client: ApiClient):
        """Sync API client to Kong consumer"""
        consumer = {
            "username": f"client_{client.id}",
            "custom_id": str(client.oauth_client_id),
            "tags": [
                f"tenant:{client.tenant_id}",
                f"tier:{client.access_tier}",
                f"type:{client.client_type}"
            ]
        }

        await self.kong_admin.create_or_update_consumer(consumer)

        # Sync rate limits
        rate_limit_config = self.get_rate_limit_config(client.rate_limit_tier)
        await self.kong_admin.configure_plugin(
            consumer_id=consumer["username"],
            plugin="rate-limiting",
            config=rate_limit_config
        )

    async def sync_api_key(self, key: ApiKey):
        """Sync API key to Kong"""
        await self.kong_admin.create_key(
            consumer=f"client_{key.api_client_id}",
            key=key.key_hash,  # Kong validates hash
            tags=[f"env:{key.environment}"]
        )
```

---

## 3. Partner API Consumption

### 3.1 Consumption Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        Connector Gateway Service                          │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                  │
│  │   Request   │    │    Auth     │    │   Request   │                  │
│  │  Validator  │───▶│   Handler   │───▶│ Transformer │                  │
│  └─────────────┘    └─────────────┘    └──────┬──────┘                  │
│                                                │                          │
│  ┌─────────────┐    ┌─────────────┐    ┌──────▼──────┐                  │
│  │  Response   │◀───│   Circuit   │◀───│    HTTP     │                  │
│  │ Transformer │    │   Breaker   │    │   Client    │                  │
│  └─────────────┘    └─────────────┘    └─────────────┘                  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │      External Partner APIs     │
                    ├───────────────────────────────┤
                    │ • Credit Bureaus (Equifax,    │
                    │   Experian, TransUnion)       │
                    │ • Identity Verification       │
                    │ • Document Services           │
                    │ • E-Signature Providers       │
                    │ • Pricing Engines             │
                    └───────────────────────────────┘
```

### 3.2 HTTP Client Configuration

```yaml
# HTTP Client settings per connector type
http_client_config:
  credit_bureau:
    connection_timeout_ms: 10000
    read_timeout_ms: 60000
    max_connections: 50
    max_connections_per_route: 10
    keep_alive_timeout_ms: 30000
    retry:
      max_attempts: 3
      initial_delay_ms: 1000
      max_delay_ms: 10000
      multiplier: 2.0
      retryable_status_codes: [429, 500, 502, 503, 504]
    circuit_breaker:
      enabled: true
      failure_threshold: 5
      success_threshold: 3
      timeout_ms: 60000

  identity_verification:
    connection_timeout_ms: 5000
    read_timeout_ms: 30000
    max_connections: 100
    circuit_breaker:
      enabled: true
      failure_threshold: 10

  document_service:
    connection_timeout_ms: 10000
    read_timeout_ms: 120000  # Large file uploads
    max_connections: 30
    max_request_size_mb: 50
```

### 3.3 Authentication Handlers

```python
# Authentication handler implementations
class AuthHandlerFactory:
    handlers = {
        'api_key': ApiKeyAuthHandler,
        'basic': BasicAuthHandler,
        'bearer': BearerTokenHandler,
        'oauth2_client_credentials': OAuth2ClientCredentialsHandler,
        'oauth2_authorization_code': OAuth2AuthCodeHandler,
        'mtls': MutualTLSHandler,
        'custom': CustomAuthHandler
    }

class OAuth2ClientCredentialsHandler:
    async def authenticate(self, config: ConnectorConfig) -> dict:
        """Handle OAuth2 client credentials flow"""
        # Check token cache
        cached_token = await self.token_cache.get(config.id)
        if cached_token and not cached_token.is_expired():
            return {"Authorization": f"Bearer {cached_token.access_token}"}

        # Request new token
        token_response = await self.http_client.post(
            url=config.auth_config['token_url'],
            data={
                'grant_type': 'client_credentials',
                'client_id': config.credentials['client_id'],
                'client_secret': await self.decrypt(config.credentials_encrypted),
                'scope': config.auth_config.get('scope', '')
            }
        )

        # Cache token
        await self.token_cache.set(
            key=config.id,
            token=token_response['access_token'],
            expires_in=token_response['expires_in'] - 60  # Buffer
        )

        return {"Authorization": f"Bearer {token_response['access_token']}"}
```

### 3.4 Request/Response Transformation

```python
class RequestTransformer:
    async def transform(
        self,
        request: ConnectorRequest,
        mapping: ConnectorMapping
    ) -> dict:
        """Transform LOS request to partner API format"""
        transformed = {}

        for field_mapping in mapping.field_mappings:
            source_value = self.extract_value(
                request.data,
                field_mapping['source_path']
            )

            if field_mapping.get('transform'):
                source_value = await self.apply_transform(
                    source_value,
                    field_mapping['transform']
                )

            self.set_value(
                transformed,
                field_mapping['target_path'],
                source_value
            )

        # Apply computed fields
        for computed in mapping.computed_fields:
            value = await self.evaluate_expression(
                computed['expression'],
                request.data
            )
            self.set_value(transformed, computed['target_path'], value)

        return transformed

class ResponseTransformer:
    async def transform(
        self,
        response: dict,
        mapping: ConnectorMapping
    ) -> dict:
        """Transform partner API response to LOS format"""
        # Similar to request transformation but in reverse direction
        pass
```

### 3.5 Error Handling

```python
class ConnectorErrorHandler:
    # Standard error mapping
    error_mapping = {
        'connection_refused': ConnectorConnectionError,
        'connection_timeout': ConnectorTimeoutError,
        'read_timeout': ConnectorTimeoutError,
        'ssl_error': ConnectorSSLError,
        'dns_failure': ConnectorDNSError,
        'rate_limited': ConnectorRateLimitError,
        '4xx': ConnectorClientError,
        '5xx': ConnectorServerError
    }

    async def handle_error(
        self,
        error: Exception,
        connector: Connector,
        execution: ConnectorExecution
    ) -> ConnectorError:
        """Handle and classify connector errors"""
        error_type = self.classify_error(error)

        # Log error
        await self.log_error(execution.id, error_type, str(error))

        # Update metrics
        await self.metrics.increment(
            'connector_errors',
            tags={
                'connector': connector.slug,
                'error_type': error_type.value
            }
        )

        # Check circuit breaker
        if error_type in [
            ConnectorErrorType.CONNECTION_REFUSED,
            ConnectorErrorType.SERVER_ERROR
        ]:
            await self.circuit_breaker.record_failure(connector.id)

        return ConnectorError(
            type=error_type,
            message=self.get_user_message(error_type),
            details=self.get_error_details(error),
            retryable=error_type.is_retryable()
        )
```

---

## 4. AI/LLM Integration for Connector Generation

### 4.1 AI Service Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                     AI Connector Generator                        │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐          │
│  │   Source    │    │   Content   │    │   Schema    │          │
│  │   Parser    │───▶│   Analyzer  │───▶│  Generator  │          │
│  └─────────────┘    └─────────────┘    └──────┬──────┘          │
│                                                │                  │
│  ┌─────────────┐    ┌─────────────┐    ┌──────▼──────┐          │
│  │   Output    │◀───│   Mapping   │◀───│   Endpoint  │          │
│  │  Generator  │    │  Generator  │    │   Extractor │          │
│  └─────────────┘    └─────────────┘    └─────────────┘          │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │    LLM Provider      │
                │  (Claude/GPT-4)      │
                └──────────────────────┘
```

### 4.2 LLM Provider Configuration

```yaml
ai_providers:
  anthropic:
    enabled: true
    models:
      - claude-3-opus-20240229
      - claude-3-sonnet-20240229
    api_base: https://api.anthropic.com/v1
    default_model: claude-3-opus-20240229
    max_tokens: 100000
    rate_limit:
      requests_per_minute: 60
      tokens_per_minute: 100000

  openai:
    enabled: true
    models:
      - gpt-4-turbo-preview
      - gpt-4
    api_base: https://api.openai.com/v1
    default_model: gpt-4-turbo-preview
    max_tokens: 128000
    rate_limit:
      requests_per_minute: 500
      tokens_per_minute: 150000

  # Fallback configuration
  fallback_order:
    - anthropic
    - openai
```

### 4.3 Generation Prompts

```python
class ConnectorGenerationPrompts:
    ANALYZE_API_DOCS = """
    Analyze the following API documentation and extract:
    1. Base URL
    2. Authentication method and configuration
    3. Available endpoints with methods, paths, and descriptions
    4. Request/response schemas
    5. Error codes and messages
    6. Rate limits if documented

    API Documentation:
    {documentation}

    Output as structured JSON.
    """

    GENERATE_ENDPOINT_SCHEMA = """
    Based on the API endpoint information below, generate:
    1. Request JSON schema
    2. Response JSON schema
    3. Error response schema
    4. Required headers
    5. Path parameters
    6. Query parameters

    Endpoint: {method} {path}
    Description: {description}
    Sample Request: {sample_request}
    Sample Response: {sample_response}

    Output as OpenAPI 3.0 compatible schemas.
    """

    GENERATE_FIELD_MAPPINGS = """
    Create field mappings between the LOS schema and the external API schema.

    LOS Schema (source):
    {los_schema}

    External API Schema (target):
    {api_schema}

    For each mapping provide:
    1. Source path (LOS field)
    2. Target path (API field)
    3. Any required transformation
    4. Confidence score (0-1)

    Consider:
    - Field name similarity
    - Data type compatibility
    - Common field patterns in lending
    - Required vs optional fields
    """
```

### 4.4 Generation Pipeline

```python
class AIConnectorGenerator:
    async def generate(self, request: GenerationRequest) -> GenerationResult:
        """Main generation pipeline"""
        try:
            # Stage 1: Parse sources
            await self.update_status(request.id, 'analyzing', 0)
            sources = await self.parse_sources(request)

            # Stage 2: Analyze content
            await self.update_status(request.id, 'analyzing', 15)
            analysis = await self.analyze_api_content(sources)

            # Stage 3: Generate schemas
            await self.update_status(request.id, 'generating', 30)
            schemas = await self.generate_schemas(analysis)

            # Stage 4: Generate endpoints
            await self.update_status(request.id, 'generating', 50)
            endpoints = await self.generate_endpoints(analysis, schemas)

            # Stage 5: Generate mappings
            await self.update_status(request.id, 'generating', 70)
            mappings = await self.generate_mappings(analysis, schemas)

            # Stage 6: Configure auth
            await self.update_status(request.id, 'generating', 85)
            auth_config = await self.generate_auth_config(analysis)

            # Stage 7: Validate
            await self.update_status(request.id, 'validating', 90)
            validation = await self.validate_generated(
                schemas, endpoints, mappings, auth_config
            )

            # Complete
            await self.update_status(request.id, 'completed', 100)

            return GenerationResult(
                connector_config=self.build_connector_config(
                    analysis, schemas, endpoints, mappings, auth_config
                ),
                validation_results=validation,
                confidence_scores=self.calculate_confidence(
                    analysis, schemas, mappings
                )
            )

        except Exception as e:
            await self.update_status(request.id, 'failed', error=str(e))
            raise

    async def analyze_api_content(self, sources: ParsedSources) -> APIAnalysis:
        """Use LLM to analyze API documentation"""
        prompt = self.prompts.ANALYZE_API_DOCS.format(
            documentation=sources.combined_content[:50000]  # Truncate if needed
        )

        response = await self.llm_client.complete(
            model=self.config.default_model,
            messages=[
                {"role": "system", "content": self.system_prompt},
                {"role": "user", "content": prompt}
            ],
            max_tokens=10000,
            temperature=0.1  # Low temperature for consistency
        )

        return APIAnalysis.parse(response.content)
```

### 4.5 Token Usage Tracking

```python
class TokenUsageTracker:
    async def track_usage(
        self,
        tenant_id: str,
        generation_id: str,
        model: str,
        input_tokens: int,
        output_tokens: int
    ):
        """Track LLM token usage"""
        # Calculate cost
        cost = self.calculate_cost(model, input_tokens, output_tokens)

        # Update generation record
        await self.db.update(
            'ai_generated_connectors',
            id=generation_id,
            ai_tokens_used=input_tokens + output_tokens,
            ai_cost_usd=cost
        )

        # Update tenant usage
        await self.db.increment(
            'tenant_ai_usage',
            tenant_id=tenant_id,
            tokens_used=input_tokens + output_tokens,
            cost_usd=cost
        )

        # Check quota
        usage = await self.get_tenant_usage(tenant_id)
        if usage.tokens_used >= usage.monthly_limit * 0.8:
            await self.send_quota_warning(tenant_id)

    def calculate_cost(
        self,
        model: str,
        input_tokens: int,
        output_tokens: int
    ) -> Decimal:
        """Calculate cost based on model pricing"""
        pricing = {
            'claude-3-opus': {'input': 0.015, 'output': 0.075},
            'claude-3-sonnet': {'input': 0.003, 'output': 0.015},
            'gpt-4-turbo': {'input': 0.01, 'output': 0.03},
        }

        rates = pricing.get(model, pricing['gpt-4-turbo'])
        return (
            Decimal(input_tokens) / 1000 * Decimal(rates['input']) +
            Decimal(output_tokens) / 1000 * Decimal(rates['output'])
        )
```

---

## 5. Events Published

### 5.1 Event Categories

The Integration Framework publishes events across several categories for consumption by other modules and external systems.

### 5.2 API Client Events

| Event Type | Description | Payload |
|------------|-------------|---------|
| `integration.client.registered` | New API client registered | client_id, tenant_id, client_type |
| `integration.client.approved` | Client approved for production | client_id, approved_by, access_tier |
| `integration.client.suspended` | Client suspended | client_id, reason, suspended_by |
| `integration.client.reactivated` | Client reactivated | client_id, reactivated_by |
| `integration.client.deleted` | Client deleted | client_id, deleted_by, reason |

```json
{
  "event_type": "integration.client.registered",
  "event_version": "v1",
  "event_id": "evt_123456",
  "timestamp": "2024-01-15T10:30:00Z",
  "tenant_id": "tenant-uuid",
  "data": {
    "client_id": "client-uuid",
    "client_name": "Partner Integration",
    "client_type": "partner",
    "access_tier": "standard",
    "contact_email": "partner@example.com",
    "created_by": "user-uuid"
  }
}
```

### 5.3 API Key Events

| Event Type | Description | Payload |
|------------|-------------|---------|
| `integration.key.created` | API key created | key_id, client_id, environment |
| `integration.key.rotated` | API key rotated | key_id, old_prefix, new_prefix |
| `integration.key.revoked` | API key revoked | key_id, reason, revoked_by |
| `integration.key.expired` | API key expired | key_id, expired_at |
| `integration.key.used` | API key used (batch, every 5 min) | key_id, usage_count, endpoints |

```json
{
  "event_type": "integration.key.rotated",
  "event_version": "v1",
  "event_id": "evt_234567",
  "timestamp": "2024-01-15T12:00:00Z",
  "tenant_id": "tenant-uuid",
  "data": {
    "key_id": "key-uuid",
    "client_id": "client-uuid",
    "old_key_prefix": "los_p7k8m2n3",
    "new_key_prefix": "los_p9n0k1m2",
    "grace_period_hours": 24,
    "old_key_expires_at": "2024-01-16T12:00:00Z",
    "rotated_by": "user-uuid"
  }
}
```

### 5.4 Webhook Events

| Event Type | Description | Payload |
|------------|-------------|---------|
| `integration.webhook.created` | Webhook subscription created | subscription_id, events |
| `integration.webhook.updated` | Webhook subscription updated | subscription_id, changes |
| `integration.webhook.deleted` | Webhook subscription deleted | subscription_id |
| `integration.webhook.delivered` | Webhook delivered successfully | delivery_id, event_type |
| `integration.webhook.failed` | Webhook delivery failed | delivery_id, error, will_retry |
| `integration.webhook.circuit_opened` | Circuit breaker opened | subscription_id, failures |
| `integration.webhook.circuit_closed` | Circuit breaker closed | subscription_id |

```json
{
  "event_type": "integration.webhook.failed",
  "event_version": "v1",
  "event_id": "evt_345678",
  "timestamp": "2024-01-15T10:30:15Z",
  "tenant_id": "tenant-uuid",
  "data": {
    "delivery_id": "delivery-uuid",
    "subscription_id": "subscription-uuid",
    "event_id": "original-event-uuid",
    "event_type": "loan.status.changed",
    "attempt_number": 3,
    "error_type": "timeout",
    "error_message": "Connection timed out after 30 seconds",
    "response_status_code": null,
    "will_retry": true,
    "next_retry_at": "2024-01-15T10:35:00Z",
    "max_retries": 5
  }
}
```

### 5.5 Connector Events

| Event Type | Description | Payload |
|------------|-------------|---------|
| `integration.connector.installed` | Connector installed for tenant | config_id, connector_id |
| `integration.connector.configured` | Connector configuration updated | config_id, changes |
| `integration.connector.activated` | Connector activated | config_id |
| `integration.connector.deactivated` | Connector deactivated | config_id, reason |
| `integration.connector.executed` | Connector execution completed | execution_id, status, duration |
| `integration.connector.health_changed` | Connector health status changed | config_id, old_status, new_status |

```json
{
  "event_type": "integration.connector.executed",
  "event_version": "v1",
  "event_id": "evt_456789",
  "timestamp": "2024-01-15T10:30:00Z",
  "tenant_id": "tenant-uuid",
  "data": {
    "execution_id": "execution-uuid",
    "config_id": "config-uuid",
    "connector_id": "connector-uuid",
    "connector_name": "Equifax Credit Check",
    "operation": "pull_credit_report",
    "status": "succeeded",
    "duration_ms": 1500,
    "resource_type": "borrower",
    "resource_id": "borrower-uuid",
    "records_processed": 1,
    "cost_usd": 0.50,
    "triggered_by": "workflow"
  }
}
```

### 5.6 AI Generation Events

| Event Type | Description | Payload |
|------------|-------------|---------|
| `integration.ai.generation_started` | AI generation started | generation_id, sources |
| `integration.ai.generation_completed` | AI generation completed | generation_id, confidence |
| `integration.ai.generation_failed` | AI generation failed | generation_id, error |
| `integration.ai.review_required` | Generated connector needs review | generation_id, reason |
| `integration.ai.connector_approved` | Generated connector approved | generation_id, connector_id |
| `integration.ai.connector_rejected` | Generated connector rejected | generation_id, reason |

```json
{
  "event_type": "integration.ai.generation_completed",
  "event_version": "v1",
  "event_id": "evt_567890",
  "timestamp": "2024-01-15T12:02:30Z",
  "tenant_id": "tenant-uuid",
  "data": {
    "generation_id": "generation-uuid",
    "connector_name": "Custom Partner API",
    "provider_name": "Partner Corp",
    "status": "completed",
    "duration_ms": 150000,
    "ai_model": "claude-3-opus",
    "tokens_used": 15000,
    "cost_usd": 0.75,
    "overall_confidence": 0.89,
    "endpoints_generated": 15,
    "mappings_generated": 45,
    "validation_results": {
      "passed": 12,
      "warnings": 3,
      "errors": 0
    },
    "review_status": "pending_review"
  }
}
```

### 5.7 Sandbox Events

| Event Type | Description | Payload |
|------------|-------------|---------|
| `integration.sandbox.created` | Sandbox environment created | sandbox_id, data_mode |
| `integration.sandbox.activated` | Sandbox activated | sandbox_id |
| `integration.sandbox.reset` | Sandbox data reset | sandbox_id, reset_type |
| `integration.sandbox.expiring` | Sandbox expiring soon | sandbox_id, expires_at |
| `integration.sandbox.expired` | Sandbox expired | sandbox_id |
| `integration.sandbox.deleted` | Sandbox deleted | sandbox_id |

### 5.8 Rate Limit Events

| Event Type | Description | Payload |
|------------|-------------|---------|
| `integration.ratelimit.exceeded` | Rate limit exceeded | client_id, limit_type, retry_after |
| `integration.ratelimit.warning` | Approaching rate limit | client_id, usage_percent |
| `integration.ratelimit.reset` | Rate limit reset | client_id, new_quota |

```json
{
  "event_type": "integration.ratelimit.exceeded",
  "event_version": "v1",
  "event_id": "evt_678901",
  "timestamp": "2024-01-15T10:30:00Z",
  "tenant_id": "tenant-uuid",
  "data": {
    "client_id": "client-uuid",
    "key_id": "key-uuid",
    "limit_type": "requests_per_minute",
    "limit_value": 100,
    "current_usage": 101,
    "retry_after_seconds": 45,
    "endpoint": "/v1/loans/applications",
    "client_ip": "192.168.1.100"
  }
}
```

### 5.9 Event Delivery Configuration

```yaml
event_delivery:
  # Internal event bus (Kafka/SQS)
  internal:
    enabled: true
    topics:
      - integration.client.*
      - integration.key.*
      - integration.webhook.*
      - integration.connector.*
      - integration.ai.*
      - integration.sandbox.*
      - integration.ratelimit.*
    retention_days: 7

  # Webhook delivery
  webhook:
    enabled: true
    filter_by_subscription: true
    batch_size: 100
    batch_interval_ms: 1000

  # Analytics pipeline
  analytics:
    enabled: true
    topics:
      - integration.connector.executed
      - integration.webhook.delivered
      - integration.webhook.failed
      - integration.ratelimit.exceeded
    destination: analytics-pipeline
```

---

## 6. Integration Diagram

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                           Integration Framework                                  │
├────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│   ┌──────────────┐                                      ┌──────────────────┐   │
│   │   Partner    │                                      │    Internal      │   │
│   │   Systems    │◀─────────────────────────────────────│    Modules       │   │
│   └──────┬───────┘            Webhooks                  └────────┬─────────┘   │
│          │                                                        │             │
│          │ API Calls                                   Event Bus │             │
│          ▼                                                        ▼             │
│   ┌──────────────┐         ┌──────────────┐         ┌──────────────────┐      │
│   │    Kong      │         │   Webhook    │         │    Event         │      │
│   │   Gateway    │────────▶│   Processor  │────────▶│   Publisher      │      │
│   └──────┬───────┘         └──────────────┘         └──────────────────┘      │
│          │                                                                      │
│          ▼                                                                      │
│   ┌──────────────┐         ┌──────────────┐         ┌──────────────────┐      │
│   │ Integration  │         │  Connector   │         │    AI/LLM        │      │
│   │     API      │◀───────▶│   Gateway    │◀───────▶│   Generator      │      │
│   └──────────────┘         └──────┬───────┘         └────────┬─────────┘      │
│          │                        │                           │                │
│          │                        ▼                           ▼                │
│          │                 ┌──────────────┐         ┌──────────────────┐      │
│          │                 │   Partner    │         │  Claude/GPT-4    │      │
│          │                 │    APIs      │         │     APIs         │      │
│          │                 └──────────────┘         └──────────────────┘      │
│          │                                                                      │
│          ▼                                                                      │
│   ┌──────────────────────────────────────────────────────────────────┐        │
│   │                         PostgreSQL                                 │        │
│   │   (API Clients, Keys, Webhooks, Connectors, Executions, Audit)   │        │
│   └──────────────────────────────────────────────────────────────────┘        │
│                                                                                  │
└────────────────────────────────────────────────────────────────────────────────┘
```
