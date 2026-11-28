# n8n Workflow Design

## Overview

The workflow orchestrates scheduled marketplace monitoring, conditional listing processing, opportunity ranking, and automated notification delivery.

The workflow communicates with a custom FastAPI backend responsible for marketplace ingestion, evaluation, and persistent notification state.

## Workflow Canvas

![Marketplace Automation Workflow](../assets/workflow.png)

## Processing Pipeline

```mermaid
flowchart TD
    A[Schedule Trigger] --> B[Backend API Request]
    B --> C[Split Response Items]
    C --> D{Decision Routing}

    D --> E[Qualified Deals]
    D --> F[Potential Opportunities]

    E --> G{Eligible Notification?}
    G -->|Yes| H[Claim Deal]
    H --> I{Claim Successful?}
    I -->|Yes| J[Prepare Individual Alert]
    J --> K[Discord Notification]
    K --> L[Acknowledge Delivery]

    F --> M{Eligible Notification?}
    M -->|Yes| N[Rank Opportunities]
    N --> O[Claim Opportunities]
    O --> P{Claim Successful?}
    P -->|Yes| Q[Build Consolidated Digest]
    Q --> R[Discord Notification]
    R --> S[Acknowledge Deliveries]
```

## Stage 1: Scheduled Execution

A schedule trigger initiates marketplace monitoring at configurable intervals.

The workflow operates unattended and retrieves structured evaluation results from the backend API.

## Stage 2: Data Processing and Routing

The API response is separated into individual listing records.

Conditional routing directs records into independent processing pipelines based on their final evaluation classification.

## Stage 3: Deal Pipeline

Qualified listings pass through a notification eligibility check.

Eligible notifications are claimed through the backend before an individual alert is generated and delivered.

Alerts provide relevant product information, estimated acquisition costs, valuation information, and risk indicators.

## Stage 4: Opportunity Pipeline

Potential opportunities are filtered and ranked before being selected for manual review.

Selected opportunities are claimed and combined into a consolidated notification digest.

This reduces notification volume while maintaining visibility into potentially valuable listings.

## Stage 5: Notification State Management

A major engineering challenge was preventing repeated notifications across scheduled executions.

The implemented solution uses persistent notification state and a claim-and-acknowledge lifecycle.

```mermaid
stateDiagram-v2
    [*] --> Eligible
    Eligible --> Claimed: Claim accepted
    Claimed --> Acknowledged: Successful delivery
    Claimed --> Eligible: Claim expires
    Acknowledged --> Eligible: Qualifying listing change
```

The system records successful notification delivery and suppresses unchanged, previously acknowledged events.

Unsuccessful deliveries remain recoverable after claim expiration.

Meaningful listing changes can make previously acknowledged opportunities eligible for another notification.

## Stage 6: Delivery Acknowledgement

Discord message identifiers are captured after successful notification delivery.

These identifiers are associated with the corresponding notification claims and submitted to the backend for acknowledgement.

Individual alerts use separate delivery identifiers, while consolidated digests can associate multiple notification claims with a single delivery identifier.

## Reliability Considerations

- Persistent notification deduplication.
- Claim-based concurrency protection.
- Recovery eligibility following unsuccessful delivery.
- Independent processing pipelines.
- Structured API communication.
- Scheduled, unattended execution.

The system is designed to reduce duplicate notifications rather than guarantee exactly-once delivery across external services.

## Human Decision Support

The workflow provides sourcing intelligence and decision support.

It does not automatically purchase inventory or execute marketplace transactions. Final acquisition decisions remain under human control.

## Proprietary Components

Production workflow exports, ranking formulas, profitability thresholds, marketplace search criteria, and backend implementation details are intentionally excluded.