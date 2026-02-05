# Module 14: AI/ML Platform - Data Model Specification

## Overview

This document defines the complete data model for the AI/ML Platform module, which serves as the core intelligence layer of the Loan Origination System. The platform encompasses Document AI capabilities (classification, OCR, extraction), underwriting recommendation engine, fraud detection, conversational AI (chatbot/virtual assistant), RAG-based knowledge retrieval, and comprehensive model lifecycle management.

## Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                              AI/ML PLATFORM DATA MODEL                                       │
└─────────────────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────┐       ┌──────────────────┐       ┌────────────────────┐
│   ml_models     │───────│  model_versions  │───────│ model_deployments  │
│                 │  1:M  │                  │  1:M  │                    │
└────────┬────────┘       └────────┬─────────┘       └────────────────────┘
         │                         │
         │ 1:M                     │ 1:M
         ▼                         ▼
┌─────────────────┐       ┌──────────────────┐
│model_predictions│───────│  model_feedback  │
│                 │  1:M  │                  │
└─────────────────┘       └──────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                              DOCUMENT AI ENTITIES                                            │
└─────────────────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────┐       ┌────────────────────┐       ┌──────────────────┐
│document_classifications│────│ document_extractions│───────│ extraction_fields │
│                     │  1:M  │                    │  1:M  │                  │
└─────────────────────┘       └────────────────────┘       └──────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                              UNDERWRITING AI ENTITIES                                        │
└─────────────────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────┐       ┌────────────────────┐       ┌──────────────────┐
│  uw_recommendations │───────│uw_recommendation   │───────│uw_recommendation │
│                     │  1:M  │    _factors        │       │   _conditions    │
└─────────────────────┘       └────────────────────┘       └──────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                              FRAUD DETECTION ENTITIES                                        │
└─────────────────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────┐       ┌──────────────────┐       ┌────────────────────┐
│  fraud_signals  │───────│   fraud_cases    │───────│fraud_case_signals  │
│                 │  M:M  │                  │  1:M  │                    │
└─────────────────┘       └────────┬─────────┘       └────────────────────┘
                                   │
                                   │ 1:M
                                   ▼
                          ┌──────────────────┐
                          │fraud_case_actions│
                          └──────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                              CHATBOT/CONVERSATIONAL AI ENTITIES                              │
└─────────────────────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────┐       ┌──────────────────┐       ┌──────────────────┐
│chatbot_conversations │───────│ chatbot_messages │───────│chatbot_message   │
│                      │  1:M  │                  │  1:M  │   _attachments   │
└──────────────────────┘       └────────┬─────────┘       └──────────────────┘
                                        │
                                        │ 1:M
                                        ▼
                               ┌──────────────────┐
                               │chatbot_intents   │
                               └──────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                              KNOWLEDGE BASE / RAG ENTITIES                                   │
└─────────────────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────┐       ┌────────────────────┐       ┌──────────────────┐
│knowledge_base_documents │───────│knowledge_base_chunks│───────│   embeddings     │
│                         │  1:M  │                    │  1:1  │                  │
└─────────────────────────┘       └────────────────────┘       └──────────────────┘
```

---

## Table Definitions

### 1. ml_models

Registry of all machine learning models in the system.

```sql
CREATE TABLE ml_models (
    -- Primary Key
    model_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Model Identity
    model_name VARCHAR(100) NOT NULL,
    model_slug VARCHAR(100) NOT NULL UNIQUE,
    model_type VARCHAR(50) NOT NULL,
    model_category VARCHAR(50) NOT NULL,
    description TEXT,

    -- Model Configuration
    framework VARCHAR(50) NOT NULL,
    algorithm VARCHAR(100),
    hyperparameters JSONB,
    input_schema JSONB NOT NULL,
    output_schema JSONB NOT NULL,
    feature_names JSONB,

    -- Model Metadata
    use_case VARCHAR(100) NOT NULL,
    business_owner VARCHAR(255),
    technical_owner VARCHAR(255),
    data_scientist VARCHAR(255),

    -- Training Configuration
    training_dataset_id UUID,
    training_config JSONB,
    retraining_schedule VARCHAR(50),
    last_retrained_at TIMESTAMPTZ,

    -- Performance Thresholds
    min_accuracy_threshold DECIMAL(5,4),
    min_precision_threshold DECIMAL(5,4),
    min_recall_threshold DECIMAL(5,4),
    min_f1_threshold DECIMAL(5,4),
    max_latency_ms INTEGER,
    confidence_threshold DECIMAL(5,4) DEFAULT 0.7000,

    -- Governance
    risk_tier VARCHAR(20) NOT NULL DEFAULT 'medium',
    requires_human_review BOOLEAN DEFAULT false,
    explainability_required BOOLEAN DEFAULT true,
    bias_monitoring_enabled BOOLEAN DEFAULT true,
    compliance_tags JSONB,

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'draft',
    approved_by UUID,
    approved_at TIMESTAMPTZ,
    approval_notes TEXT,

    -- External References
    mlflow_experiment_id VARCHAR(100),
    sagemaker_model_arn VARCHAR(500),
    bedrock_model_id VARCHAR(200),

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    deleted_at TIMESTAMPTZ,
    deleted_by UUID,
    version INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_model_type CHECK (model_type IN (
        'classification', 'regression', 'clustering', 'nlp',
        'computer_vision', 'embedding', 'generative', 'ensemble'
    )),
    CONSTRAINT chk_model_category CHECK (model_category IN (
        'document_classification', 'document_extraction', 'ocr',
        'underwriting', 'fraud_detection', 'chatbot', 'rag',
        'credit_scoring', 'income_verification', 'identity_verification'
    )),
    CONSTRAINT chk_framework CHECK (framework IN (
        'scikit-learn', 'tensorflow', 'pytorch', 'xgboost',
        'lightgbm', 'huggingface', 'openai', 'anthropic',
        'aws_bedrock', 'custom'
    )),
    CONSTRAINT chk_status CHECK (status IN (
        'draft', 'pending_review', 'approved', 'rejected',
        'deprecated', 'archived'
    )),
    CONSTRAINT chk_risk_tier CHECK (risk_tier IN ('low', 'medium', 'high', 'critical'))
);

-- Indexes
CREATE INDEX idx_ml_models_slug ON ml_models(model_slug);
CREATE INDEX idx_ml_models_type ON ml_models(model_type);
CREATE INDEX idx_ml_models_category ON ml_models(model_category);
CREATE INDEX idx_ml_models_use_case ON ml_models(use_case);
CREATE INDEX idx_ml_models_status ON ml_models(status);
CREATE INDEX idx_ml_models_risk_tier ON ml_models(risk_tier);
CREATE INDEX idx_ml_models_created_at ON ml_models(created_at);
CREATE INDEX idx_ml_models_deleted_at ON ml_models(deleted_at) WHERE deleted_at IS NULL;

-- Comments
COMMENT ON TABLE ml_models IS 'Central registry of all machine learning models in the LOS';
COMMENT ON COLUMN ml_models.model_slug IS 'URL-friendly unique identifier for the model';
COMMENT ON COLUMN ml_models.risk_tier IS 'Risk classification affecting approval workflow';
COMMENT ON COLUMN ml_models.confidence_threshold IS 'Minimum confidence for automated decisions';
```

### 2. model_versions

Tracks versions of each model with performance metrics and artifacts.

```sql
CREATE TABLE model_versions (
    -- Primary Key
    version_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    model_id UUID NOT NULL REFERENCES ml_models(model_id),

    -- Version Identity
    version_number VARCHAR(20) NOT NULL,
    version_tag VARCHAR(100),
    semantic_version VARCHAR(20),
    is_latest BOOLEAN DEFAULT false,

    -- Artifact Storage
    artifact_uri VARCHAR(1000) NOT NULL,
    artifact_hash VARCHAR(64) NOT NULL,
    artifact_size_bytes BIGINT,
    model_format VARCHAR(50),
    serialization_format VARCHAR(50),

    -- Training Metadata
    training_started_at TIMESTAMPTZ,
    training_completed_at TIMESTAMPTZ,
    training_duration_seconds INTEGER,
    training_dataset_uri VARCHAR(1000),
    training_dataset_size INTEGER,
    training_parameters JSONB,
    feature_importance JSONB,

    -- Validation Metrics
    validation_dataset_uri VARCHAR(1000),
    validation_dataset_size INTEGER,
    validation_metrics JSONB NOT NULL,
    accuracy DECIMAL(7,6),
    precision_score DECIMAL(7,6),
    recall_score DECIMAL(7,6),
    f1_score DECIMAL(7,6),
    auc_roc DECIMAL(7,6),
    auc_pr DECIMAL(7,6),
    log_loss DECIMAL(10,6),
    mse DECIMAL(15,6),
    rmse DECIMAL(15,6),
    mae DECIMAL(15,6),
    confusion_matrix JSONB,
    classification_report JSONB,

    -- Test Metrics (Holdout Set)
    test_dataset_uri VARCHAR(1000),
    test_dataset_size INTEGER,
    test_metrics JSONB,
    test_accuracy DECIMAL(7,6),
    test_f1_score DECIMAL(7,6),

    -- Performance Benchmarks
    avg_inference_time_ms DECIMAL(10,3),
    p50_inference_time_ms DECIMAL(10,3),
    p95_inference_time_ms DECIMAL(10,3),
    p99_inference_time_ms DECIMAL(10,3),
    max_inference_time_ms DECIMAL(10,3),
    throughput_requests_per_sec DECIMAL(10,2),
    memory_usage_mb DECIMAL(10,2),

    -- Bias Metrics
    bias_report JSONB,
    demographic_parity_ratio DECIMAL(7,6),
    equalized_odds_ratio DECIMAL(7,6),
    disparate_impact_ratio DECIMAL(7,6),
    bias_detected BOOLEAN DEFAULT false,
    bias_mitigation_applied BOOLEAN DEFAULT false,

    -- Drift Detection Baseline
    feature_distributions JSONB,
    prediction_distribution JSONB,
    drift_baseline_set_at TIMESTAMPTZ,

    -- Approval Workflow
    status VARCHAR(30) NOT NULL DEFAULT 'draft',
    review_requested_at TIMESTAMPTZ,
    review_requested_by UUID,
    reviewed_at TIMESTAMPTZ,
    reviewed_by UUID,
    review_decision VARCHAR(20),
    review_notes TEXT,
    approved_for_production BOOLEAN DEFAULT false,
    approved_at TIMESTAMPTZ,
    approved_by UUID,
    approval_notes TEXT,

    -- Rollback Reference
    previous_version_id UUID REFERENCES model_versions(version_id),
    rollback_from_version_id UUID REFERENCES model_versions(version_id),

    -- External References
    mlflow_run_id VARCHAR(100),
    sagemaker_model_package_arn VARCHAR(500),
    experiment_tracking_url VARCHAR(1000),

    -- Release Notes
    release_notes TEXT,
    breaking_changes JSONB,

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    deleted_at TIMESTAMPTZ,
    deleted_by UUID,

    -- Constraints
    CONSTRAINT uk_model_version UNIQUE (model_id, version_number),
    CONSTRAINT chk_version_status CHECK (status IN (
        'draft', 'training', 'training_failed', 'validating',
        'pending_review', 'in_review', 'approved', 'rejected',
        'deploying', 'deployed', 'deprecated', 'archived'
    )),
    CONSTRAINT chk_review_decision CHECK (review_decision IN (
        'approved', 'rejected', 'needs_changes'
    )),
    CONSTRAINT chk_model_format CHECK (model_format IN (
        'pickle', 'joblib', 'onnx', 'tensorflow_savedmodel',
        'pytorch_state_dict', 'huggingface', 'custom'
    ))
);

-- Indexes
CREATE INDEX idx_model_versions_model_id ON model_versions(model_id);
CREATE INDEX idx_model_versions_status ON model_versions(status);
CREATE INDEX idx_model_versions_is_latest ON model_versions(model_id, is_latest) WHERE is_latest = true;
CREATE INDEX idx_model_versions_approved ON model_versions(approved_for_production) WHERE approved_for_production = true;
CREATE INDEX idx_model_versions_created_at ON model_versions(created_at);
CREATE INDEX idx_model_versions_semantic ON model_versions(model_id, semantic_version);

-- Partial unique index for latest version
CREATE UNIQUE INDEX idx_model_versions_single_latest
ON model_versions(model_id)
WHERE is_latest = true AND deleted_at IS NULL;

-- Comments
COMMENT ON TABLE model_versions IS 'Tracks all versions of ML models with metrics and artifacts';
COMMENT ON COLUMN model_versions.artifact_hash IS 'SHA-256 hash of model artifact for integrity verification';
COMMENT ON COLUMN model_versions.bias_report IS 'Comprehensive bias analysis across protected attributes';
```

### 3. model_deployments

Tracks model deployments to various environments.

```sql
CREATE TABLE model_deployments (
    -- Primary Key
    deployment_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    version_id UUID NOT NULL REFERENCES model_versions(version_id),
    model_id UUID NOT NULL REFERENCES ml_models(model_id),

    -- Deployment Identity
    deployment_name VARCHAR(200) NOT NULL,
    environment VARCHAR(30) NOT NULL,
    deployment_type VARCHAR(50) NOT NULL,

    -- Endpoint Configuration
    endpoint_url VARCHAR(1000),
    endpoint_name VARCHAR(200),
    api_key_id UUID,
    authentication_method VARCHAR(50),

    -- Infrastructure
    instance_type VARCHAR(100),
    instance_count INTEGER DEFAULT 1,
    min_instances INTEGER DEFAULT 1,
    max_instances INTEGER DEFAULT 10,
    auto_scaling_enabled BOOLEAN DEFAULT false,
    auto_scaling_config JSONB,

    -- Resource Allocation
    cpu_cores DECIMAL(5,2),
    memory_mb INTEGER,
    gpu_type VARCHAR(50),
    gpu_count INTEGER DEFAULT 0,

    -- Traffic Configuration
    traffic_percentage INTEGER DEFAULT 100,
    shadow_mode BOOLEAN DEFAULT false,
    canary_percentage INTEGER DEFAULT 0,

    -- Performance Settings
    timeout_ms INTEGER DEFAULT 30000,
    max_batch_size INTEGER DEFAULT 1,
    max_concurrent_requests INTEGER DEFAULT 100,

    -- Health & Monitoring
    health_check_path VARCHAR(200),
    health_check_interval_seconds INTEGER DEFAULT 30,
    unhealthy_threshold INTEGER DEFAULT 3,

    -- Status
    status VARCHAR(30) NOT NULL DEFAULT 'pending',
    deployment_started_at TIMESTAMPTZ,
    deployment_completed_at TIMESTAMPTZ,
    last_health_check_at TIMESTAMPTZ,
    health_status VARCHAR(20),

    -- Deployment Metadata
    deployed_by UUID NOT NULL,
    deployment_notes TEXT,
    rollback_deployment_id UUID REFERENCES model_deployments(deployment_id),

    -- Monitoring Configuration
    monitoring_enabled BOOLEAN DEFAULT true,
    alerting_enabled BOOLEAN DEFAULT true,
    alert_config JSONB,
    drift_monitoring_enabled BOOLEAN DEFAULT true,
    drift_threshold DECIMAL(5,4) DEFAULT 0.1000,

    -- Cost Tracking
    estimated_monthly_cost DECIMAL(12,2),
    actual_cost_to_date DECIMAL(12,2),

    -- External References
    sagemaker_endpoint_arn VARCHAR(500),
    bedrock_provisioned_throughput_arn VARCHAR(500),
    cloudwatch_dashboard_url VARCHAR(1000),

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    deleted_at TIMESTAMPTZ,
    deleted_by UUID,

    -- Constraints
    CONSTRAINT chk_environment CHECK (environment IN (
        'development', 'staging', 'uat', 'production', 'dr'
    )),
    CONSTRAINT chk_deployment_type CHECK (deployment_type IN (
        'real_time', 'batch', 'serverless', 'edge', 'embedded'
    )),
    CONSTRAINT chk_deployment_status CHECK (status IN (
        'pending', 'deploying', 'active', 'draining', 'stopped',
        'failed', 'rolling_back', 'rolled_back'
    )),
    CONSTRAINT chk_health_status CHECK (health_status IN (
        'healthy', 'degraded', 'unhealthy', 'unknown'
    )),
    CONSTRAINT chk_traffic_percentage CHECK (traffic_percentage BETWEEN 0 AND 100),
    CONSTRAINT chk_canary_percentage CHECK (canary_percentage BETWEEN 0 AND 100)
);

-- Indexes
CREATE INDEX idx_model_deployments_version_id ON model_deployments(version_id);
CREATE INDEX idx_model_deployments_model_id ON model_deployments(model_id);
CREATE INDEX idx_model_deployments_environment ON model_deployments(environment);
CREATE INDEX idx_model_deployments_status ON model_deployments(status);
CREATE INDEX idx_model_deployments_active ON model_deployments(model_id, environment, status)
    WHERE status = 'active';
CREATE INDEX idx_model_deployments_health ON model_deployments(health_status)
    WHERE status = 'active';

-- Comments
COMMENT ON TABLE model_deployments IS 'Tracks model deployments across environments';
COMMENT ON COLUMN model_deployments.shadow_mode IS 'When true, model receives traffic but responses are not used';
COMMENT ON COLUMN model_deployments.canary_percentage IS 'Percentage of traffic for canary testing';
```

### 4. model_predictions

Logs all predictions made by models for auditing and monitoring.

```sql
CREATE TABLE model_predictions (
    -- Primary Key
    prediction_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    model_id UUID NOT NULL REFERENCES ml_models(model_id),
    version_id UUID NOT NULL REFERENCES model_versions(version_id),
    deployment_id UUID REFERENCES model_deployments(deployment_id),

    -- Request Context
    request_id UUID NOT NULL,
    correlation_id UUID,
    session_id UUID,

    -- Entity References
    application_id UUID,
    loan_id UUID,
    document_id UUID,
    borrower_id UUID,
    entity_type VARCHAR(50),
    entity_id UUID,

    -- Prediction Input
    input_features JSONB NOT NULL,
    input_hash VARCHAR(64),
    input_size_bytes INTEGER,
    preprocessed_features JSONB,

    -- Prediction Output
    prediction_result JSONB NOT NULL,
    predicted_class VARCHAR(100),
    predicted_value DECIMAL(20,6),
    probability_scores JSONB,
    confidence_score DECIMAL(7,6),
    prediction_rank INTEGER,

    -- Multi-class Details
    top_k_predictions JSONB,
    class_probabilities JSONB,

    -- Explainability
    explanation JSONB,
    shap_values JSONB,
    lime_explanation JSONB,
    feature_contributions JSONB,
    attention_weights JSONB,

    -- Decision Support
    recommendation VARCHAR(100),
    recommended_action VARCHAR(200),
    action_taken VARCHAR(200),
    decision_factors JSONB,

    -- Thresholds & Rules
    threshold_applied DECIMAL(7,6),
    threshold_met BOOLEAN,
    rules_triggered JSONB,

    -- Performance Metrics
    inference_time_ms DECIMAL(10,3) NOT NULL,
    preprocessing_time_ms DECIMAL(10,3),
    postprocessing_time_ms DECIMAL(10,3),
    total_latency_ms DECIMAL(10,3),
    queue_time_ms DECIMAL(10,3),

    -- Human Review
    requires_human_review BOOLEAN DEFAULT false,
    human_review_reason VARCHAR(200),
    human_reviewed BOOLEAN DEFAULT false,
    human_reviewed_at TIMESTAMPTZ,
    human_reviewed_by UUID,
    human_decision VARCHAR(100),
    human_override BOOLEAN DEFAULT false,
    human_override_reason TEXT,

    -- Feedback Loop
    feedback_received BOOLEAN DEFAULT false,
    feedback_received_at TIMESTAMPTZ,
    ground_truth_label VARCHAR(100),
    ground_truth_value DECIMAL(20,6),
    prediction_correct BOOLEAN,
    error_magnitude DECIMAL(20,6),

    -- Flags
    is_shadow BOOLEAN DEFAULT false,
    is_canary BOOLEAN DEFAULT false,
    is_replay BOOLEAN DEFAULT false,
    is_batch BOOLEAN DEFAULT false,
    batch_id UUID,

    -- Error Handling
    error_occurred BOOLEAN DEFAULT false,
    error_code VARCHAR(50),
    error_message TEXT,
    fallback_used BOOLEAN DEFAULT false,
    fallback_model_id UUID,

    -- Environment & Source
    environment VARCHAR(30) NOT NULL,
    source_system VARCHAR(100),
    source_channel VARCHAR(50),
    client_ip INET,
    user_agent VARCHAR(500),

    -- Compliance
    pii_detected BOOLEAN DEFAULT false,
    pii_fields JSONB,
    compliant_with_regulations BOOLEAN DEFAULT true,
    compliance_flags JSONB,

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by UUID,

    -- Partitioning Key
    prediction_date DATE NOT NULL DEFAULT CURRENT_DATE
) PARTITION BY RANGE (prediction_date);

-- Create partitions (example for initial setup)
CREATE TABLE model_predictions_2024_q1 PARTITION OF model_predictions
    FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');
CREATE TABLE model_predictions_2024_q2 PARTITION OF model_predictions
    FOR VALUES FROM ('2024-04-01') TO ('2024-07-01');
CREATE TABLE model_predictions_2024_q3 PARTITION OF model_predictions
    FOR VALUES FROM ('2024-07-01') TO ('2024-10-01');
CREATE TABLE model_predictions_2024_q4 PARTITION OF model_predictions
    FOR VALUES FROM ('2024-10-01') TO ('2025-01-01');

-- Indexes (on parent table, will propagate to partitions)
CREATE INDEX idx_model_predictions_model_id ON model_predictions(model_id);
CREATE INDEX idx_model_predictions_version_id ON model_predictions(version_id);
CREATE INDEX idx_model_predictions_request_id ON model_predictions(request_id);
CREATE INDEX idx_model_predictions_application_id ON model_predictions(application_id) WHERE application_id IS NOT NULL;
CREATE INDEX idx_model_predictions_loan_id ON model_predictions(loan_id) WHERE loan_id IS NOT NULL;
CREATE INDEX idx_model_predictions_created_at ON model_predictions(created_at);
CREATE INDEX idx_model_predictions_review_pending ON model_predictions(requires_human_review, human_reviewed)
    WHERE requires_human_review = true AND human_reviewed = false;
CREATE INDEX idx_model_predictions_feedback_pending ON model_predictions(feedback_received, prediction_date)
    WHERE feedback_received = false;
CREATE INDEX idx_model_predictions_confidence ON model_predictions(model_id, confidence_score);
CREATE INDEX idx_model_predictions_correlation ON model_predictions(correlation_id) WHERE correlation_id IS NOT NULL;

-- Comments
COMMENT ON TABLE model_predictions IS 'Comprehensive log of all model predictions for audit and monitoring';
COMMENT ON COLUMN model_predictions.input_hash IS 'SHA-256 hash of input for deduplication and caching';
COMMENT ON COLUMN model_predictions.shap_values IS 'SHAP (SHapley Additive exPlanations) values for interpretability';
```

### 5. model_feedback

Captures human feedback on model predictions for continuous improvement.

```sql
CREATE TABLE model_feedback (
    -- Primary Key
    feedback_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    prediction_id UUID NOT NULL REFERENCES model_predictions(prediction_id),
    model_id UUID NOT NULL REFERENCES ml_models(model_id),
    version_id UUID NOT NULL REFERENCES model_versions(version_id),

    -- Feedback Type
    feedback_type VARCHAR(50) NOT NULL,
    feedback_source VARCHAR(50) NOT NULL,

    -- Ground Truth
    ground_truth_label VARCHAR(200),
    ground_truth_value DECIMAL(20,6),
    ground_truth_data JSONB,

    -- Original Prediction Reference
    original_prediction JSONB NOT NULL,
    original_confidence DECIMAL(7,6),

    -- Feedback Content
    feedback_label VARCHAR(200),
    feedback_value DECIMAL(20,6),
    feedback_data JSONB,

    -- Accuracy Assessment
    prediction_correct BOOLEAN,
    error_type VARCHAR(100),
    error_magnitude DECIMAL(20,6),
    absolute_error DECIMAL(20,6),
    percentage_error DECIMAL(10,4),

    -- Categorical Assessment
    true_positive BOOLEAN,
    true_negative BOOLEAN,
    false_positive BOOLEAN,
    false_negative BOOLEAN,

    -- Qualitative Feedback
    rating INTEGER,
    helpful BOOLEAN,
    relevance_score DECIMAL(5,4),
    quality_score DECIMAL(5,4),

    -- Textual Feedback
    feedback_text TEXT,
    correction_notes TEXT,
    improvement_suggestions TEXT,

    -- Reviewer Information
    reviewer_id UUID,
    reviewer_role VARCHAR(100),
    reviewer_expertise_level VARCHAR(30),
    review_duration_seconds INTEGER,

    -- Context
    feedback_context JSONB,
    application_outcome VARCHAR(100),
    loan_performance VARCHAR(100),

    -- Processing Status
    status VARCHAR(30) NOT NULL DEFAULT 'pending',
    processed_at TIMESTAMPTZ,
    included_in_retraining BOOLEAN DEFAULT false,
    retraining_batch_id UUID,

    -- Quality Control
    feedback_validated BOOLEAN DEFAULT false,
    validated_by UUID,
    validated_at TIMESTAMPTZ,
    validation_notes TEXT,
    flagged_for_review BOOLEAN DEFAULT false,
    flag_reason VARCHAR(200),

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by UUID,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID,

    -- Constraints
    CONSTRAINT chk_feedback_type CHECK (feedback_type IN (
        'ground_truth', 'correction', 'rating', 'quality_assessment',
        'outcome_based', 'expert_review', 'customer_feedback'
    )),
    CONSTRAINT chk_feedback_source CHECK (feedback_source IN (
        'system', 'underwriter', 'processor', 'customer', 'qc_reviewer',
        'automated', 'loan_performance', 'external_data'
    )),
    CONSTRAINT chk_feedback_status CHECK (status IN (
        'pending', 'validated', 'rejected', 'processed', 'archived'
    )),
    CONSTRAINT chk_rating CHECK (rating IS NULL OR rating BETWEEN 1 AND 5),
    CONSTRAINT chk_expertise_level CHECK (reviewer_expertise_level IN (
        'junior', 'intermediate', 'senior', 'expert', 'system'
    ))
);

-- Indexes
CREATE INDEX idx_model_feedback_prediction_id ON model_feedback(prediction_id);
CREATE INDEX idx_model_feedback_model_id ON model_feedback(model_id);
CREATE INDEX idx_model_feedback_version_id ON model_feedback(version_id);
CREATE INDEX idx_model_feedback_type ON model_feedback(feedback_type);
CREATE INDEX idx_model_feedback_status ON model_feedback(status);
CREATE INDEX idx_model_feedback_created_at ON model_feedback(created_at);
CREATE INDEX idx_model_feedback_pending ON model_feedback(model_id, status)
    WHERE status = 'pending';
CREATE INDEX idx_model_feedback_retraining ON model_feedback(included_in_retraining, model_id)
    WHERE included_in_retraining = false AND status = 'validated';

-- Comments
COMMENT ON TABLE model_feedback IS 'Captures feedback on predictions for model improvement';
COMMENT ON COLUMN model_feedback.included_in_retraining IS 'Whether this feedback was used in a model retraining cycle';
```

### 6. document_classifications

Stores document classification results from Document AI.

```sql
CREATE TABLE document_classifications (
    -- Primary Key
    classification_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    document_id UUID NOT NULL,
    prediction_id UUID REFERENCES model_predictions(prediction_id),
    model_id UUID REFERENCES ml_models(model_id),
    version_id UUID REFERENCES model_versions(version_id),

    -- Document Reference
    application_id UUID,
    loan_id UUID,
    storage_location VARCHAR(1000),
    file_name VARCHAR(500),
    file_type VARCHAR(50),
    file_size_bytes BIGINT,

    -- Classification Result
    primary_classification VARCHAR(100) NOT NULL,
    primary_confidence DECIMAL(7,6) NOT NULL,
    secondary_classification VARCHAR(100),
    secondary_confidence DECIMAL(7,6),

    -- Hierarchical Classification
    document_category VARCHAR(100),
    document_subcategory VARCHAR(100),
    document_type VARCHAR(100),
    document_subtype VARCHAR(100),

    -- Multi-label Classification
    all_classifications JSONB,
    classification_hierarchy JSONB,

    -- Confidence Analysis
    confidence_breakdown JSONB,
    meets_confidence_threshold BOOLEAN,
    threshold_used DECIMAL(7,6),

    -- Document Quality
    quality_score DECIMAL(5,4),
    readability_score DECIMAL(5,4),
    completeness_score DECIMAL(5,4),
    quality_issues JSONB,

    -- Page-level Classification
    page_count INTEGER,
    page_classifications JSONB,
    mixed_document BOOLEAN DEFAULT false,

    -- OCR Metadata
    ocr_required BOOLEAN DEFAULT false,
    ocr_performed BOOLEAN DEFAULT false,
    ocr_engine VARCHAR(50),
    ocr_confidence DECIMAL(5,4),
    ocr_language VARCHAR(10),

    -- Human Review
    requires_human_review BOOLEAN DEFAULT false,
    review_reason VARCHAR(200),
    human_reviewed BOOLEAN DEFAULT false,
    human_reviewed_at TIMESTAMPTZ,
    human_reviewed_by UUID,
    human_classification VARCHAR(100),
    human_override BOOLEAN DEFAULT false,
    override_reason TEXT,

    -- Final Classification
    final_classification VARCHAR(100) NOT NULL,
    final_classification_source VARCHAR(30) NOT NULL DEFAULT 'model',

    -- Processing Metadata
    processing_time_ms INTEGER,
    processing_started_at TIMESTAMPTZ,
    processing_completed_at TIMESTAMPTZ,

    -- Status
    status VARCHAR(30) NOT NULL DEFAULT 'completed',
    error_code VARCHAR(50),
    error_message TEXT,

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by UUID,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID,

    -- Constraints
    CONSTRAINT chk_classification_status CHECK (status IN (
        'pending', 'processing', 'completed', 'failed', 'manual_required'
    )),
    CONSTRAINT chk_final_classification_source CHECK (final_classification_source IN (
        'model', 'human', 'rule', 'default'
    ))
);

-- Indexes
CREATE INDEX idx_doc_classifications_document_id ON document_classifications(document_id);
CREATE INDEX idx_doc_classifications_application_id ON document_classifications(application_id)
    WHERE application_id IS NOT NULL;
CREATE INDEX idx_doc_classifications_loan_id ON document_classifications(loan_id)
    WHERE loan_id IS NOT NULL;
CREATE INDEX idx_doc_classifications_classification ON document_classifications(final_classification);
CREATE INDEX idx_doc_classifications_category ON document_classifications(document_category);
CREATE INDEX idx_doc_classifications_pending_review ON document_classifications(requires_human_review, human_reviewed)
    WHERE requires_human_review = true AND human_reviewed = false;
CREATE INDEX idx_doc_classifications_status ON document_classifications(status);
CREATE INDEX idx_doc_classifications_created_at ON document_classifications(created_at);

-- Comments
COMMENT ON TABLE document_classifications IS 'Document classification results from Document AI';
COMMENT ON COLUMN document_classifications.mixed_document IS 'True if document contains multiple document types';
```

### 7. document_extractions

Stores document extraction job metadata.

```sql
CREATE TABLE document_extractions (
    -- Primary Key
    extraction_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    document_id UUID NOT NULL,
    classification_id UUID REFERENCES document_classifications(classification_id),
    prediction_id UUID REFERENCES model_predictions(prediction_id),
    model_id UUID REFERENCES ml_models(model_id),
    version_id UUID REFERENCES model_versions(version_id),

    -- Document Reference
    application_id UUID,
    loan_id UUID,
    borrower_id UUID,
    document_type VARCHAR(100) NOT NULL,

    -- Extraction Template
    extraction_template_id UUID,
    extraction_template_version VARCHAR(20),
    schema_version VARCHAR(20),

    -- Processing Info
    processing_started_at TIMESTAMPTZ,
    processing_completed_at TIMESTAMPTZ,
    processing_time_ms INTEGER,

    -- OCR Results
    ocr_required BOOLEAN DEFAULT false,
    ocr_performed BOOLEAN DEFAULT false,
    ocr_engine VARCHAR(50),
    ocr_version VARCHAR(20),
    ocr_confidence DECIMAL(5,4),
    ocr_text_length INTEGER,
    raw_ocr_output JSONB,

    -- Extraction Summary
    total_fields_expected INTEGER,
    total_fields_extracted INTEGER,
    total_fields_confident INTEGER,
    total_fields_low_confidence INTEGER,
    total_fields_missing INTEGER,
    extraction_completeness DECIMAL(5,4),
    overall_confidence DECIMAL(7,6),

    -- Extracted Data (Structured)
    extracted_data JSONB NOT NULL,
    normalized_data JSONB,

    -- Validation Results
    validation_performed BOOLEAN DEFAULT false,
    validation_passed BOOLEAN,
    validation_errors JSONB,
    validation_warnings JSONB,
    cross_field_validations JSONB,

    -- Human Review
    requires_human_review BOOLEAN DEFAULT false,
    review_reasons JSONB,
    human_reviewed BOOLEAN DEFAULT false,
    human_reviewed_at TIMESTAMPTZ,
    human_reviewed_by UUID,
    human_corrections_count INTEGER DEFAULT 0,
    human_verified_data JSONB,

    -- Final Data
    final_data JSONB NOT NULL,
    final_data_source VARCHAR(30) NOT NULL DEFAULT 'model',

    -- Quality Metrics
    document_quality_score DECIMAL(5,4),
    extraction_quality_score DECIMAL(5,4),

    -- Status
    status VARCHAR(30) NOT NULL DEFAULT 'completed',
    error_code VARCHAR(50),
    error_message TEXT,
    retry_count INTEGER DEFAULT 0,

    -- Integration
    sent_to_los BOOLEAN DEFAULT false,
    sent_to_los_at TIMESTAMPTZ,
    los_field_mapping JSONB,

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by UUID,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID,

    -- Constraints
    CONSTRAINT chk_extraction_status CHECK (status IN (
        'pending', 'processing', 'ocr_in_progress', 'extracting',
        'validating', 'completed', 'failed', 'manual_required'
    )),
    CONSTRAINT chk_final_data_source CHECK (final_data_source IN (
        'model', 'human', 'hybrid', 'rule_based'
    ))
);

-- Indexes
CREATE INDEX idx_doc_extractions_document_id ON document_extractions(document_id);
CREATE INDEX idx_doc_extractions_application_id ON document_extractions(application_id)
    WHERE application_id IS NOT NULL;
CREATE INDEX idx_doc_extractions_loan_id ON document_extractions(loan_id)
    WHERE loan_id IS NOT NULL;
CREATE INDEX idx_doc_extractions_document_type ON document_extractions(document_type);
CREATE INDEX idx_doc_extractions_status ON document_extractions(status);
CREATE INDEX idx_doc_extractions_pending_review ON document_extractions(requires_human_review, human_reviewed)
    WHERE requires_human_review = true AND human_reviewed = false;
CREATE INDEX idx_doc_extractions_created_at ON document_extractions(created_at);
CREATE INDEX idx_doc_extractions_template ON document_extractions(extraction_template_id);

-- Comments
COMMENT ON TABLE document_extractions IS 'Document extraction jobs and results from Document AI';
COMMENT ON COLUMN document_extractions.normalized_data IS 'Extracted data after normalization (dates, currencies, etc.)';
```

### 8. extraction_fields

Stores individual field extraction results for detailed tracking.

```sql
CREATE TABLE extraction_fields (
    -- Primary Key
    field_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    extraction_id UUID NOT NULL REFERENCES document_extractions(extraction_id),
    document_id UUID NOT NULL,

    -- Field Identity
    field_name VARCHAR(200) NOT NULL,
    field_key VARCHAR(200) NOT NULL,
    field_type VARCHAR(50) NOT NULL,
    field_category VARCHAR(100),
    los_field_mapping VARCHAR(200),

    -- Extracted Value
    extracted_value TEXT,
    extracted_value_raw TEXT,
    confidence_score DECIMAL(7,6) NOT NULL,

    -- Normalized Value
    normalized_value TEXT,
    normalization_applied VARCHAR(100),
    normalization_rule VARCHAR(200),

    -- Data Type Specifics
    numeric_value DECIMAL(20,6),
    date_value DATE,
    datetime_value TIMESTAMPTZ,
    boolean_value BOOLEAN,
    json_value JSONB,

    -- Location Information
    page_number INTEGER,
    bounding_box JSONB,
    text_segment TEXT,
    context_before TEXT,
    context_after TEXT,

    -- Extraction Method
    extraction_method VARCHAR(50),
    model_used VARCHAR(100),
    rule_used VARCHAR(200),

    -- Validation
    validation_status VARCHAR(30),
    validation_rules_applied JSONB,
    validation_errors JSONB,
    cross_field_validation JSONB,

    -- Confidence Analysis
    meets_confidence_threshold BOOLEAN,
    threshold_used DECIMAL(7,6),
    confidence_factors JSONB,
    alternative_values JSONB,

    -- Human Review
    requires_review BOOLEAN DEFAULT false,
    review_reason VARCHAR(200),
    human_reviewed BOOLEAN DEFAULT false,
    human_reviewed_at TIMESTAMPTZ,
    human_reviewed_by UUID,
    human_value TEXT,
    human_corrected BOOLEAN DEFAULT false,
    correction_type VARCHAR(50),

    -- Final Value
    final_value TEXT,
    final_value_source VARCHAR(30) NOT NULL DEFAULT 'model',

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_field_type CHECK (field_type IN (
        'string', 'number', 'currency', 'date', 'datetime',
        'boolean', 'phone', 'email', 'ssn', 'ein', 'address',
        'name', 'percentage', 'enum', 'array', 'object'
    )),
    CONSTRAINT chk_extraction_method CHECK (extraction_method IN (
        'ml_model', 'ocr_direct', 'regex', 'rule_based',
        'template_match', 'nlp', 'hybrid'
    )),
    CONSTRAINT chk_validation_status CHECK (validation_status IN (
        'pending', 'passed', 'failed', 'warning', 'skipped'
    )),
    CONSTRAINT chk_final_value_source CHECK (final_value_source IN (
        'model', 'human', 'rule', 'default', 'cross_reference'
    )),
    CONSTRAINT chk_correction_type CHECK (correction_type IN (
        'value_correction', 'format_correction', 'addition',
        'deletion', 'merge', 'split'
    ))
);

-- Indexes
CREATE INDEX idx_extraction_fields_extraction_id ON extraction_fields(extraction_id);
CREATE INDEX idx_extraction_fields_document_id ON extraction_fields(document_id);
CREATE INDEX idx_extraction_fields_field_key ON extraction_fields(field_key);
CREATE INDEX idx_extraction_fields_field_name ON extraction_fields(field_name);
CREATE INDEX idx_extraction_fields_confidence ON extraction_fields(confidence_score);
CREATE INDEX idx_extraction_fields_pending_review ON extraction_fields(requires_review, human_reviewed)
    WHERE requires_review = true AND human_reviewed = false;
CREATE INDEX idx_extraction_fields_corrected ON extraction_fields(human_corrected)
    WHERE human_corrected = true;
CREATE INDEX idx_extraction_fields_los_mapping ON extraction_fields(los_field_mapping)
    WHERE los_field_mapping IS NOT NULL;

-- Composite index for extraction field lookups
CREATE INDEX idx_extraction_fields_lookup ON extraction_fields(extraction_id, field_key, final_value_source);

-- Comments
COMMENT ON TABLE extraction_fields IS 'Individual field extraction results with confidence and validation';
COMMENT ON COLUMN extraction_fields.bounding_box IS 'JSON with x, y, width, height coordinates on document page';
COMMENT ON COLUMN extraction_fields.alternative_values IS 'Other possible values detected with their confidence scores';
```

### 9. uw_recommendations

Stores underwriting recommendations generated by AI.

```sql
CREATE TABLE uw_recommendations (
    -- Primary Key
    recommendation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    application_id UUID NOT NULL,
    loan_id UUID,
    prediction_id UUID REFERENCES model_predictions(prediction_id),
    model_id UUID REFERENCES ml_models(model_id),
    version_id UUID REFERENCES model_versions(version_id),

    -- Request Context
    request_id UUID NOT NULL,
    request_timestamp TIMESTAMPTZ NOT NULL,
    request_source VARCHAR(50),
    request_type VARCHAR(50) NOT NULL,

    -- Loan Context
    loan_product VARCHAR(100),
    loan_purpose VARCHAR(100),
    loan_amount DECIMAL(15,2),
    property_type VARCHAR(50),
    occupancy_type VARCHAR(50),

    -- Borrower Context
    borrower_count INTEGER,
    primary_borrower_id UUID,
    borrower_profile_summary JSONB,

    -- Input Data Summary
    input_data_hash VARCHAR(64),
    credit_data_available BOOLEAN,
    income_data_available BOOLEAN,
    asset_data_available BOOLEAN,
    property_data_available BOOLEAN,
    input_completeness_score DECIMAL(5,4),

    -- Recommendation Result
    recommendation VARCHAR(50) NOT NULL,
    recommendation_code VARCHAR(20),
    confidence_score DECIMAL(7,6) NOT NULL,
    risk_score DECIMAL(7,6),
    risk_tier VARCHAR(20),

    -- Detailed Scores
    credit_risk_score DECIMAL(7,6),
    income_risk_score DECIMAL(7,6),
    collateral_risk_score DECIMAL(7,6),
    fraud_risk_score DECIMAL(7,6),
    compliance_risk_score DECIMAL(7,6),

    -- DTI Analysis
    front_end_dti DECIMAL(7,4),
    back_end_dti DECIMAL(7,4),
    dti_status VARCHAR(30),

    -- LTV Analysis
    ltv DECIMAL(7,4),
    cltv DECIMAL(7,4),
    hcltv DECIMAL(7,4),
    ltv_status VARCHAR(30),

    -- Credit Analysis
    primary_credit_score INTEGER,
    credit_score_model VARCHAR(50),
    credit_analysis JSONB,

    -- Conditions & Stipulations
    recommended_conditions JSONB,
    required_stipulations JSONB,
    suggested_stipulations JSONB,
    condition_count INTEGER DEFAULT 0,

    -- Compensating Factors
    compensating_factors JSONB,
    compensating_factor_count INTEGER DEFAULT 0,

    -- Risk Factors
    risk_factors JSONB,
    risk_factor_count INTEGER DEFAULT 0,

    -- Pricing Adjustments
    suggested_rate_adjustment DECIMAL(7,5),
    llpa_adjustments JSONB,
    pricing_tier VARCHAR(30),

    -- Explanation
    explanation_summary TEXT,
    detailed_explanation JSONB,
    factor_contributions JSONB,
    decision_tree_path JSONB,

    -- Guideline References
    guideline_references JSONB,
    exception_flags JSONB,
    compliance_checks JSONB,

    -- Alternative Scenarios
    alternative_scenarios JSONB,
    what_if_analysis JSONB,

    -- Confidence Analysis
    meets_confidence_threshold BOOLEAN,
    threshold_used DECIMAL(7,6),
    low_confidence_factors JSONB,

    -- Human Review
    requires_human_review BOOLEAN DEFAULT false,
    review_priority VARCHAR(20),
    review_reasons JSONB,
    assigned_underwriter_id UUID,

    -- Underwriter Decision
    human_reviewed BOOLEAN DEFAULT false,
    human_reviewed_at TIMESTAMPTZ,
    human_reviewed_by UUID,
    human_decision VARCHAR(50),
    human_decision_code VARCHAR(20),
    human_override BOOLEAN DEFAULT false,
    override_reason TEXT,
    override_approved_by UUID,

    -- Final Decision
    final_decision VARCHAR(50),
    final_decision_source VARCHAR(30) NOT NULL DEFAULT 'model',
    final_decision_at TIMESTAMPTZ,

    -- Outcome Tracking (for feedback loop)
    loan_funded BOOLEAN,
    loan_funded_at TIMESTAMPTZ,
    first_payment_default BOOLEAN,
    ever_30_dpd BOOLEAN,
    ever_60_dpd BOOLEAN,
    ever_90_dpd BOOLEAN,
    loan_performance_status VARCHAR(50),

    -- Processing Metadata
    processing_time_ms INTEGER,

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by UUID,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID,

    -- Constraints
    CONSTRAINT chk_recommendation CHECK (recommendation IN (
        'approve', 'approve_with_conditions', 'refer',
        'refer_with_caution', 'decline', 'incomplete'
    )),
    CONSTRAINT chk_risk_tier CHECK (risk_tier IN (
        'very_low', 'low', 'moderate', 'elevated', 'high', 'very_high'
    )),
    CONSTRAINT chk_request_type CHECK (request_type IN (
        'initial', 'resubmission', 'condition_clearance',
        'change_of_circumstance', 'appeal', 'manual_request'
    )),
    CONSTRAINT chk_review_priority CHECK (review_priority IN (
        'low', 'normal', 'high', 'urgent', 'critical'
    )),
    CONSTRAINT chk_human_decision CHECK (human_decision IN (
        'approve', 'approve_with_conditions', 'suspend',
        'decline', 'counter_offer', 'return_to_processor'
    )),
    CONSTRAINT chk_final_decision_source CHECK (final_decision_source IN (
        'model', 'human', 'rule', 'hybrid'
    ))
);

-- Indexes
CREATE INDEX idx_uw_recommendations_application_id ON uw_recommendations(application_id);
CREATE INDEX idx_uw_recommendations_loan_id ON uw_recommendations(loan_id) WHERE loan_id IS NOT NULL;
CREATE INDEX idx_uw_recommendations_recommendation ON uw_recommendations(recommendation);
CREATE INDEX idx_uw_recommendations_risk_tier ON uw_recommendations(risk_tier);
CREATE INDEX idx_uw_recommendations_pending_review ON uw_recommendations(requires_human_review, human_reviewed)
    WHERE requires_human_review = true AND human_reviewed = false;
CREATE INDEX idx_uw_recommendations_underwriter ON uw_recommendations(assigned_underwriter_id)
    WHERE assigned_underwriter_id IS NOT NULL;
CREATE INDEX idx_uw_recommendations_created_at ON uw_recommendations(created_at);
CREATE INDEX idx_uw_recommendations_confidence ON uw_recommendations(confidence_score);
CREATE INDEX idx_uw_recommendations_model ON uw_recommendations(model_id, version_id);

-- Comments
COMMENT ON TABLE uw_recommendations IS 'AI-generated underwriting recommendations with full decision context';
COMMENT ON COLUMN uw_recommendations.factor_contributions IS 'SHAP or similar values showing each factor contribution to decision';
```

### 10. uw_recommendation_factors

Detailed factors contributing to underwriting recommendations.

```sql
CREATE TABLE uw_recommendation_factors (
    -- Primary Key
    factor_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    recommendation_id UUID NOT NULL REFERENCES uw_recommendations(recommendation_id),

    -- Factor Identity
    factor_category VARCHAR(50) NOT NULL,
    factor_name VARCHAR(200) NOT NULL,
    factor_code VARCHAR(50),
    factor_type VARCHAR(30) NOT NULL,

    -- Factor Values
    factor_value TEXT,
    factor_value_numeric DECIMAL(20,6),
    factor_threshold TEXT,
    factor_threshold_numeric DECIMAL(20,6),

    -- Impact Assessment
    impact_direction VARCHAR(20) NOT NULL,
    impact_magnitude DECIMAL(7,6),
    contribution_score DECIMAL(10,6),
    weight DECIMAL(7,6),

    -- Status
    within_guidelines BOOLEAN,
    guideline_reference VARCHAR(200),
    exception_required BOOLEAN DEFAULT false,

    -- Details
    description TEXT,
    explanation TEXT,
    data_source VARCHAR(100),

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_factor_category CHECK (factor_category IN (
        'credit', 'income', 'assets', 'collateral', 'debt',
        'employment', 'residency', 'fraud', 'compliance', 'other'
    )),
    CONSTRAINT chk_factor_type CHECK (factor_type IN (
        'risk_factor', 'compensating_factor', 'neutral', 'requirement'
    )),
    CONSTRAINT chk_impact_direction CHECK (impact_direction IN (
        'positive', 'negative', 'neutral'
    ))
);

-- Indexes
CREATE INDEX idx_uw_rec_factors_recommendation_id ON uw_recommendation_factors(recommendation_id);
CREATE INDEX idx_uw_rec_factors_category ON uw_recommendation_factors(factor_category);
CREATE INDEX idx_uw_rec_factors_type ON uw_recommendation_factors(factor_type);
CREATE INDEX idx_uw_rec_factors_impact ON uw_recommendation_factors(impact_direction);

-- Comments
COMMENT ON TABLE uw_recommendation_factors IS 'Individual factors contributing to underwriting recommendations';
```

### 11. fraud_signals

Stores individual fraud detection signals.

```sql
CREATE TABLE fraud_signals (
    -- Primary Key
    signal_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    prediction_id UUID REFERENCES model_predictions(prediction_id),
    model_id UUID REFERENCES ml_models(model_id),
    version_id UUID REFERENCES model_versions(version_id),

    -- Entity Reference
    entity_type VARCHAR(50) NOT NULL,
    entity_id UUID NOT NULL,
    application_id UUID,
    loan_id UUID,
    borrower_id UUID,
    document_id UUID,

    -- Signal Identity
    signal_type VARCHAR(100) NOT NULL,
    signal_code VARCHAR(50) NOT NULL,
    signal_category VARCHAR(50) NOT NULL,
    signal_subcategory VARCHAR(100),

    -- Signal Details
    signal_description TEXT NOT NULL,
    signal_details JSONB,

    -- Risk Assessment
    risk_score DECIMAL(7,6) NOT NULL,
    confidence_score DECIMAL(7,6) NOT NULL,
    severity VARCHAR(20) NOT NULL,
    priority INTEGER,

    -- Detection Context
    detection_method VARCHAR(50) NOT NULL,
    detection_rule VARCHAR(200),
    model_explanation JSONB,

    -- Evidence
    evidence JSONB,
    supporting_data JSONB,
    comparison_data JSONB,
    anomaly_details JSONB,

    -- Thresholds
    threshold_value DECIMAL(10,4),
    actual_value DECIMAL(10,4),
    deviation_percentage DECIMAL(10,4),

    -- Related Signals
    related_signal_ids JSONB,
    pattern_id UUID,

    -- Status
    status VARCHAR(30) NOT NULL DEFAULT 'active',
    disposition VARCHAR(50),
    disposition_reason TEXT,
    disposed_at TIMESTAMPTZ,
    disposed_by UUID,

    -- Escalation
    escalated BOOLEAN DEFAULT false,
    escalated_at TIMESTAMPTZ,
    escalated_to UUID,
    escalation_reason TEXT,

    -- Investigation
    requires_investigation BOOLEAN DEFAULT false,
    investigation_id UUID,

    -- False Positive Tracking
    marked_false_positive BOOLEAN DEFAULT false,
    false_positive_reason TEXT,
    false_positive_marked_by UUID,
    false_positive_marked_at TIMESTAMPTZ,

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by UUID,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID,

    -- Constraints
    CONSTRAINT chk_entity_type CHECK (entity_type IN (
        'application', 'loan', 'borrower', 'document',
        'income', 'asset', 'employment', 'property', 'transaction'
    )),
    CONSTRAINT chk_signal_category CHECK (signal_category IN (
        'identity', 'income', 'employment', 'asset', 'property',
        'document', 'application', 'transaction', 'behavioral',
        'velocity', 'network', 'synthetic_identity'
    )),
    CONSTRAINT chk_severity CHECK (severity IN (
        'low', 'medium', 'high', 'critical'
    )),
    CONSTRAINT chk_detection_method CHECK (detection_method IN (
        'ml_model', 'rule_engine', 'anomaly_detection',
        'velocity_check', 'device_fingerprint', 'network_analysis',
        'document_analysis', 'behavioral_analysis', 'external_data'
    )),
    CONSTRAINT chk_signal_status CHECK (status IN (
        'active', 'under_review', 'confirmed', 'cleared',
        'false_positive', 'archived'
    )),
    CONSTRAINT chk_disposition CHECK (disposition IN (
        'confirmed_fraud', 'suspicious', 'cleared', 'false_positive',
        'inconclusive', 'referred'
    ))
);

-- Indexes
CREATE INDEX idx_fraud_signals_application_id ON fraud_signals(application_id) WHERE application_id IS NOT NULL;
CREATE INDEX idx_fraud_signals_loan_id ON fraud_signals(loan_id) WHERE loan_id IS NOT NULL;
CREATE INDEX idx_fraud_signals_borrower_id ON fraud_signals(borrower_id) WHERE borrower_id IS NOT NULL;
CREATE INDEX idx_fraud_signals_entity ON fraud_signals(entity_type, entity_id);
CREATE INDEX idx_fraud_signals_type ON fraud_signals(signal_type);
CREATE INDEX idx_fraud_signals_category ON fraud_signals(signal_category);
CREATE INDEX idx_fraud_signals_severity ON fraud_signals(severity);
CREATE INDEX idx_fraud_signals_status ON fraud_signals(status);
CREATE INDEX idx_fraud_signals_risk_score ON fraud_signals(risk_score DESC);
CREATE INDEX idx_fraud_signals_created_at ON fraud_signals(created_at);
CREATE INDEX idx_fraud_signals_escalated ON fraud_signals(escalated) WHERE escalated = true;
CREATE INDEX idx_fraud_signals_pattern ON fraud_signals(pattern_id) WHERE pattern_id IS NOT NULL;

-- Comments
COMMENT ON TABLE fraud_signals IS 'Individual fraud detection signals with risk scores and evidence';
COMMENT ON COLUMN fraud_signals.pattern_id IS 'Links signals that are part of the same fraud pattern';
```

### 12. fraud_cases

Manages fraud investigation cases.

```sql
CREATE TABLE fraud_cases (
    -- Primary Key
    case_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Case Identity
    case_number VARCHAR(50) NOT NULL UNIQUE,
    case_type VARCHAR(50) NOT NULL,
    case_category VARCHAR(100) NOT NULL,
    case_title VARCHAR(500) NOT NULL,
    case_description TEXT,

    -- Entity References
    primary_entity_type VARCHAR(50) NOT NULL,
    primary_entity_id UUID NOT NULL,
    application_id UUID,
    loan_id UUID,
    borrower_ids JSONB,
    related_entity_ids JSONB,

    -- Risk Assessment
    overall_risk_score DECIMAL(7,6) NOT NULL,
    aggregated_signal_score DECIMAL(7,6),
    priority VARCHAR(20) NOT NULL,
    severity VARCHAR(20) NOT NULL,

    -- Signal Summary
    total_signals INTEGER DEFAULT 0,
    critical_signals INTEGER DEFAULT 0,
    high_signals INTEGER DEFAULT 0,
    medium_signals INTEGER DEFAULT 0,
    low_signals INTEGER DEFAULT 0,
    signal_categories JSONB,

    -- Estimated Impact
    estimated_loss_amount DECIMAL(15,2),
    loan_amount_at_risk DECIMAL(15,2),

    -- Case Status
    status VARCHAR(30) NOT NULL DEFAULT 'open',
    status_reason VARCHAR(200),
    sub_status VARCHAR(50),

    -- Assignment
    assigned_to UUID,
    assigned_at TIMESTAMPTZ,
    assigned_by UUID,
    team_id UUID,
    escalation_level INTEGER DEFAULT 1,

    -- SLA Tracking
    sla_due_date TIMESTAMPTZ,
    sla_breached BOOLEAN DEFAULT false,
    sla_breach_reason TEXT,

    -- Investigation
    investigation_started_at TIMESTAMPTZ,
    investigation_completed_at TIMESTAMPTZ,
    investigation_summary TEXT,
    evidence_collected JSONB,
    interview_notes TEXT,

    -- Resolution
    resolution VARCHAR(50),
    resolution_date TIMESTAMPTZ,
    resolution_notes TEXT,
    resolved_by UUID,

    -- Outcomes
    fraud_confirmed BOOLEAN,
    fraud_type_confirmed VARCHAR(100),
    actual_loss_amount DECIMAL(15,2),
    recovery_amount DECIMAL(15,2),

    -- Actions Taken
    loan_action_taken VARCHAR(50),
    reported_to_authorities BOOLEAN DEFAULT false,
    authority_report_date TIMESTAMPTZ,
    authority_reference VARCHAR(200),
    sar_filed BOOLEAN DEFAULT false,
    sar_filing_date TIMESTAMPTZ,
    sar_reference VARCHAR(200),

    -- Related Cases
    parent_case_id UUID REFERENCES fraud_cases(case_id),
    related_case_ids JSONB,

    -- External References
    external_case_reference VARCHAR(200),
    law_enforcement_case_number VARCHAR(200),

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    closed_at TIMESTAMPTZ,
    closed_by UUID,

    -- Constraints
    CONSTRAINT chk_case_type CHECK (case_type IN (
        'application_fraud', 'identity_fraud', 'income_fraud',
        'employment_fraud', 'asset_fraud', 'property_fraud',
        'document_fraud', 'collusion', 'first_party', 'third_party',
        'synthetic_identity', 'straw_buyer'
    )),
    CONSTRAINT chk_case_priority CHECK (priority IN (
        'low', 'normal', 'high', 'urgent', 'critical'
    )),
    CONSTRAINT chk_case_severity CHECK (severity IN (
        'low', 'medium', 'high', 'critical'
    )),
    CONSTRAINT chk_case_status CHECK (status IN (
        'open', 'in_progress', 'pending_info', 'escalated',
        'under_review', 'closed', 'reopened'
    )),
    CONSTRAINT chk_resolution CHECK (resolution IN (
        'fraud_confirmed', 'suspicious_not_proven', 'no_fraud',
        'false_positive', 'duplicate', 'referred', 'inconclusive'
    )),
    CONSTRAINT chk_loan_action CHECK (loan_action_taken IN (
        'none', 'declined', 'suspended', 'cancelled', 'recalled',
        'referred_to_collections', 'foreclosure', 'legal_action'
    ))
);

-- Indexes
CREATE INDEX idx_fraud_cases_case_number ON fraud_cases(case_number);
CREATE INDEX idx_fraud_cases_application_id ON fraud_cases(application_id) WHERE application_id IS NOT NULL;
CREATE INDEX idx_fraud_cases_loan_id ON fraud_cases(loan_id) WHERE loan_id IS NOT NULL;
CREATE INDEX idx_fraud_cases_entity ON fraud_cases(primary_entity_type, primary_entity_id);
CREATE INDEX idx_fraud_cases_type ON fraud_cases(case_type);
CREATE INDEX idx_fraud_cases_status ON fraud_cases(status);
CREATE INDEX idx_fraud_cases_priority ON fraud_cases(priority);
CREATE INDEX idx_fraud_cases_severity ON fraud_cases(severity);
CREATE INDEX idx_fraud_cases_assigned_to ON fraud_cases(assigned_to) WHERE assigned_to IS NOT NULL;
CREATE INDEX idx_fraud_cases_sla ON fraud_cases(sla_due_date) WHERE status NOT IN ('closed');
CREATE INDEX idx_fraud_cases_risk_score ON fraud_cases(overall_risk_score DESC);
CREATE INDEX idx_fraud_cases_created_at ON fraud_cases(created_at);
CREATE INDEX idx_fraud_cases_parent ON fraud_cases(parent_case_id) WHERE parent_case_id IS NOT NULL;

-- Comments
COMMENT ON TABLE fraud_cases IS 'Fraud investigation cases aggregating signals and tracking resolution';
COMMENT ON COLUMN fraud_cases.sar_filed IS 'Whether a Suspicious Activity Report was filed';
```

### 13. fraud_case_signals

Links fraud signals to fraud cases.

```sql
CREATE TABLE fraud_case_signals (
    -- Primary Key
    case_signal_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    case_id UUID NOT NULL REFERENCES fraud_cases(case_id),
    signal_id UUID NOT NULL REFERENCES fraud_signals(signal_id),

    -- Signal Context in Case
    signal_relevance VARCHAR(30) NOT NULL DEFAULT 'relevant',
    relevance_notes TEXT,
    signal_weight DECIMAL(5,4) DEFAULT 1.0000,

    -- Investigation Status
    investigated BOOLEAN DEFAULT false,
    investigated_at TIMESTAMPTZ,
    investigated_by UUID,
    investigation_notes TEXT,

    -- Disposition within Case
    disposition VARCHAR(30),
    disposition_notes TEXT,
    disposed_at TIMESTAMPTZ,
    disposed_by UUID,

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by UUID,

    -- Constraints
    CONSTRAINT uk_case_signal UNIQUE (case_id, signal_id),
    CONSTRAINT chk_signal_relevance CHECK (signal_relevance IN (
        'primary', 'supporting', 'relevant', 'circumstantial', 'dismissed'
    )),
    CONSTRAINT chk_signal_disposition CHECK (disposition IN (
        'confirmed', 'suspected', 'cleared', 'inconclusive'
    ))
);

-- Indexes
CREATE INDEX idx_fraud_case_signals_case_id ON fraud_case_signals(case_id);
CREATE INDEX idx_fraud_case_signals_signal_id ON fraud_case_signals(signal_id);
CREATE INDEX idx_fraud_case_signals_relevance ON fraud_case_signals(signal_relevance);

-- Comments
COMMENT ON TABLE fraud_case_signals IS 'Links fraud signals to fraud investigation cases';
```

### 14. fraud_case_actions

Tracks actions taken on fraud cases.

```sql
CREATE TABLE fraud_case_actions (
    -- Primary Key
    action_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    case_id UUID NOT NULL REFERENCES fraud_cases(case_id),

    -- Action Details
    action_type VARCHAR(50) NOT NULL,
    action_code VARCHAR(30),
    action_description TEXT NOT NULL,
    action_details JSONB,

    -- Action Context
    performed_at TIMESTAMPTZ NOT NULL,
    performed_by UUID NOT NULL,
    performed_by_role VARCHAR(100),

    -- Status Change
    previous_status VARCHAR(30),
    new_status VARCHAR(30),

    -- Assignment Change
    previous_assignee UUID,
    new_assignee UUID,

    -- Results
    action_result VARCHAR(50),
    result_notes TEXT,

    -- Attachments
    attachments JSONB,

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_action_type CHECK (action_type IN (
        'created', 'assigned', 'reassigned', 'escalated',
        'status_change', 'note_added', 'evidence_added',
        'investigation_started', 'investigation_completed',
        'resolution', 'sar_filed', 'reported_to_authorities',
        'loan_action', 'closed', 'reopened', 'comment'
    )),
    CONSTRAINT chk_action_result CHECK (action_result IN (
        'successful', 'failed', 'partial', 'pending'
    ))
);

-- Indexes
CREATE INDEX idx_fraud_case_actions_case_id ON fraud_case_actions(case_id);
CREATE INDEX idx_fraud_case_actions_type ON fraud_case_actions(action_type);
CREATE INDEX idx_fraud_case_actions_performed_at ON fraud_case_actions(performed_at);
CREATE INDEX idx_fraud_case_actions_performed_by ON fraud_case_actions(performed_by);

-- Comments
COMMENT ON TABLE fraud_case_actions IS 'Audit trail of actions taken on fraud cases';
```

### 15. chatbot_conversations

Stores chatbot conversation sessions.

```sql
CREATE TABLE chatbot_conversations (
    -- Primary Key
    conversation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Session Identity
    session_id UUID NOT NULL,
    external_session_id VARCHAR(200),

    -- User Context
    user_id UUID,
    user_type VARCHAR(30),
    borrower_id UUID,
    application_id UUID,
    loan_id UUID,

    -- Conversation Context
    channel VARCHAR(50) NOT NULL,
    platform VARCHAR(50),
    locale VARCHAR(10) DEFAULT 'en-US',
    timezone VARCHAR(50),

    -- Bot Configuration
    bot_id VARCHAR(100) NOT NULL,
    bot_version VARCHAR(20),
    persona VARCHAR(50),

    -- Conversation State
    status VARCHAR(30) NOT NULL DEFAULT 'active',
    state JSONB,
    context_variables JSONB,

    -- Conversation Flow
    current_intent VARCHAR(200),
    current_flow VARCHAR(200),
    flow_step VARCHAR(100),

    -- Timing
    started_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    last_activity_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    ended_at TIMESTAMPTZ,
    duration_seconds INTEGER,
    idle_timeout_seconds INTEGER DEFAULT 1800,

    -- Message Counts
    total_messages INTEGER DEFAULT 0,
    user_messages INTEGER DEFAULT 0,
    bot_messages INTEGER DEFAULT 0,

    -- Handoff
    handoff_requested BOOLEAN DEFAULT false,
    handoff_reason VARCHAR(200),
    handed_off_to VARCHAR(100),
    handed_off_at TIMESTAMPTZ,
    handoff_agent_id UUID,

    -- Resolution
    resolved BOOLEAN DEFAULT false,
    resolution_type VARCHAR(50),
    resolution_notes TEXT,

    -- Satisfaction
    satisfaction_rating INTEGER,
    satisfaction_feedback TEXT,
    rating_submitted_at TIMESTAMPTZ,

    -- Analytics
    intents_detected JSONB,
    topics_discussed JSONB,
    sentiment_scores JSONB,
    avg_sentiment DECIMAL(5,4),

    -- Error Tracking
    errors_occurred INTEGER DEFAULT 0,
    last_error_at TIMESTAMPTZ,
    error_types JSONB,

    -- Device & Environment
    device_type VARCHAR(50),
    browser VARCHAR(100),
    os VARCHAR(50),
    ip_address INET,
    user_agent VARCHAR(500),

    -- External References
    crm_conversation_id VARCHAR(200),

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_user_type CHECK (user_type IN (
        'borrower', 'co_borrower', 'loan_officer', 'processor',
        'underwriter', 'broker', 'realtor', 'anonymous'
    )),
    CONSTRAINT chk_channel CHECK (channel IN (
        'web', 'mobile_app', 'sms', 'whatsapp', 'facebook_messenger',
        'slack', 'teams', 'email', 'voice', 'api'
    )),
    CONSTRAINT chk_conversation_status CHECK (status IN (
        'active', 'idle', 'waiting_user', 'waiting_agent',
        'handed_off', 'completed', 'abandoned', 'error'
    )),
    CONSTRAINT chk_resolution_type CHECK (resolution_type IN (
        'self_service', 'faq_answered', 'task_completed',
        'agent_handoff', 'abandoned', 'error', 'timeout'
    )),
    CONSTRAINT chk_satisfaction_rating CHECK (satisfaction_rating IS NULL OR satisfaction_rating BETWEEN 1 AND 5)
);

-- Indexes
CREATE INDEX idx_chatbot_conversations_session_id ON chatbot_conversations(session_id);
CREATE INDEX idx_chatbot_conversations_user_id ON chatbot_conversations(user_id) WHERE user_id IS NOT NULL;
CREATE INDEX idx_chatbot_conversations_borrower_id ON chatbot_conversations(borrower_id) WHERE borrower_id IS NOT NULL;
CREATE INDEX idx_chatbot_conversations_application_id ON chatbot_conversations(application_id) WHERE application_id IS NOT NULL;
CREATE INDEX idx_chatbot_conversations_channel ON chatbot_conversations(channel);
CREATE INDEX idx_chatbot_conversations_status ON chatbot_conversations(status);
CREATE INDEX idx_chatbot_conversations_started_at ON chatbot_conversations(started_at);
CREATE INDEX idx_chatbot_conversations_active ON chatbot_conversations(status, last_activity_at)
    WHERE status IN ('active', 'idle');
CREATE INDEX idx_chatbot_conversations_handoff ON chatbot_conversations(handoff_requested, handoff_agent_id)
    WHERE handoff_requested = true;

-- Comments
COMMENT ON TABLE chatbot_conversations IS 'Chatbot conversation sessions with users';
COMMENT ON COLUMN chatbot_conversations.context_variables IS 'Conversation context for multi-turn dialogues';
```

### 16. chatbot_messages

Stores individual messages within chatbot conversations.

```sql
CREATE TABLE chatbot_messages (
    -- Primary Key
    message_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    conversation_id UUID NOT NULL REFERENCES chatbot_conversations(conversation_id),

    -- Message Identity
    message_sequence INTEGER NOT NULL,
    parent_message_id UUID REFERENCES chatbot_messages(message_id),

    -- Message Type
    role VARCHAR(20) NOT NULL,
    message_type VARCHAR(30) NOT NULL,

    -- Message Content
    content TEXT NOT NULL,
    content_format VARCHAR(20) DEFAULT 'text',
    content_html TEXT,

    -- Rich Content
    attachments JSONB,
    quick_replies JSONB,
    buttons JSONB,
    cards JSONB,
    media JSONB,

    -- Intent Detection
    detected_intent VARCHAR(200),
    intent_confidence DECIMAL(7,6),
    all_intents JSONB,

    -- Entity Extraction
    entities_detected JSONB,
    slots_filled JSONB,

    -- Sentiment Analysis
    sentiment VARCHAR(20),
    sentiment_score DECIMAL(5,4),
    sentiment_details JSONB,

    -- Language Detection
    detected_language VARCHAR(10),
    language_confidence DECIMAL(5,4),
    translation_applied BOOLEAN DEFAULT false,
    original_content TEXT,

    -- Model Information (for bot messages)
    model_id UUID,
    model_version VARCHAR(20),
    prompt_template_id VARCHAR(100),
    prompt_tokens INTEGER,
    completion_tokens INTEGER,
    total_tokens INTEGER,

    -- RAG Information (for bot messages)
    rag_used BOOLEAN DEFAULT false,
    rag_query VARCHAR(1000),
    rag_context_ids JSONB,
    rag_relevance_scores JSONB,

    -- Response Generation
    response_time_ms INTEGER,
    generation_method VARCHAR(50),
    fallback_used BOOLEAN DEFAULT false,
    fallback_reason VARCHAR(200),

    -- Confidence
    response_confidence DECIMAL(7,6),
    requires_verification BOOLEAN DEFAULT false,

    -- User Interaction
    user_read_at TIMESTAMPTZ,
    user_reaction VARCHAR(20),
    helpful_rating BOOLEAN,

    -- Error Handling
    error_occurred BOOLEAN DEFAULT false,
    error_type VARCHAR(50),
    error_message TEXT,

    -- Metadata
    metadata JSONB,
    debug_info JSONB,

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_role CHECK (role IN ('user', 'assistant', 'system', 'agent')),
    CONSTRAINT chk_message_type CHECK (message_type IN (
        'text', 'image', 'file', 'audio', 'video', 'location',
        'card', 'carousel', 'quick_reply', 'button', 'form',
        'system_event', 'handoff', 'typing', 'error'
    )),
    CONSTRAINT chk_content_format CHECK (content_format IN (
        'text', 'markdown', 'html', 'json'
    )),
    CONSTRAINT chk_sentiment CHECK (sentiment IN (
        'very_negative', 'negative', 'neutral', 'positive', 'very_positive'
    )),
    CONSTRAINT chk_generation_method CHECK (generation_method IN (
        'llm', 'template', 'rule_based', 'rag', 'hybrid', 'fallback', 'agent'
    ))
);

-- Indexes
CREATE INDEX idx_chatbot_messages_conversation_id ON chatbot_messages(conversation_id);
CREATE INDEX idx_chatbot_messages_sequence ON chatbot_messages(conversation_id, message_sequence);
CREATE INDEX idx_chatbot_messages_role ON chatbot_messages(role);
CREATE INDEX idx_chatbot_messages_intent ON chatbot_messages(detected_intent) WHERE detected_intent IS NOT NULL;
CREATE INDEX idx_chatbot_messages_created_at ON chatbot_messages(created_at);
CREATE INDEX idx_chatbot_messages_rag ON chatbot_messages(rag_used) WHERE rag_used = true;
CREATE INDEX idx_chatbot_messages_error ON chatbot_messages(error_occurred) WHERE error_occurred = true;

-- Comments
COMMENT ON TABLE chatbot_messages IS 'Individual messages within chatbot conversations';
COMMENT ON COLUMN chatbot_messages.rag_context_ids IS 'IDs of knowledge base chunks used for RAG response';
```

### 17. chatbot_intents

Stores intent detection results for analytics and improvement.

```sql
CREATE TABLE chatbot_intents (
    -- Primary Key
    intent_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    message_id UUID NOT NULL REFERENCES chatbot_messages(message_id),
    conversation_id UUID NOT NULL REFERENCES chatbot_conversations(conversation_id),

    -- Intent Classification
    intent_name VARCHAR(200) NOT NULL,
    intent_category VARCHAR(100),
    intent_confidence DECIMAL(7,6) NOT NULL,

    -- Context
    is_primary BOOLEAN DEFAULT true,
    rank INTEGER DEFAULT 1,

    -- Intent Details
    canonical_intent VARCHAR(200),
    intent_parameters JSONB,
    required_slots JSONB,
    filled_slots JSONB,
    missing_slots JSONB,

    -- Resolution
    intent_fulfilled BOOLEAN,
    fulfillment_method VARCHAR(50),
    fulfillment_action VARCHAR(200),

    -- Feedback
    correct_intent BOOLEAN,
    corrected_intent VARCHAR(200),
    correction_source VARCHAR(30),

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_fulfillment_method CHECK (fulfillment_method IN (
        'response', 'action', 'handoff', 'redirect', 'api_call', 'workflow'
    )),
    CONSTRAINT chk_correction_source CHECK (correction_source IN (
        'user', 'agent', 'system', 'feedback'
    ))
);

-- Indexes
CREATE INDEX idx_chatbot_intents_message_id ON chatbot_intents(message_id);
CREATE INDEX idx_chatbot_intents_conversation_id ON chatbot_intents(conversation_id);
CREATE INDEX idx_chatbot_intents_name ON chatbot_intents(intent_name);
CREATE INDEX idx_chatbot_intents_category ON chatbot_intents(intent_category);
CREATE INDEX idx_chatbot_intents_confidence ON chatbot_intents(intent_confidence);

-- Comments
COMMENT ON TABLE chatbot_intents IS 'Intent detection results for chatbot messages';
```

### 18. knowledge_base_documents

Stores documents for the RAG knowledge base.

```sql
CREATE TABLE knowledge_base_documents (
    -- Primary Key
    document_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Document Identity
    external_id VARCHAR(200),
    title VARCHAR(500) NOT NULL,
    slug VARCHAR(500),

    -- Classification
    document_type VARCHAR(50) NOT NULL,
    category VARCHAR(100) NOT NULL,
    subcategory VARCHAR(100),
    tags JSONB,

    -- Content
    content TEXT NOT NULL,
    content_format VARCHAR(20) NOT NULL DEFAULT 'markdown',
    content_hash VARCHAR(64) NOT NULL,
    word_count INTEGER,
    character_count INTEGER,

    -- Source Information
    source_system VARCHAR(100),
    source_url VARCHAR(1000),
    source_path VARCHAR(1000),
    original_filename VARCHAR(500),

    -- Versioning
    version VARCHAR(20) NOT NULL DEFAULT '1.0',
    version_notes TEXT,
    previous_version_id UUID REFERENCES knowledge_base_documents(document_id),

    -- Effective Dates
    effective_date DATE,
    expiration_date DATE,

    -- Ownership
    author VARCHAR(200),
    owner_team VARCHAR(100),
    last_reviewed_by VARCHAR(200),
    last_reviewed_at TIMESTAMPTZ,
    next_review_date DATE,

    -- Processing Status
    processing_status VARCHAR(30) NOT NULL DEFAULT 'pending',
    chunked BOOLEAN DEFAULT false,
    chunked_at TIMESTAMPTZ,
    chunk_count INTEGER DEFAULT 0,
    embedded BOOLEAN DEFAULT false,
    embedded_at TIMESTAMPTZ,

    -- Quality Metrics
    quality_score DECIMAL(5,4),
    completeness_score DECIMAL(5,4),
    clarity_score DECIMAL(5,4),

    -- Usage Tracking
    retrieval_count INTEGER DEFAULT 0,
    last_retrieved_at TIMESTAMPTZ,
    avg_relevance_score DECIMAL(5,4),
    helpful_count INTEGER DEFAULT 0,
    not_helpful_count INTEGER DEFAULT 0,

    -- Access Control
    visibility VARCHAR(30) NOT NULL DEFAULT 'internal',
    allowed_roles JSONB,
    restricted BOOLEAN DEFAULT false,

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'active',
    archived_at TIMESTAMPTZ,
    archived_by UUID,
    archive_reason TEXT,

    -- Metadata
    metadata JSONB,
    custom_attributes JSONB,

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    deleted_at TIMESTAMPTZ,
    deleted_by UUID,

    -- Constraints
    CONSTRAINT chk_document_type CHECK (document_type IN (
        'policy', 'guideline', 'procedure', 'faq', 'training',
        'regulation', 'form_instruction', 'product_guide',
        'investor_guideline', 'compliance', 'announcement', 'other'
    )),
    CONSTRAINT chk_content_format CHECK (content_format IN (
        'text', 'markdown', 'html', 'pdf_extracted', 'docx_extracted'
    )),
    CONSTRAINT chk_processing_status CHECK (processing_status IN (
        'pending', 'processing', 'chunked', 'embedding', 'completed', 'failed'
    )),
    CONSTRAINT chk_visibility CHECK (visibility IN (
        'public', 'internal', 'restricted', 'confidential'
    )),
    CONSTRAINT chk_kb_status CHECK (status IN (
        'draft', 'active', 'under_review', 'deprecated', 'archived'
    ))
);

-- Indexes
CREATE INDEX idx_kb_documents_external_id ON knowledge_base_documents(external_id) WHERE external_id IS NOT NULL;
CREATE INDEX idx_kb_documents_slug ON knowledge_base_documents(slug) WHERE slug IS NOT NULL;
CREATE INDEX idx_kb_documents_type ON knowledge_base_documents(document_type);
CREATE INDEX idx_kb_documents_category ON knowledge_base_documents(category);
CREATE INDEX idx_kb_documents_status ON knowledge_base_documents(status);
CREATE INDEX idx_kb_documents_processing ON knowledge_base_documents(processing_status);
CREATE INDEX idx_kb_documents_visibility ON knowledge_base_documents(visibility);
CREATE INDEX idx_kb_documents_effective ON knowledge_base_documents(effective_date, expiration_date);
CREATE INDEX idx_kb_documents_content_hash ON knowledge_base_documents(content_hash);
CREATE INDEX idx_kb_documents_created_at ON knowledge_base_documents(created_at);
CREATE INDEX idx_kb_documents_tags ON knowledge_base_documents USING GIN(tags);

-- Full-text search index
CREATE INDEX idx_kb_documents_fts ON knowledge_base_documents
    USING GIN(to_tsvector('english', title || ' ' || COALESCE(content, '')));

-- Comments
COMMENT ON TABLE knowledge_base_documents IS 'Source documents for RAG knowledge base';
COMMENT ON COLUMN knowledge_base_documents.content_hash IS 'SHA-256 hash for deduplication and change detection';
```

### 19. knowledge_base_chunks

Stores chunks of documents for RAG retrieval.

```sql
CREATE TABLE knowledge_base_chunks (
    -- Primary Key
    chunk_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    document_id UUID NOT NULL REFERENCES knowledge_base_documents(document_id),

    -- Chunk Identity
    chunk_index INTEGER NOT NULL,
    chunk_hash VARCHAR(64) NOT NULL,

    -- Content
    content TEXT NOT NULL,
    content_length INTEGER NOT NULL,
    token_count INTEGER,

    -- Chunking Metadata
    chunking_strategy VARCHAR(50) NOT NULL,
    chunk_size_target INTEGER,
    chunk_overlap INTEGER,

    -- Position Information
    start_position INTEGER,
    end_position INTEGER,
    page_number INTEGER,
    section_title VARCHAR(500),
    section_hierarchy JSONB,

    -- Context
    preceding_chunk_id UUID REFERENCES knowledge_base_chunks(chunk_id),
    following_chunk_id UUID REFERENCES knowledge_base_chunks(chunk_id),
    context_before TEXT,
    context_after TEXT,

    -- Embedding Reference
    embedding_id UUID,
    embedded BOOLEAN DEFAULT false,
    embedded_at TIMESTAMPTZ,
    embedding_model VARCHAR(100),
    embedding_dimension INTEGER,

    -- Retrieval Metadata
    retrieval_count INTEGER DEFAULT 0,
    last_retrieved_at TIMESTAMPTZ,
    avg_relevance_score DECIMAL(5,4),
    avg_rank DECIMAL(7,2),

    -- Quality
    quality_score DECIMAL(5,4),
    coherence_score DECIMAL(5,4),

    -- Feedback
    helpful_count INTEGER DEFAULT 0,
    not_helpful_count INTEGER DEFAULT 0,

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'active',

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT uk_document_chunk_index UNIQUE (document_id, chunk_index),
    CONSTRAINT chk_chunking_strategy CHECK (chunking_strategy IN (
        'fixed_size', 'sentence', 'paragraph', 'semantic',
        'recursive', 'markdown_header', 'custom'
    )),
    CONSTRAINT chk_chunk_status CHECK (status IN (
        'active', 'stale', 'archived'
    ))
);

-- Indexes
CREATE INDEX idx_kb_chunks_document_id ON knowledge_base_chunks(document_id);
CREATE INDEX idx_kb_chunks_hash ON knowledge_base_chunks(chunk_hash);
CREATE INDEX idx_kb_chunks_embedded ON knowledge_base_chunks(embedded) WHERE embedded = true;
CREATE INDEX idx_kb_chunks_embedding_id ON knowledge_base_chunks(embedding_id) WHERE embedding_id IS NOT NULL;
CREATE INDEX idx_kb_chunks_status ON knowledge_base_chunks(status);
CREATE INDEX idx_kb_chunks_retrieval ON knowledge_base_chunks(retrieval_count DESC);

-- Full-text search index
CREATE INDEX idx_kb_chunks_fts ON knowledge_base_chunks
    USING GIN(to_tsvector('english', content));

-- Comments
COMMENT ON TABLE knowledge_base_chunks IS 'Document chunks for RAG vector retrieval';
COMMENT ON COLUMN knowledge_base_chunks.chunk_hash IS 'SHA-256 hash for deduplication';
COMMENT ON COLUMN knowledge_base_chunks.embedding_id IS 'Reference to embedding in vector store';
```

### 20. embeddings

Metadata for vector embeddings (actual vectors stored in vector database).

```sql
CREATE TABLE embeddings (
    -- Primary Key
    embedding_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Source Reference
    source_type VARCHAR(50) NOT NULL,
    source_id UUID NOT NULL,
    source_table VARCHAR(100),

    -- Embedding Identity
    vector_store VARCHAR(50) NOT NULL,
    vector_id VARCHAR(200) NOT NULL,
    collection_name VARCHAR(200) NOT NULL,
    namespace VARCHAR(100),

    -- Model Information
    embedding_model VARCHAR(200) NOT NULL,
    model_version VARCHAR(50),
    embedding_dimension INTEGER NOT NULL,

    -- Content Reference
    content_hash VARCHAR(64) NOT NULL,
    content_length INTEGER,
    token_count INTEGER,

    -- Processing
    processing_time_ms INTEGER,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'active',
    last_verified_at TIMESTAMPTZ,
    stale BOOLEAN DEFAULT false,

    -- Usage Tracking
    query_count INTEGER DEFAULT 0,
    last_queried_at TIMESTAMPTZ,
    avg_similarity_score DECIMAL(7,6),

    -- Metadata
    metadata JSONB,

    -- Constraints
    CONSTRAINT uk_vector_store_id UNIQUE (vector_store, vector_id),
    CONSTRAINT chk_source_type CHECK (source_type IN (
        'kb_chunk', 'document', 'faq', 'policy', 'custom'
    )),
    CONSTRAINT chk_vector_store CHECK (vector_store IN (
        'pinecone', 'pgvector', 'weaviate', 'qdrant', 'milvus', 'chroma'
    )),
    CONSTRAINT chk_embedding_status CHECK (status IN (
        'active', 'stale', 'deleted', 'error'
    ))
);

-- Indexes
CREATE INDEX idx_embeddings_source ON embeddings(source_type, source_id);
CREATE INDEX idx_embeddings_vector_store ON embeddings(vector_store, collection_name);
CREATE INDEX idx_embeddings_model ON embeddings(embedding_model);
CREATE INDEX idx_embeddings_content_hash ON embeddings(content_hash);
CREATE INDEX idx_embeddings_status ON embeddings(status);
CREATE INDEX idx_embeddings_stale ON embeddings(stale) WHERE stale = true;

-- Comments
COMMENT ON TABLE embeddings IS 'Metadata for vector embeddings stored in external vector databases';
COMMENT ON COLUMN embeddings.vector_id IS 'ID of the vector in the external vector store';
```

### 21. pgvector Extension for Local Embeddings (Optional)

```sql
-- Enable pgvector extension if using PostgreSQL for vector storage
CREATE EXTENSION IF NOT EXISTS vector;

-- Table for storing embeddings directly in PostgreSQL
CREATE TABLE embedding_vectors (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Key to embeddings metadata
    embedding_id UUID NOT NULL REFERENCES embeddings(embedding_id),

    -- Vector Data
    embedding vector(1536),  -- Adjust dimension as needed (1536 for OpenAI ada-002)

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT uk_embedding_vector UNIQUE (embedding_id)
);

-- Create IVFFlat index for approximate nearest neighbor search
CREATE INDEX idx_embedding_vectors_ivfflat ON embedding_vectors
    USING ivfflat (embedding vector_cosine_ops)
    WITH (lists = 100);

-- Alternative: HNSW index for better recall
CREATE INDEX idx_embedding_vectors_hnsw ON embedding_vectors
    USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 64);

-- Comments
COMMENT ON TABLE embedding_vectors IS 'Vector storage using pgvector for local vector similarity search';
```

---

## Supporting Tables

### 22. extraction_templates

Defines extraction templates for different document types.

```sql
CREATE TABLE extraction_templates (
    -- Primary Key
    template_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Template Identity
    template_name VARCHAR(200) NOT NULL,
    template_code VARCHAR(100) NOT NULL UNIQUE,
    document_type VARCHAR(100) NOT NULL,
    document_subtype VARCHAR(100),

    -- Version
    version VARCHAR(20) NOT NULL DEFAULT '1.0',
    is_current BOOLEAN DEFAULT true,
    previous_version_id UUID REFERENCES extraction_templates(template_id),

    -- Schema Definition
    field_definitions JSONB NOT NULL,
    required_fields JSONB,
    optional_fields JSONB,
    validation_rules JSONB,
    normalization_rules JSONB,

    -- LOS Mapping
    los_field_mappings JSONB,

    -- Processing Config
    ocr_config JSONB,
    extraction_config JSONB,
    confidence_thresholds JSONB,

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'active',

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_template_status CHECK (status IN ('draft', 'active', 'deprecated', 'archived'))
);

-- Indexes
CREATE INDEX idx_extraction_templates_code ON extraction_templates(template_code);
CREATE INDEX idx_extraction_templates_document_type ON extraction_templates(document_type);
CREATE INDEX idx_extraction_templates_current ON extraction_templates(document_type, is_current) WHERE is_current = true;

-- Comments
COMMENT ON TABLE extraction_templates IS 'Defines field extraction schemas for document types';
```

### 23. model_training_datasets

Tracks datasets used for model training.

```sql
CREATE TABLE model_training_datasets (
    -- Primary Key
    dataset_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Dataset Identity
    dataset_name VARCHAR(200) NOT NULL,
    dataset_code VARCHAR(100) NOT NULL UNIQUE,
    dataset_type VARCHAR(50) NOT NULL,

    -- Storage
    storage_location VARCHAR(1000) NOT NULL,
    storage_format VARCHAR(50) NOT NULL,
    compressed BOOLEAN DEFAULT false,
    encryption_type VARCHAR(50),

    -- Size
    total_samples INTEGER NOT NULL,
    total_size_bytes BIGINT,

    -- Split Information
    train_samples INTEGER,
    validation_samples INTEGER,
    test_samples INTEGER,
    train_percentage DECIMAL(5,2),
    validation_percentage DECIMAL(5,2),
    test_percentage DECIMAL(5,2),

    -- Data Distribution
    class_distribution JSONB,
    feature_statistics JSONB,

    -- Time Range
    data_start_date DATE,
    data_end_date DATE,

    -- Lineage
    source_systems JSONB,
    processing_pipeline VARCHAR(200),
    parent_dataset_id UUID REFERENCES model_training_datasets(dataset_id),

    -- Quality
    quality_score DECIMAL(5,4),
    completeness_score DECIMAL(5,4),
    label_accuracy DECIMAL(5,4),

    -- PII Handling
    contains_pii BOOLEAN DEFAULT false,
    pii_fields JSONB,
    anonymization_applied BOOLEAN DEFAULT false,
    anonymization_method VARCHAR(100),

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'active',

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_dataset_type CHECK (dataset_type IN (
        'training', 'validation', 'test', 'production', 'synthetic', 'augmented'
    )),
    CONSTRAINT chk_storage_format CHECK (storage_format IN (
        'parquet', 'csv', 'json', 'tfrecord', 'pickle', 'feather'
    )),
    CONSTRAINT chk_dataset_status CHECK (status IN ('active', 'deprecated', 'archived'))
);

-- Indexes
CREATE INDEX idx_training_datasets_code ON model_training_datasets(dataset_code);
CREATE INDEX idx_training_datasets_type ON model_training_datasets(dataset_type);
CREATE INDEX idx_training_datasets_status ON model_training_datasets(status);

-- Comments
COMMENT ON TABLE model_training_datasets IS 'Tracks datasets used for ML model training';
```

### 24. model_drift_logs

Tracks model performance drift over time.

```sql
CREATE TABLE model_drift_logs (
    -- Primary Key
    drift_log_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    model_id UUID NOT NULL REFERENCES ml_models(model_id),
    version_id UUID NOT NULL REFERENCES model_versions(version_id),
    deployment_id UUID REFERENCES model_deployments(deployment_id),

    -- Detection Info
    detection_timestamp TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    detection_method VARCHAR(50) NOT NULL,
    evaluation_window_start TIMESTAMPTZ NOT NULL,
    evaluation_window_end TIMESTAMPTZ NOT NULL,
    sample_size INTEGER NOT NULL,

    -- Drift Metrics
    drift_detected BOOLEAN NOT NULL,
    drift_type VARCHAR(50),
    drift_score DECIMAL(7,6),
    drift_severity VARCHAR(20),

    -- Feature Drift
    feature_drift_scores JSONB,
    drifted_features JSONB,
    feature_drift_details JSONB,

    -- Prediction Drift
    prediction_drift_score DECIMAL(7,6),
    prediction_distribution_current JSONB,
    prediction_distribution_baseline JSONB,

    -- Performance Drift
    accuracy_current DECIMAL(7,6),
    accuracy_baseline DECIMAL(7,6),
    accuracy_delta DECIMAL(7,6),
    f1_current DECIMAL(7,6),
    f1_baseline DECIMAL(7,6),
    f1_delta DECIMAL(7,6),

    -- Statistical Tests
    ks_statistic DECIMAL(10,6),
    ks_p_value DECIMAL(10,6),
    psi_score DECIMAL(10,6),
    chi_square_statistic DECIMAL(10,6),
    chi_square_p_value DECIMAL(10,6),

    -- Alerting
    alert_triggered BOOLEAN DEFAULT false,
    alert_id UUID,

    -- Response
    action_required BOOLEAN DEFAULT false,
    recommended_action VARCHAR(100),
    action_taken VARCHAR(100),
    action_taken_at TIMESTAMPTZ,
    action_taken_by UUID,

    -- Audit Fields
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_detection_method CHECK (detection_method IN (
        'scheduled', 'triggered', 'manual', 'continuous'
    )),
    CONSTRAINT chk_drift_type CHECK (drift_type IN (
        'feature_drift', 'concept_drift', 'prediction_drift',
        'performance_drift', 'data_quality_drift'
    )),
    CONSTRAINT chk_drift_severity CHECK (drift_severity IN (
        'none', 'minor', 'moderate', 'significant', 'critical'
    ))
);

-- Indexes
CREATE INDEX idx_drift_logs_model_id ON model_drift_logs(model_id);
CREATE INDEX idx_drift_logs_version_id ON model_drift_logs(version_id);
CREATE INDEX idx_drift_logs_deployment_id ON model_drift_logs(deployment_id) WHERE deployment_id IS NOT NULL;
CREATE INDEX idx_drift_logs_detection_timestamp ON model_drift_logs(detection_timestamp);
CREATE INDEX idx_drift_logs_drift_detected ON model_drift_logs(drift_detected) WHERE drift_detected = true;
CREATE INDEX idx_drift_logs_severity ON model_drift_logs(drift_severity);

-- Comments
COMMENT ON TABLE model_drift_logs IS 'Logs model drift detection results for monitoring';
```

### 25. ai_audit_logs

Comprehensive audit trail for AI operations.

```sql
CREATE TABLE ai_audit_logs (
    -- Primary Key
    audit_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Event Identity
    event_type VARCHAR(100) NOT NULL,
    event_category VARCHAR(50) NOT NULL,
    event_action VARCHAR(100) NOT NULL,

    -- Entity Reference
    entity_type VARCHAR(50) NOT NULL,
    entity_id UUID NOT NULL,

    -- Model Reference
    model_id UUID,
    version_id UUID,
    deployment_id UUID,
    prediction_id UUID,

    -- Business Context
    application_id UUID,
    loan_id UUID,
    borrower_id UUID,
    document_id UUID,

    -- Request Context
    request_id UUID,
    correlation_id UUID,
    session_id UUID,

    -- Actor
    actor_type VARCHAR(30) NOT NULL,
    actor_id UUID,
    actor_name VARCHAR(200),
    actor_role VARCHAR(100),

    -- Event Details
    event_details JSONB,
    input_summary JSONB,
    output_summary JSONB,

    -- Changes
    previous_state JSONB,
    new_state JSONB,
    changes JSONB,

    -- Decision Information
    decision VARCHAR(100),
    decision_factors JSONB,
    confidence DECIMAL(7,6),

    -- Compliance
    explainability_data JSONB,
    fair_lending_flags JSONB,

    -- Environment
    environment VARCHAR(30) NOT NULL,
    source_system VARCHAR(100),
    source_ip INET,
    user_agent VARCHAR(500),

    -- Timing
    event_timestamp TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    processing_duration_ms INTEGER,

    -- Retention
    retention_period_days INTEGER DEFAULT 2555,
    expires_at TIMESTAMPTZ,

    -- Partition Key
    event_date DATE NOT NULL DEFAULT CURRENT_DATE
) PARTITION BY RANGE (event_date);

-- Create partitions
CREATE TABLE ai_audit_logs_2024_q1 PARTITION OF ai_audit_logs
    FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');
CREATE TABLE ai_audit_logs_2024_q2 PARTITION OF ai_audit_logs
    FOR VALUES FROM ('2024-04-01') TO ('2024-07-01');
CREATE TABLE ai_audit_logs_2024_q3 PARTITION OF ai_audit_logs
    FOR VALUES FROM ('2024-07-01') TO ('2024-10-01');
CREATE TABLE ai_audit_logs_2024_q4 PARTITION OF ai_audit_logs
    FOR VALUES FROM ('2024-10-01') TO ('2025-01-01');

-- Indexes
CREATE INDEX idx_ai_audit_logs_event_type ON ai_audit_logs(event_type);
CREATE INDEX idx_ai_audit_logs_entity ON ai_audit_logs(entity_type, entity_id);
CREATE INDEX idx_ai_audit_logs_model ON ai_audit_logs(model_id) WHERE model_id IS NOT NULL;
CREATE INDEX idx_ai_audit_logs_prediction ON ai_audit_logs(prediction_id) WHERE prediction_id IS NOT NULL;
CREATE INDEX idx_ai_audit_logs_application ON ai_audit_logs(application_id) WHERE application_id IS NOT NULL;
CREATE INDEX idx_ai_audit_logs_actor ON ai_audit_logs(actor_type, actor_id);
CREATE INDEX idx_ai_audit_logs_timestamp ON ai_audit_logs(event_timestamp);
CREATE INDEX idx_ai_audit_logs_correlation ON ai_audit_logs(correlation_id) WHERE correlation_id IS NOT NULL;

-- Comments
COMMENT ON TABLE ai_audit_logs IS 'Comprehensive audit trail for all AI/ML operations';
```

---

## Database Views

### Active Models View

```sql
CREATE OR REPLACE VIEW vw_active_models AS
SELECT
    m.model_id,
    m.model_name,
    m.model_slug,
    m.model_type,
    m.model_category,
    m.use_case,
    m.risk_tier,
    m.status AS model_status,
    v.version_id,
    v.version_number,
    v.semantic_version,
    v.accuracy,
    v.f1_score,
    v.status AS version_status,
    d.deployment_id,
    d.environment,
    d.status AS deployment_status,
    d.endpoint_url,
    d.health_status
FROM ml_models m
JOIN model_versions v ON m.model_id = v.model_id AND v.is_latest = true
LEFT JOIN model_deployments d ON v.version_id = d.version_id AND d.status = 'active'
WHERE m.status = 'approved'
  AND m.deleted_at IS NULL
  AND v.deleted_at IS NULL;

COMMENT ON VIEW vw_active_models IS 'Active models with their latest versions and deployments';
```

### Document Processing Summary View

```sql
CREATE OR REPLACE VIEW vw_document_processing_summary AS
SELECT
    dc.application_id,
    dc.loan_id,
    COUNT(DISTINCT dc.document_id) AS total_documents,
    COUNT(DISTINCT CASE WHEN dc.status = 'completed' THEN dc.document_id END) AS classified_documents,
    COUNT(DISTINCT de.extraction_id) AS extracted_documents,
    COUNT(DISTINCT CASE WHEN dc.requires_human_review THEN dc.document_id END) AS pending_classification_review,
    COUNT(DISTINCT CASE WHEN de.requires_human_review AND NOT de.human_reviewed THEN de.extraction_id END) AS pending_extraction_review,
    AVG(dc.primary_confidence) AS avg_classification_confidence,
    AVG(de.overall_confidence) AS avg_extraction_confidence
FROM document_classifications dc
LEFT JOIN document_extractions de ON dc.document_id = de.document_id
GROUP BY dc.application_id, dc.loan_id;

COMMENT ON VIEW vw_document_processing_summary IS 'Summary of document processing status by application';
```

### Fraud Signal Summary View

```sql
CREATE OR REPLACE VIEW vw_fraud_signal_summary AS
SELECT
    fs.application_id,
    fs.loan_id,
    COUNT(*) AS total_signals,
    COUNT(CASE WHEN fs.severity = 'critical' THEN 1 END) AS critical_signals,
    COUNT(CASE WHEN fs.severity = 'high' THEN 1 END) AS high_signals,
    COUNT(CASE WHEN fs.severity = 'medium' THEN 1 END) AS medium_signals,
    COUNT(CASE WHEN fs.severity = 'low' THEN 1 END) AS low_signals,
    MAX(fs.risk_score) AS max_risk_score,
    AVG(fs.risk_score) AS avg_risk_score,
    ARRAY_AGG(DISTINCT fs.signal_category) AS signal_categories,
    COUNT(CASE WHEN fs.status = 'active' THEN 1 END) AS active_signals,
    COUNT(CASE WHEN fs.escalated THEN 1 END) AS escalated_signals
FROM fraud_signals fs
WHERE fs.application_id IS NOT NULL
GROUP BY fs.application_id, fs.loan_id;

COMMENT ON VIEW vw_fraud_signal_summary IS 'Aggregated fraud signals by application';
```

---

## Data Retention Policies

```sql
-- Function to manage data retention
CREATE OR REPLACE FUNCTION manage_ai_data_retention()
RETURNS void AS $$
BEGIN
    -- Archive old predictions (keep 2 years in hot storage)
    -- Note: Actual archival would move to cold storage

    -- Delete expired audit logs
    DELETE FROM ai_audit_logs
    WHERE expires_at IS NOT NULL
      AND expires_at < CURRENT_TIMESTAMP;

    -- Mark old embeddings as stale if source document is updated
    UPDATE embeddings e
    SET stale = true
    WHERE EXISTS (
        SELECT 1 FROM knowledge_base_chunks kc
        JOIN knowledge_base_documents kd ON kc.document_id = kd.document_id
        WHERE kc.chunk_id = e.source_id
          AND kd.updated_at > e.created_at
    );

END;
$$ LANGUAGE plpgsql;

-- Comments
COMMENT ON FUNCTION manage_ai_data_retention IS 'Manages data lifecycle for AI/ML tables';
```

---

## Summary Statistics

| Table | Estimated Row Growth | Partition Strategy | Retention |
|-------|---------------------|-------------------|-----------|
| ml_models | Low (~100s) | None | Indefinite |
| model_versions | Low (~1000s) | None | Indefinite |
| model_deployments | Low (~100s) | None | Indefinite |
| model_predictions | Very High (~millions/month) | Monthly by date | 7 years |
| model_feedback | High (~100k/month) | None | 7 years |
| document_classifications | High (~100k/month) | None | 7 years |
| document_extractions | High (~100k/month) | None | 7 years |
| extraction_fields | Very High (~millions/month) | None | 7 years |
| uw_recommendations | Medium (~50k/month) | None | 7 years |
| fraud_signals | Medium (~50k/month) | None | 7 years |
| fraud_cases | Low (~1000s/month) | None | 10 years |
| chatbot_conversations | Medium (~100k/month) | None | 3 years |
| chatbot_messages | High (~millions/month) | Monthly | 3 years |
| knowledge_base_documents | Low (~1000s) | None | Indefinite |
| knowledge_base_chunks | Medium (~10k) | None | Indefinite |
| embeddings | Medium (~10k) | None | Indefinite |
| ai_audit_logs | Very High (~millions/month) | Monthly by date | 7 years |
