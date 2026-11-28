# Marketplace Intelligence & Automation

**A StackVanta engineering project**

An automated marketplace intelligence system designed to identify, evaluate, and deliver actionable e-commerce sourcing opportunities.

The platform combines marketplace API integration, custom backend processing, persistent data management, and workflow orchestration to reduce manual research and improve operational efficiency.

## Core Features

- Automated marketplace monitoring
- Product classification and specification extraction
- Market valuation and profitability analysis
- Risk and evidence assessment
- Intelligent opportunity ranking
- Persistent notification deduplication
- Automated Discord alerts and opportunity digests
- Scheduled, unattended execution

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend processing and business logic |
| FastAPI | REST API services |
| PostgreSQL | Persistent application state |
| n8n | Workflow orchestration |
| Docker | Containerized workflow infrastructure |
| Discord | Automated notification delivery |
| Linux / systemd | Persistent service management |
| eBay API | Marketplace data integration |

## Engineering Highlights

### Intelligent Decision Routing

Marketplace listings are evaluated through a multi-stage processing pipeline and routed according to valuation, risk, and evidence quality.

### Stateful Notification Delivery

The system implements a claim-and-acknowledge mechanism to prevent redundant notifications and support recovery from unsuccessful delivery attempts.

### Production Infrastructure

Backend services are managed through persistent Linux services, while containerized workflow orchestration enables scheduled, unattended operation.

## Project Status

Operational — deployed for internal marketplace sourcing operations.

## Source Code Availability

This repository serves as a technical case study. Production source code, proprietary decision algorithms, and infrastructure configuration are intentionally private.

---

**Built by StackVanta**

Software development, digital products, and intelligent business automation.

[stackvanta.io](https://stackvanta.io)