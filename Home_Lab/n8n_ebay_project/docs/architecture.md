# System Architecture

## Overview

The system uses a modular architecture that separates marketplace data ingestion, backend processing, persistent storage, workflow orchestration, and notification delivery.

This separation allows individual components to be maintained and extended independently.

## Architecture Diagram

```mermaid
flowchart TD
    A[n8n Schedule Trigger] --> B[FastAPI Backend]
    B <--> C[eBay Marketplace API]
    B <--> D[(PostgreSQL)]
    B --> E[Classification and Evaluation]
    E --> F[Workflow Routing]
    F --> G[Qualified Deals]
    F --> H[Potential Opportunities]
    G --> I[Notification Eligibility]
    H --> J[Opportunity Ranking]
    J --> I
    I --> K[Notification Claim]
    K --> L[Discord Delivery]
    L --> M[Delivery Acknowledgement]
    M --> D
```

## Backend Processing Layer

A custom Python application exposes REST API endpoints through FastAPI.

The backend is responsible for:

- Marketplace API integration.
- Listing normalization and classification.
- Product specification extraction.
- Market valuation.
- Acquisition cost and profitability analysis.
- Risk and evidence assessment.
- Notification state management.

Business-specific evaluation algorithms remain private.

## Database Layer

PostgreSQL provides persistent application state across scheduled executions.

The database supports listing tracking, cached evaluation data, notification eligibility, delivery claims, and acknowledgement records.

Persistent state allows the system to distinguish previously processed opportunities from newly eligible events.

## Workflow Orchestration

n8n serves as the orchestration layer rather than the primary business logic engine.

Its responsibilities include:

- Scheduled backend API requests.
- Processing structured API responses.
- Conditional decision routing.
- Opportunity ranking and report generation.
- Notification delivery.
- Delivery acknowledgement.

## Notification Architecture

Notifications use a claim-and-acknowledge lifecycle to reduce duplicate delivery and support recovery from unsuccessful notification attempts.

A notification is claimed before delivery and acknowledged only after a successful response from the notification provider.

## Public Webhook Infrastructure

A separate webhook application handles marketplace verification and notification requests.

Cloudflare Tunnel provides external HTTPS connectivity without requiring direct inbound port forwarding to the webhook service.

The public webhook application and internal marketplace processing API operate as separate services.

## Design Considerations

- Separation of business logic and workflow orchestration.
- Persistent state rather than stateless notification processing.
- Modular components that can be extended independently.
- Minimal public exposure of internal application services.
- Human review before purchasing inventory.