# 📋 Chargeback System Documentation

[![Status](https://img.shields.io/badge/status-active-brightgreen)]()
[![Version](https://img.shields.io/badge/version-1.0.0-blue)]()
[![Documentation](https://img.shields.io/badge/docs-complete-success)]()

> 📚 Complete documentation for APIs and notifications of the chargeback management system

## 🌐 Language Versions

- 🇺🇸 **English** (current)
- 🇪🇸 [Español](./README.es.md)
- 🇧🇷 [Português](./README.pt-br.md)

## 🎯 Overview

This repository contains the complete technical documentation of the chargeback system, including API specifications, notification formats, and data flows for integration with external systems.

![File Ingestion](./images/file-ingestion.png)

## 📁 Documentation Structure

### 🔄 1. Enrichment (Data Enrichment)

![Data Enrichment](./images/data-enrichment.png)

> **Note:** The highlighted area represents components that must be developed by the client. This includes implementing the logic to retrieve internal data and sending the responses to our system during the enrichment flow.

Documentation of data enrichment flow between system and client:

| File | Description | Data Flow |
|------|-------------|-----------|
| [`1.TRANSACTION.md`](./1.Enrichment/1.TRANSACTION.md) | 💳 **Transaction Data**<br/>📤 `TransactionEvent`: Sent to client<br/>📥 `TransactionResponse`: Received via API | **Event** → Client<br/>**Response** ← Client |
| [`2.MERCHANT.md`](./1.Enrichment/2.MERCHANT.md) | 🏪 **Merchant Data**<br/>📤 `MerchantEvent`: Sent to client<br/>📥 `MerchantResponse`: Received via API | **Event** → Client<br/>**Response** ← Client |

### 📢 2. Notifications (System Notifications)

![System Notifications](./images/system-notifications.png)

Documentation of status and lifecycle notifications for chargebacks:

| File | Description | Event Type |
|------|-------------|------------|
| [`3.STATUS.md`](./2.Notifications/3.STATUS.md) | 📊 **Status Notifications** - Chargeback process status updates | `status` |
| [`4.CYCLE.md`](./2.Notifications/4.CYCLE.md) | 🔄 **Cycle Notifications** - Cycle changes (chargeback, pre-arbitration, arbitration) | `cycle` |

### 🤖 3. AI (Artificial Intelligence)

![AI Recommendation](./images/ai-recommendation.png)

Documentation of AI agent integration for chargeback recommendations:

| File | Description | Data Type |
|------|-------------|-----------|
| [`5.AI.md`](./3.AI/5.AI.md) | 🧠 **AI Agent Data** - Input data sent to the chargeback recommendation AI agent | Input API |

### 🔐 4. Permissions

Documentation of the chargeback portal permissions and the `full` profile group:

| File | Description | Scope |
|------|-------------|-------|
| [`6.PERMISSIONS.md`](./4.Permissions/6.PERMISSIONS.md) | 🔑 **Permissions and Profiles** - Every permission by category, the `full` profile and the `merchant` permission of the Merchant Portal / EC | Portal access |

## 📋 Available Communication Types

### 🔄 Data Enrichment (Events ↔ Responses)

| Type | We Send (Event) | We Receive (Response) | Documentation |
|------|-----------------|----------------------|---------------|
| `transaction` | Request transaction data | Complete transaction data | [TRANSACTION.md](./1.Enrichment/1.TRANSACTION.md) |
| `merchant` | Request merchant data | Complete merchant data | [MERCHANT.md](./1.Enrichment/2.MERCHANT.md) |

### 📢 Unidirectional Notifications (Events)

| Type | We Send (Event) | Purpose | Documentation |
|------|-----------------|---------|---------------|
| `status` | Status update | Inform status changes | [STATUS.md](./2.Notifications/3.STATUS.md) |
| `cycle` | Cycle change | Inform cycle alterations | [CYCLE.md](./2.Notifications/4.CYCLE.md) |

## 🔧 Integration

### 📤📥 Communication Flow

The system uses two types of communication:

#### 📤 **Events** - Sent by System
Notifications that **we send to the client** when we need additional data:
- Contain minimal necessary identifiers
- Request specific data enrichment
- Are sent via webhook/notification

#### 📥 **Responses** - Received via API  
Complete data that **we receive from the client** via API to update our system:
- Contain all detailed requested data
- Are sent by the client through API calls
- Update information in our system

### 🌐 Single Webhook Endpoint

We use a single webhook endpoint for all platform events (`transaction`, `merchant`, `status`, `cycle`, `settlement`, `voucher`).

The event type is identified by the `event` field in the payload.

### 🔒 Communication Security (Global)

As a security layer for events and responses, we adopt:

- IP whitelisting (only authorized IPs can send/receive calls);
- HMAC SHA-256 signature in the `x-webhook-signature` header.

Expected headers (example):

```http
content-type: application/json
user-agent: Chargeback-API-Webhook/1.0
x-webhook-signature: sha256=<hmac_signature_hex>
```

### Base Event Structure

All sent events follow a common base structure:

```typescript
type BaseEvent = {
    event: string;
    payload: {
        contractDisputeId: string;
        // ... specific identifiers per event type
    };
}
```

### Base Response Structure

Responses received via API contain complete data:

```typescript
type BaseResponse = {
    // Complete and detailed data of the requested object
    // Structure varies according to data type
}
```

### Main Identifiers

- **`contractDisputeId`**: Unique identifier of the dispute contract
- **`transactionIdentifier`**: Transaction identifier
- **`acquirerReferenceNumber`**: Acquirer reference number
- **`helpdeskCaseIdentifier`**: Helpdesk case identifier

## ⚙️ Minimum Requirements

To run the chargeback system, ensure your environment meets the following minimum requirements:

### 🖥️ Hardware Requirements
- **CPU**: 1 vCPU minimum
- **RAM**: 512MB minimum
- **Storage**: S3-compatible object storage (size depends on client volume)

### 🗄️ Database Requirements
- **PostgreSQL**: Compatible PostgreSQL database (version 17+ recommended)

### ☸️ Kubernetes Requirements
- **Pods**: 2 pods minimum for high availability
- **Kubernetes Version**: 1.20+ recommended
- **Network**: Ingress controller configured for external access

### 📊 Reports and BI Requirements
- **Metabase**: Business Intelligence platform for creating charts and dashboards
  - Required for data visualization and reporting
  - See [Metabase requirements](https://www.metabase.com/docs/latest/installation-and-operation/installing-metabase)

### 🔒 Security Requirements
- **TLS**: SSL/TLS certificates for HTTPS endpoints
- **Authentication**: Keycloak as identity and access management solution
  - See [Keycloak requirements](https://www.keycloak.org/high-availability/concepts-memory-and-cpu-sizing)

## 📞 Support

For questions or suggestions about this documentation, contact the development team.

---

<div align="center">

**📄 Documentation maintained by Tupi Fintech team**

*Last update: December 2026*

</div>