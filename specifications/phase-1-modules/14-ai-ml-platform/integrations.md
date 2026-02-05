# Module 14: AI/ML Platform - Integration Specification

## Overview

This document defines all external and internal integrations for the AI/ML Platform module. The platform integrates with cloud AI services, vector databases, model management tools, document storage, and internal LOS modules to deliver comprehensive AI capabilities.

---

## 1. Cloud AI Provider Integrations

### 1.1 AWS Bedrock Integration

AWS Bedrock provides access to foundation models for text generation, embeddings, and conversational AI.

#### Configuration

```yaml
aws_bedrock:
  enabled: true
  region: us-east-1
  fallback_region: us-west-2

  authentication:
    method: iam_role
    role_arn: arn:aws:iam::123456789012:role/los-bedrock-access
    external_id: ${BEDROCK_EXTERNAL_ID}

  models:
    text_generation:
      primary: anthropic.claude-3-sonnet-20240229-v1:0
      fallback: anthropic.claude-3-haiku-20240307-v1:0
      max_tokens: 4096
      temperature: 0.3

    embeddings:
      model: amazon.titan-embed-text-v1
      dimensions: 1536

    chat:
      model: anthropic.claude-3-sonnet-20240229-v1:0
      max_tokens: 2048
      temperature: 0.7

  provisioned_throughput:
    enabled: true
    model_units: 4
    arn: arn:aws:bedrock:us-east-1:123456789012:provisioned-model-throughput/abc123

  guardrails:
    enabled: true
    guardrail_id: abc123def456
    version: "1"
```

#### API Integration

```typescript
// AWS Bedrock Service Interface
interface BedrockService {
  // Text generation
  generateText(request: TextGenerationRequest): Promise<TextGenerationResponse>;

  // Embeddings
  createEmbedding(request: EmbeddingRequest): Promise<EmbeddingResponse>;

  // Conversational
  converseStream(request: ConverseRequest): AsyncIterator<ConverseStreamResponse>;
}

interface TextGenerationRequest {
  modelId: string;
  prompt: string;
  systemPrompt?: string;
  maxTokens?: number;
  temperature?: number;
  topP?: number;
  stopSequences?: string[];
  guardrailConfig?: GuardrailConfig;
}

interface TextGenerationResponse {
  content: string;
  stopReason: string;
  usage: {
    inputTokens: number;
    outputTokens: number;
  };
  metrics: {
    latencyMs: number;
  };
}

interface EmbeddingRequest {
  modelId: string;
  inputText: string;
  dimensions?: number;
  normalize?: boolean;
}

interface EmbeddingResponse {
  embedding: number[];
  inputTextTokenCount: number;
}
```

#### Use Cases

| Use Case | Model | Configuration |
|----------|-------|---------------|
| Chatbot responses | Claude 3 Sonnet | temperature: 0.7, max_tokens: 2048 |
| RAG answer generation | Claude 3 Sonnet | temperature: 0.3, max_tokens: 1024 |
| Document summarization | Claude 3 Haiku | temperature: 0.2, max_tokens: 512 |
| Text embeddings | Titan Embed | dimensions: 1536 |

### 1.2 OpenAI Integration

OpenAI provides additional model options and embeddings capabilities.

#### Configuration

```yaml
openai:
  enabled: true
  api_version: "2024-01"

  authentication:
    api_key: ${OPENAI_API_KEY}
    organization_id: ${OPENAI_ORG_ID}

  endpoints:
    chat: https://api.openai.com/v1/chat/completions
    embeddings: https://api.openai.com/v1/embeddings
    completions: https://api.openai.com/v1/completions

  models:
    chat:
      primary: gpt-4-turbo-preview
      fallback: gpt-3.5-turbo

    embeddings:
      model: text-embedding-3-large
      dimensions: 3072

  rate_limits:
    requests_per_minute: 500
    tokens_per_minute: 150000

  retry_config:
    max_retries: 3
    initial_delay_ms: 1000
    exponential_backoff: true
```

#### API Integration

```typescript
interface OpenAIService {
  // Chat completions
  createChatCompletion(request: ChatCompletionRequest): Promise<ChatCompletionResponse>;

  // Embeddings
  createEmbeddings(request: EmbeddingsRequest): Promise<EmbeddingsResponse>;

  // Function calling
  createFunctionCall(request: FunctionCallRequest): Promise<FunctionCallResponse>;
}

interface ChatCompletionRequest {
  model: string;
  messages: ChatMessage[];
  functions?: FunctionDefinition[];
  temperature?: number;
  maxTokens?: number;
  responseFormat?: { type: 'json_object' | 'text' };
}

interface EmbeddingsRequest {
  model: string;
  input: string | string[];
  dimensions?: number;
  encodingFormat?: 'float' | 'base64';
}
```

### 1.3 Anthropic Direct Integration

Direct Anthropic API integration for Claude models.

#### Configuration

```yaml
anthropic:
  enabled: true
  api_version: "2024-01-01"

  authentication:
    api_key: ${ANTHROPIC_API_KEY}

  endpoints:
    messages: https://api.anthropic.com/v1/messages

  models:
    primary: claude-3-opus-20240229
    standard: claude-3-sonnet-20240229
    fast: claude-3-haiku-20240307

  defaults:
    max_tokens: 4096
    temperature: 0.5

  rate_limits:
    requests_per_minute: 60
    tokens_per_minute: 100000
```

### 1.4 Provider Failover Strategy

```yaml
failover_strategy:
  enabled: true

  priority_order:
    text_generation:
      - provider: aws_bedrock
        model: anthropic.claude-3-sonnet
      - provider: anthropic
        model: claude-3-sonnet-20240229
      - provider: openai
        model: gpt-4-turbo-preview

    embeddings:
      - provider: openai
        model: text-embedding-3-large
      - provider: aws_bedrock
        model: amazon.titan-embed-text-v1

  failover_triggers:
    - error_rate > 0.05
    - latency_p95 > 5000ms
    - rate_limit_exceeded
    - service_unavailable

  circuit_breaker:
    failure_threshold: 5
    recovery_timeout_seconds: 60
```

---

## 2. Vector Database Integrations

### 2.1 Pinecone Integration

Primary vector database for production RAG workloads.

#### Configuration

```yaml
pinecone:
  enabled: true

  authentication:
    api_key: ${PINECONE_API_KEY}
    environment: us-east-1-aws

  indexes:
    knowledge_base:
      name: los-knowledge-base
      dimension: 1536
      metric: cosine
      pods: 2
      replicas: 2
      pod_type: p2.x1

    document_embeddings:
      name: los-documents
      dimension: 1536
      metric: cosine
      pods: 1
      replicas: 1
      pod_type: p1.x1

  namespaces:
    - guidelines
    - policies
    - faqs
    - product_guides

  query_defaults:
    top_k: 10
    include_metadata: true
    include_values: false
```

#### API Integration

```typescript
interface PineconeService {
  // Index operations
  upsert(request: UpsertRequest): Promise<UpsertResponse>;
  query(request: QueryRequest): Promise<QueryResponse>;
  delete(request: DeleteRequest): Promise<void>;
  fetch(request: FetchRequest): Promise<FetchResponse>;

  // Index management
  describeIndex(): Promise<IndexStats>;
  listIndexes(): Promise<string[]>;
}

interface UpsertRequest {
  indexName: string;
  namespace?: string;
  vectors: Vector[];
}

interface Vector {
  id: string;
  values: number[];
  metadata?: Record<string, any>;
  sparseValues?: SparseValues;
}

interface QueryRequest {
  indexName: string;
  namespace?: string;
  vector?: number[];
  id?: string;
  topK: number;
  filter?: MetadataFilter;
  includeMetadata?: boolean;
  includeValues?: boolean;
}

interface QueryResponse {
  matches: QueryMatch[];
  namespace: string;
}

interface QueryMatch {
  id: string;
  score: number;
  values?: number[];
  metadata?: Record<string, any>;
}
```

### 2.2 pgvector Integration

PostgreSQL-based vector storage for hybrid queries and lower-volume workloads.

#### Configuration

```yaml
pgvector:
  enabled: true

  connection:
    host: ${PGVECTOR_HOST}
    port: 5432
    database: los_vectors
    username: ${PGVECTOR_USER}
    password: ${PGVECTOR_PASSWORD}
    ssl_mode: require

  settings:
    vector_dimension: 1536
    index_type: ivfflat  # or hnsw
    ivfflat_lists: 100
    hnsw_m: 16
    hnsw_ef_construction: 64

  tables:
    embeddings:
      table_name: embedding_vectors
      id_column: id
      vector_column: embedding
      metadata_columns:
        - source_type
        - source_id
        - created_at
```

#### SQL Functions

```sql
-- Similarity search function
CREATE OR REPLACE FUNCTION search_similar_vectors(
    query_embedding vector(1536),
    match_threshold float DEFAULT 0.7,
    match_count int DEFAULT 10,
    filter_source_type text DEFAULT NULL
)
RETURNS TABLE (
    id uuid,
    source_type varchar,
    source_id uuid,
    similarity float
)
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN QUERY
    SELECT
        ev.id,
        e.source_type,
        e.source_id,
        1 - (ev.embedding <=> query_embedding) AS similarity
    FROM embedding_vectors ev
    JOIN embeddings e ON ev.embedding_id = e.embedding_id
    WHERE (filter_source_type IS NULL OR e.source_type = filter_source_type)
    AND (1 - (ev.embedding <=> query_embedding)) > match_threshold
    ORDER BY ev.embedding <=> query_embedding
    LIMIT match_count;
END;
$$;
```

### 2.3 Vector Store Abstraction

```typescript
interface VectorStoreService {
  // Store operations
  upsert(vectors: VectorRecord[]): Promise<void>;
  query(request: VectorQueryRequest): Promise<VectorQueryResult[]>;
  delete(ids: string[]): Promise<void>;

  // Hybrid search
  hybridSearch(request: HybridSearchRequest): Promise<HybridSearchResult[]>;
}

interface VectorRecord {
  id: string;
  embedding: number[];
  metadata: Record<string, any>;
  content?: string;  // For hybrid search
}

interface VectorQueryRequest {
  embedding: number[];
  topK: number;
  filter?: MetadataFilter;
  namespace?: string;
  minScore?: number;
}

interface HybridSearchRequest {
  embedding: number[];
  textQuery: string;
  topK: number;
  filter?: MetadataFilter;
  vectorWeight?: number;  // 0-1, weight for vector vs text search
}
```

---

## 3. Document Storage Integration

### 3.1 AWS S3 Integration

Primary document storage for all document AI operations.

#### Configuration

```yaml
s3:
  enabled: true
  region: us-east-1

  buckets:
    documents:
      name: los-documents-${env}
      purpose: application_documents
      lifecycle:
        transition_to_ia_days: 90
        transition_to_glacier_days: 365
        expiration_days: 2555  # 7 years

    ml_artifacts:
      name: los-ml-artifacts-${env}
      purpose: model_artifacts
      versioning: enabled

    training_data:
      name: los-training-data-${env}
      purpose: ml_training_datasets
      encryption: aws:kms

  security:
    encryption: aws:kms
    kms_key_arn: arn:aws:kms:us-east-1:123456789012:key/abc-123
    block_public_access: true
    ssl_required: true

  access:
    role_arn: arn:aws:iam::123456789012:role/los-s3-access
```

#### API Integration

```typescript
interface S3DocumentService {
  // Document operations
  getDocument(key: string, bucket?: string): Promise<DocumentStream>;
  putDocument(key: string, content: Buffer, metadata?: S3Metadata): Promise<PutResult>;
  deleteDocument(key: string): Promise<void>;

  // Pre-signed URLs
  getPresignedUrl(key: string, expiresIn?: number): Promise<string>;
  getPresignedUploadUrl(key: string, contentType: string): Promise<PresignedPost>;

  // Batch operations
  listDocuments(prefix: string): Promise<S3Object[]>;
  copyDocument(sourceKey: string, destKey: string): Promise<void>;
}

interface S3Metadata {
  documentId: string;
  applicationId: string;
  documentType?: string;
  contentType: string;
  checksum?: string;
}
```

### 3.2 Document Processing Pipeline

```yaml
document_processing:
  ingestion:
    source: s3_event_notification
    trigger_events:
      - s3:ObjectCreated:*

    queue:
      type: sqs
      name: document-processing-queue
      visibility_timeout: 300
      max_receive_count: 3
      dead_letter_queue: document-processing-dlq

  processing_steps:
    - name: download
      timeout_seconds: 60

    - name: ocr
      service: aws_textract
      timeout_seconds: 300
      async: true

    - name: classify
      service: document_classifier
      timeout_seconds: 30

    - name: extract
      service: document_extractor
      timeout_seconds: 60

    - name: validate
      service: extraction_validator
      timeout_seconds: 10

    - name: store_results
      service: database
      timeout_seconds: 10
```

---

## 4. Model Management Integrations

### 4.1 MLflow Integration

Model experiment tracking and registry.

#### Configuration

```yaml
mlflow:
  enabled: true

  tracking:
    uri: https://mlflow.los-internal.com
    authentication:
      type: oauth2
      token_endpoint: ${MLFLOW_TOKEN_ENDPOINT}

  artifact_store:
    type: s3
    bucket: los-ml-artifacts
    prefix: mlflow

  registry:
    enabled: true
    model_stages:
      - None
      - Staging
      - Production
      - Archived

  autolog:
    enabled: true
    frameworks:
      - sklearn
      - xgboost
      - pytorch
      - tensorflow
```

#### API Integration

```typescript
interface MLflowService {
  // Experiment tracking
  createExperiment(name: string, tags?: Record<string, string>): Promise<string>;
  logRun(experimentId: string, run: RunData): Promise<string>;
  logMetrics(runId: string, metrics: Record<string, number>): Promise<void>;
  logParams(runId: string, params: Record<string, any>): Promise<void>;
  logArtifact(runId: string, localPath: string, artifactPath?: string): Promise<void>;

  // Model registry
  registerModel(name: string, runId: string, artifactPath: string): Promise<ModelVersion>;
  transitionModelStage(name: string, version: number, stage: ModelStage): Promise<void>;
  getLatestVersions(name: string, stages?: ModelStage[]): Promise<ModelVersion[]>;

  // Model loading
  loadModel(modelUri: string): Promise<any>;
}

interface RunData {
  metrics: Record<string, number>;
  params: Record<string, any>;
  tags: Record<string, string>;
  artifacts: Artifact[];
}

type ModelStage = 'None' | 'Staging' | 'Production' | 'Archived';
```

### 4.2 AWS SageMaker Integration

Model training, hosting, and inference.

#### Configuration

```yaml
sagemaker:
  enabled: true
  region: us-east-1

  execution_role: arn:aws:iam::123456789012:role/sagemaker-execution

  training:
    default_instance_type: ml.m5.xlarge
    max_runtime_seconds: 86400
    output_path: s3://los-ml-artifacts/sagemaker/output

  endpoints:
    document_classifier:
      endpoint_name: document-classifier-prod
      instance_type: ml.m5.xlarge
      instance_count: 2
      auto_scaling:
        min_capacity: 2
        max_capacity: 10

    underwriting_model:
      endpoint_name: underwriting-model-prod
      instance_type: ml.m5.2xlarge
      instance_count: 3
      auto_scaling:
        min_capacity: 3
        max_capacity: 15

  monitoring:
    enable_model_monitor: true
    enable_data_capture: true
    sampling_percentage: 10
```

#### API Integration

```typescript
interface SageMakerService {
  // Training
  createTrainingJob(config: TrainingJobConfig): Promise<TrainingJobResult>;
  describeTrainingJob(jobName: string): Promise<TrainingJobStatus>;

  // Model management
  createModel(config: ModelConfig): Promise<string>;
  createEndpointConfig(config: EndpointConfigParams): Promise<string>;
  createEndpoint(name: string, configName: string): Promise<string>;
  updateEndpoint(name: string, configName: string): Promise<string>;

  // Inference
  invokeEndpoint(request: InvokeEndpointRequest): Promise<InvokeEndpointResponse>;
  invokeEndpointAsync(request: InvokeEndpointAsyncRequest): Promise<string>;

  // Monitoring
  createMonitoringSchedule(config: MonitoringConfig): Promise<void>;
}

interface InvokeEndpointRequest {
  endpointName: string;
  body: string | Buffer;
  contentType: string;
  accept?: string;
  targetModel?: string;
  inferenceId?: string;
}
```

### 4.3 AWS Textract Integration

Document OCR and form extraction.

#### Configuration

```yaml
textract:
  enabled: true
  region: us-east-1

  features:
    - FORMS
    - TABLES
    - QUERIES
    - SIGNATURES

  async_processing:
    sns_topic_arn: arn:aws:sns:us-east-1:123456789012:textract-notifications
    role_arn: arn:aws:iam::123456789012:role/textract-sns-role

  output:
    s3_bucket: los-textract-output
    s3_prefix: results/

  queries:
    income_documents:
      - "What is the gross income?"
      - "What is the employer name?"
      - "What is the pay period?"

    tax_documents:
      - "What is the adjusted gross income?"
      - "What is the filing status?"
      - "What is the tax year?"
```

#### API Integration

```typescript
interface TextractService {
  // Synchronous analysis
  analyzeDocument(request: AnalyzeDocumentRequest): Promise<AnalyzeDocumentResponse>;

  // Asynchronous analysis
  startDocumentAnalysis(request: StartDocumentAnalysisRequest): Promise<string>;
  getDocumentAnalysis(jobId: string): Promise<DocumentAnalysisResult>;

  // Specialized extraction
  analyzeExpense(document: DocumentLocation): Promise<ExpenseAnalysisResult>;
  analyzeId(document: DocumentLocation): Promise<IdAnalysisResult>;
}

interface AnalyzeDocumentRequest {
  document: DocumentLocation;
  featureTypes: FeatureType[];
  queries?: Query[];
}

interface DocumentLocation {
  s3Object?: {
    bucket: string;
    name: string;
    version?: string;
  };
  bytes?: Buffer;
}

type FeatureType = 'FORMS' | 'TABLES' | 'QUERIES' | 'SIGNATURES';
```

---

## 5. Internal Module Integrations

### 5.1 Events Published

The AI/ML Platform publishes the following domain events to the event bus.

```yaml
events_published:
  document_events:
    - event: document.classification.completed
      payload:
        classification_id: uuid
        document_id: uuid
        application_id: uuid
        classification: string
        confidence: number
        requires_review: boolean

    - event: document.extraction.completed
      payload:
        extraction_id: uuid
        document_id: uuid
        application_id: uuid
        document_type: string
        extracted_data: object
        completeness: number

    - event: document.extraction.review_required
      payload:
        extraction_id: uuid
        document_id: uuid
        review_reasons: array

  underwriting_events:
    - event: underwriting.recommendation.created
      payload:
        recommendation_id: uuid
        application_id: uuid
        recommendation: string
        confidence: number
        risk_score: number
        requires_review: boolean

    - event: underwriting.recommendation.reviewed
      payload:
        recommendation_id: uuid
        human_decision: string
        override: boolean

  fraud_events:
    - event: fraud.signal.detected
      payload:
        signal_id: uuid
        application_id: uuid
        signal_type: string
        severity: string
        risk_score: number

    - event: fraud.case.created
      payload:
        case_id: uuid
        application_id: uuid
        case_type: string
        priority: string
        signal_count: number

    - event: fraud.case.resolved
      payload:
        case_id: uuid
        resolution: string
        fraud_confirmed: boolean

  model_events:
    - event: model.deployed
      payload:
        model_id: uuid
        version_id: uuid
        deployment_id: uuid
        environment: string

    - event: model.drift.detected
      payload:
        model_id: uuid
        version_id: uuid
        drift_type: string
        drift_severity: string

    - event: model.performance.degraded
      payload:
        model_id: uuid
        metric: string
        threshold: number
        actual_value: number
```

### 5.2 Events Consumed

The AI/ML Platform consumes the following events from other modules.

```yaml
events_consumed:
  application_events:
    - event: application.submitted
      handler: triggerInitialFraudCheck
      actions:
        - Run fraud detection check
        - Create fraud signals if detected

    - event: application.documents.uploaded
      handler: processDocuments
      actions:
        - Queue documents for classification
        - Queue for extraction after classification

  document_events:
    - event: document.uploaded
      handler: classifyDocument
      actions:
        - Run document classification
        - Queue for extraction if applicable

  loan_events:
    - event: loan.ready_for_underwriting
      handler: generateRecommendation
      actions:
        - Gather all application data
        - Generate underwriting recommendation

    - event: loan.decision.made
      handler: recordOutcome
      actions:
        - Record feedback for model training
        - Update model performance metrics

  feedback_events:
    - event: feedback.submitted
      handler: processFeedback
      actions:
        - Validate feedback
        - Update prediction records
        - Queue for model retraining consideration
```

### 5.3 Module Integration Points

```yaml
module_integrations:
  document_management_module:
    integration_type: bidirectional
    operations:
      outbound:
        - Get document content for classification
        - Get document metadata
        - Update document with classification
      inbound:
        - Receive document upload notifications
        - Receive document metadata updates

  application_module:
    integration_type: bidirectional
    operations:
      outbound:
        - Get application data for underwriting
        - Get borrower information
        - Update application with recommendations
      inbound:
        - Receive application status changes
        - Receive data updates

  underwriting_module:
    integration_type: bidirectional
    operations:
      outbound:
        - Provide underwriting recommendations
        - Provide fraud signals
        - Provide document extraction data
      inbound:
        - Receive underwriting decisions
        - Receive condition clearances
        - Receive feedback on recommendations

  fraud_module:
    integration_type: outbound
    operations:
      outbound:
        - Provide fraud signals
        - Create fraud cases
        - Update signal dispositions

  notification_module:
    integration_type: outbound
    operations:
      outbound:
        - Trigger alerts for fraud signals
        - Trigger notifications for reviews needed
        - Trigger model performance alerts

  audit_module:
    integration_type: outbound
    operations:
      outbound:
        - Log all AI decisions
        - Log prediction audit trails
        - Log model access and changes
```

---

## 6. Message Queue Integration

### 6.1 Apache Kafka Configuration

```yaml
kafka:
  enabled: true

  bootstrap_servers:
    - kafka-1.los-internal.com:9092
    - kafka-2.los-internal.com:9092
    - kafka-3.los-internal.com:9092

  security:
    protocol: SASL_SSL
    sasl_mechanism: SCRAM-SHA-512
    ssl_ca_location: /etc/kafka/ca.crt

  topics:
    ai_predictions:
      name: ai.predictions
      partitions: 12
      replication_factor: 3
      retention_ms: 604800000  # 7 days

    ai_feedback:
      name: ai.feedback
      partitions: 6
      replication_factor: 3
      retention_ms: 2592000000  # 30 days

    document_processing:
      name: ai.document.processing
      partitions: 12
      replication_factor: 3
      retention_ms: 86400000  # 1 day

    model_events:
      name: ai.model.events
      partitions: 3
      replication_factor: 3
      retention_ms: 2592000000  # 30 days

  consumer_groups:
    document_processor:
      group_id: ai-document-processor
      auto_offset_reset: earliest
      max_poll_records: 100

    prediction_logger:
      group_id: ai-prediction-logger
      auto_offset_reset: latest
      max_poll_records: 500
```

### 6.2 AWS SQS Configuration

```yaml
sqs:
  enabled: true
  region: us-east-1

  queues:
    document_classification:
      name: ai-document-classification
      visibility_timeout: 300
      message_retention_days: 7
      dead_letter_queue:
        name: ai-document-classification-dlq
        max_receive_count: 3

    document_extraction:
      name: ai-document-extraction
      visibility_timeout: 600
      message_retention_days: 7

    fraud_check:
      name: ai-fraud-check
      visibility_timeout: 180
      message_retention_days: 7

    embedding_generation:
      name: ai-embedding-generation
      visibility_timeout: 300
      message_retention_days: 3
```

---

## 7. Monitoring & Observability Integration

### 7.1 Datadog Integration

```yaml
datadog:
  enabled: true

  api_key: ${DATADOG_API_KEY}
  app_key: ${DATADOG_APP_KEY}

  tags:
    - service:ai-ml-platform
    - env:${ENV}

  metrics:
    prefix: los.ai
    custom_metrics:
      - name: prediction.latency
        type: histogram
        tags: [model_id, version_id, environment]

      - name: prediction.confidence
        type: histogram
        tags: [model_id, model_category]

      - name: drift.score
        type: gauge
        tags: [model_id, drift_type]

  apm:
    enabled: true
    sample_rate: 0.1
    analytics_enabled: true

  logs:
    enabled: true
    source: ai-ml-platform
    service: ai-ml-platform
```

### 7.2 AWS CloudWatch Integration

```yaml
cloudwatch:
  enabled: true
  region: us-east-1

  log_groups:
    predictions:
      name: /los/ai/predictions
      retention_days: 90

    model_metrics:
      name: /los/ai/model-metrics
      retention_days: 365

    audit:
      name: /los/ai/audit
      retention_days: 2555  # 7 years

  metrics:
    namespace: LOS/AI

  alarms:
    model_latency_high:
      metric: PredictionLatency
      threshold: 5000
      period: 300
      evaluation_periods: 3

    error_rate_high:
      metric: PredictionErrors
      threshold: 5
      period: 300
      evaluation_periods: 2

  dashboards:
    - name: AI-ML-Platform-Overview
      widgets:
        - type: metric
          properties:
            metrics:
              - [LOS/AI, PredictionCount, ModelCategory, *]
              - [LOS/AI, PredictionLatency, ModelCategory, *]
```

### 7.3 Prometheus Integration

```yaml
prometheus:
  enabled: true

  scrape_config:
    scrape_interval: 15s
    scrape_timeout: 10s

  metrics_path: /metrics

  labels:
    service: ai-ml-platform
    environment: ${ENV}

  custom_metrics:
    - name: ai_prediction_total
      type: counter
      help: Total number of predictions
      labels: [model_id, model_category, status]

    - name: ai_prediction_latency_seconds
      type: histogram
      help: Prediction latency in seconds
      buckets: [0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]
      labels: [model_id, model_category]

    - name: ai_model_confidence
      type: histogram
      help: Model confidence scores
      buckets: [0.5, 0.6, 0.7, 0.8, 0.9, 0.95, 0.99]
      labels: [model_id, model_category]
```

---

## 8. Security Integrations

### 8.1 AWS Secrets Manager

```yaml
secrets_manager:
  enabled: true
  region: us-east-1

  secrets:
    - name: los/ai/api-keys
      keys:
        - openai_api_key
        - anthropic_api_key
        - pinecone_api_key

    - name: los/ai/database
      keys:
        - pgvector_password
        - redis_password

  rotation:
    enabled: true
    rotation_lambda_arn: arn:aws:lambda:us-east-1:123456789012:function:secret-rotation
    rotation_days: 30
```

### 8.2 AWS KMS Integration

```yaml
kms:
  enabled: true
  region: us-east-1

  keys:
    model_encryption:
      key_id: arn:aws:kms:us-east-1:123456789012:key/model-key-id
      purpose: encrypt_model_artifacts

    data_encryption:
      key_id: arn:aws:kms:us-east-1:123456789012:key/data-key-id
      purpose: encrypt_training_data

    pii_encryption:
      key_id: arn:aws:kms:us-east-1:123456789012:key/pii-key-id
      purpose: encrypt_pii_in_predictions
```

### 8.3 Identity Provider Integration

```yaml
identity_provider:
  type: oauth2
  provider: okta

  configuration:
    issuer: https://los.okta.com/oauth2/default
    authorization_endpoint: https://los.okta.com/oauth2/default/v1/authorize
    token_endpoint: https://los.okta.com/oauth2/default/v1/token
    userinfo_endpoint: https://los.okta.com/oauth2/default/v1/userinfo
    jwks_uri: https://los.okta.com/oauth2/default/v1/keys

  scopes:
    - openid
    - profile
    - ai:read
    - ai:write
    - ai:admin

  role_mapping:
    data_scientist:
      scopes: [ai:read, ai:write]
      permissions:
        - model:create
        - model:read
        - model:update
        - prediction:read

    ml_engineer:
      scopes: [ai:read, ai:write, ai:admin]
      permissions:
        - model:*
        - deployment:*
        - prediction:*

    compliance_reviewer:
      scopes: [ai:read]
      permissions:
        - model:read
        - prediction:read
        - audit:read
```

---

## 9. Integration Error Handling

### 9.1 Retry Strategies

```yaml
retry_strategies:
  default:
    max_retries: 3
    initial_delay_ms: 1000
    max_delay_ms: 30000
    exponential_backoff: true
    jitter: true

  cloud_providers:
    max_retries: 5
    initial_delay_ms: 500
    max_delay_ms: 60000
    retryable_errors:
      - RATE_LIMIT_EXCEEDED
      - SERVICE_UNAVAILABLE
      - TIMEOUT
      - INTERNAL_ERROR

  database:
    max_retries: 3
    initial_delay_ms: 100
    max_delay_ms: 5000
    retryable_errors:
      - CONNECTION_ERROR
      - DEADLOCK
      - TIMEOUT
```

### 9.2 Circuit Breaker Configuration

```yaml
circuit_breaker:
  default:
    failure_threshold: 5
    success_threshold: 3
    timeout_seconds: 60
    half_open_requests: 3

  integrations:
    aws_bedrock:
      failure_threshold: 10
      timeout_seconds: 120

    openai:
      failure_threshold: 5
      timeout_seconds: 60

    pinecone:
      failure_threshold: 5
      timeout_seconds: 30

    sagemaker:
      failure_threshold: 3
      timeout_seconds: 180
```

---

## 10. Integration Testing

### 10.1 Integration Test Configuration

```yaml
integration_tests:
  aws_bedrock:
    test_model: anthropic.claude-3-haiku-20240307-v1:0
    test_prompt: "Hello, respond with 'OK' only."
    expected_response_contains: "OK"

  openai:
    test_model: gpt-3.5-turbo
    test_prompt: "Hello, respond with 'OK' only."
    expected_response_contains: "OK"

  pinecone:
    test_namespace: _integration_test
    test_vector_count: 10

  sagemaker:
    test_endpoint: integration-test-endpoint
    health_check_payload: '{"test": true}'

  kafka:
    test_topic: _integration_test
    test_message_count: 5
```

### 10.2 Health Check Endpoints

```yaml
health_checks:
  endpoints:
    /health:
      description: Overall service health
      includes:
        - database
        - cache
        - message_queue

    /health/integrations:
      description: External integration health
      includes:
        - aws_bedrock
        - openai
        - pinecone
        - sagemaker
        - s3

    /health/models:
      description: Model endpoint health
      includes:
        - all_active_deployments
```
