# GALORII Platform — Software Architecture & Technical Design (v1.0)

> **Document Status:** Draft  
> **Version:** 1.0  
> **Architecture Style:** Modular Monolith  
> **Deployment Target:** AWS Cloud

---

# 1. Project Understanding

## Overview

GALORII is a premium luxury fashion platform that combines ecommerce, membership, loyalty, and a proprietary virtual currency (Galo Chips) into a single digital ecosystem.

Unlike a conventional ecommerce platform, GALORII introduces a membership-first experience where users register as members before engaging with products, rewards, and exclusive experiences. The platform must support future expansion into NFC authentication, virtual wardrobes, private memberships, and AI-powered experiences while maintaining a stable and scalable core commerce platform.

The first release focuses on delivering a production-ready commerce platform with membership, wallet, checkout, administration, and content management capabilities.

## Primary Objectives

- Premium ecommerce platform
- Membership management
- Galo Chips wallet
- Secure checkout
- Order management
- Content management
- Administrative dashboard
- Future-ready architecture

---

# 2. System Context

## Overview

The platform serves four primary client applications:

- Website
- Android Application
- iOS Application
- Administrative Portal

These clients communicate with a centralized backend through REST APIs. External integrations include payment processing, notifications, email delivery, and shipping providers.

<img width="8192" height="4106" alt="Client Application-2026-07-16-045351" src="https://github.com/user-attachments/assets/aa1145b7-5651-4c68-8279-38eb9cd2f68c" />

## External Integrations

- Stripe
- AWS SNS
- AWS SES
- Shipping Provider

---

# 3. High-Level Architecture

## Overview

The GALORII platform adopts a **Modular Monolith Architecture** built with NestJS. This architectural style enables rapid development, simplified deployments, and strong transactional consistency while maintaining clear separation of business capabilities through well-defined application modules.

Unlike a distributed microservice architecture, the platform is deployed as a single application, reducing operational overhead and simplifying communication between business domains. Internal modules remain loosely coupled, providing a clear migration path should individual services need to be extracted as the platform evolves.

```mermaid
flowchart TB

%% =====================================================
%% CLIENTS
%% =====================================================

subgraph CLIENTS["Client Applications"]

WEB["🌐 Website"]
ANDROID["🤖 Android App"]
IOS["🍎 iOS App"]
ADMIN["🛠️ Admin Portal"]

end

WEB --> CF
ANDROID --> CF
IOS --> CF
ADMIN --> CF

%% =====================================================
%% EDGE
%% =====================================================

CF["Cloudflare<br/>CDN • DNS • WAF"]

CF --> ALB

ALB["AWS Application Load Balancer"]

ALB --> API

%% =====================================================
%% PLATFORM
%% =====================================================

subgraph PLATFORM["GALORII Platform"]

API["NestJS Modular Monolith"]

end

%% =====================================================
%% DATA LAYER
%% =====================================================

API --> POSTGRES
API --> REDIS
API --> BULL
API --> S3

POSTGRES[("PostgreSQL")]
REDIS[("Redis")]
BULL["BullMQ"]
S3[("Amazon S3")]

%% =====================================================
%% EXTERNAL SERVICES
%% =====================================================

API --> STRIPE
API --> SNS
API --> SES
API --> SHIP

STRIPE["Stripe"]
SNS["AWS SNS"]
SES["AWS SES"]
SHIP["Shipping Provider"]
```

## Architectural Characteristics

- Modular Monolith architecture with clear domain boundaries
- Single deployable backend application
- Stateless REST API for horizontal scalability
- PostgreSQL as the primary transactional database
- Redis for caching and temporary application state
- BullMQ for asynchronous background processing
- Amazon S3 for media and static asset storage
- Cloudflare providing CDN, DNS, TLS termination, and WAF protection

This architecture provides a strong foundation for the initial platform release while maintaining flexibility for future growth. As business requirements evolve, individual modules can be extracted into independent services without requiring a complete architectural redesign.

---

# 4. Internal Application Architecture

## Overview

The application is divided into cohesive functional modules. Each module encapsulates its own business rules while sharing common infrastructure components.

<img width="8192" height="4367" alt="internal app arch" src="https://github.com/user-attachments/assets/6adfc518-8d37-41e2-8c24-6cea256fb133" />


## Core Modules

| Module | Responsibility |
|---------|----------------|
| Authentication | Login, registration, JWT, RBAC |
| Membership | Member lifecycle |
| User Profile | Addresses and profile |
| Catalog | Products, collections |
| Inventory | Stock management |
| Cart | Shopping cart |
| Checkout | Checkout validation |
| Orders | Order lifecycle |
| Wallet | Galo Chips |
| Rewards | Loyalty rules |
| CMS | Website content |
| Media | Assets |
| Notifications | Email & Push |

## Architectural Decision

A modular monolith was selected over microservices because the expected product catalog, initial engineering team size, and deployment complexity do not justify distributed services. The module boundaries are intentionally designed to allow future extraction into independent services if platform scale demands it.

---

# 5. Infrastructure & Deployment

## Deployment Strategy

The GALORII platform is deployed on AWS using a horizontally scalable, cloud-native architecture. Client requests from the website, mobile applications, and administrative portal are routed through Cloudflare, which provides DNS management, TLS termination, content delivery (CDN), and Web Application Firewall (WAF) protection.

Traffic is then forwarded to an AWS Application Load Balancer (ALB), which distributes requests across multiple stateless NestJS application instances running on Amazon ECS Fargate. Because application instances are stateless, additional containers can be provisioned automatically as traffic increases without affecting user sessions or request routing.

Application data is persisted in Amazon RDS PostgreSQL, while Redis is used for distributed caching, rate limiting, and temporary application state. Static assets such as product images and media are stored in Amazon S3. Asynchronous operations—including notification delivery, email processing, and future background workloads—are handled through BullMQ.

The infrastructure is designed to support incremental horizontal scaling while keeping operational complexity low during the initial phases of the platform.

---

## Infrastructure Architecture

<img width="6840" height="3588" alt="deployment" src="https://github.com/user-attachments/assets/c70089c9-c266-4c30-881b-daef037b0013" />



---

## Infrastructure Stack

| Layer | Technology |
|--------|------------|
| CDN & Edge Security | Cloudflare |
| Load Balancing | AWS Application Load Balancer |
| Compute | Amazon ECS Fargate |
| Backend Framework | NestJS |
| Primary Database | Amazon RDS PostgreSQL |
| Cache | Redis |
| Object Storage | Amazon S3 |
| Background Processing | BullMQ |
| Push Notifications | AWS SNS |
| Transactional Email | AWS SES |
| Payment Gateway | Stripe |

---

## Scaling Strategy

The platform is designed around stateless application instances, enabling horizontal scaling by simply increasing the number of running containers behind the load balancer.

Key scalability characteristics include:

- Stateless API containers for horizontal scaling
- Redis-backed caching to reduce database load
- Asynchronous background processing using BullMQ
- PostgreSQL read replicas for read-heavy workloads
- Cloudflare CDN for global static asset delivery
- Amazon S3 for highly scalable object storage

This architecture comfortably supports the initial platform launch while providing a clear migration path toward a distributed service architecture if future business growth requires it.
---

# 6. Core Business Flows

The following sequence diagrams illustrate the primary business workflows implemented within the GALORII platform. These workflows represent the interactions between the core application modules and external integrations required to support membership onboarding, order processing, and the Galo Chips loyalty ecosystem.

---

## 6.1 Membership Flow

The membership onboarding process begins when a user successfully registers an account. Upon successful authentication, the platform automatically provisions the user's membership profile and initializes an empty Galo Wallet. Finally, a welcome notification is dispatched, completing the onboarding process.

```mermaid
sequenceDiagram

actor User

participant API as REST API
participant Auth
participant Membership
participant Wallet
participant Notification

User->>API: Register Account

API->>Auth: Create User

Auth-->>API: User Created

API->>Membership: Create Membership

Membership-->>API: Membership Activated

API->>Wallet: Initialize Wallet

Wallet-->>API: Wallet Created

API->>Notification: Send Welcome Notification

Notification-->>User: Welcome Email / Push Notification

API-->>User: Registration Successful
````

---

## 6.2 Checkout Flow

The checkout workflow validates the customer's membership, optionally redeems available Galo Chips, processes payment through Stripe, creates the order, updates inventory, and finally dispatches an order confirmation notification.

```mermaid
sequenceDiagram

actor User

participant API as REST API
participant Cart
participant Checkout
participant Membership
participant Wallet
participant Stripe
participant Orders
participant Inventory
participant Notification

User->>API: Proceed to Checkout

API->>Cart: Retrieve Cart

Cart-->>API: Cart Items

API->>Membership: Validate Membership

Membership-->>API: Membership Valid

API->>Wallet: Redeem Galo Chips (Optional)

Wallet-->>API: Redemption Confirmed

API->>Stripe: Create Payment Intent

Stripe-->>API: Payment Successful

API->>Orders: Create Order

Orders->>Inventory: Reserve / Deduct Inventory

Inventory-->>Orders: Inventory Updated

Orders->>Notification: Order Confirmation

Notification-->>User: Email / Push Notification

Orders-->>API: Order Created

API-->>User: Checkout Successful
```

---

## 6.3 Wallet Flow

The Galo Wallet follows an immutable ledger architecture. Every credit or debit operation creates a new transaction record rather than modifying the wallet balance directly. The current wallet balance is derived from the transaction ledger, providing complete auditability and simplifying future reconciliation, refunds, and reporting.

```mermaid
sequenceDiagram

actor User

participant API as REST API
participant Wallet
participant Ledger as Wallet Ledger
participant Rewards

User->>API: Earn / Spend Galo Chips

API->>Wallet: Validate Transaction

Wallet->>Ledger: Create Ledger Entry

Ledger-->>Wallet: Transaction Recorded

alt Reward Transaction

Wallet->>Rewards: Apply Reward Rules

Rewards-->>Wallet: Reward Calculated

end

Wallet->>Wallet: Recalculate Current Balance

Wallet-->>API: Updated Wallet Balance

API-->>User: Wallet Updated
```

---

## 6.4 Purchase Reward Flow

Upon successful order completion, the platform evaluates applicable reward rules and credits eligible Galo Chips to the customer's wallet. This process is independent of checkout and ensures that loyalty rewards remain configurable without affecting the order lifecycle.

```mermaid
sequenceDiagram

actor User

participant Orders
participant Rewards
participant Wallet
participant Notification

User->>Orders: Order Completed

Orders->>Rewards: Calculate Earned Chips

Rewards->>Wallet: Credit Wallet

Wallet-->>Rewards: Wallet Updated

Rewards->>Notification: Reward Notification

Notification-->>User: Galo Chips Credited
```

---

# 7. V1 Database Design

## Overview

The GALORII data model is designed around stable business entities while allowing business rules and platform behavior to evolve within the application layer. The schema prioritizes data integrity, maintainability, and future extensibility without introducing unnecessary complexity during the initial platform release.

Rather than embedding business logic directly into the database through rigid enums or excessive normalization, configurable behaviors such as membership benefits, notification metadata, and product attributes are represented using flexible configuration entities and JSON-based metadata where appropriate. This approach minimizes future schema migrations while preserving relational consistency for core business data.

The data model is organized into four primary aggregates:

- **Identity** – Users, Addresses, Memberships
- **Commerce** – Collections, Categories, Products, Variants, Inventory, Cart, Orders and Payments
- **Wallet** – Wallets and immutable Wallet Transactions
- **Content** – CMS Pages, Media Assets and Notifications

Key architectural considerations include:

- Immutable wallet ledger for complete financial auditability
- Variant-based inventory management
- Snapshot-based order items to preserve historical purchase data
- Configurable membership tiers and platform metadata
- Flexible product attributes using JSONB
- Normalized relationships for core business entities

The following Entity Relationship Diagram (ERD) represents the proposed Version 1 database structure and serves as the foundation for the initial implementation. The schema is expected to evolve alongside the platform as new business requirements emerge while preserving the core architectural principles established in this document.

<img width="2486" height="1944" alt="erdiagram" src="https://github.com/user-attachments/assets/1a6cbfde-298b-4a0f-bb63-060b25f6cd0b" />

---

# 8. Design Decisions & Future Scalability

## Key Architectural Decisions

• Modular Monolith was selected to reduce operational complexity while maintaining clear module boundaries for future service extraction.

• PostgreSQL was selected as the primary relational database because of its ACID compliance, mature ecosystem, and JSONB support for configurable business data.

• Redis is used for caching and temporary application state to reduce database load and improve response times.

• BullMQ handles asynchronous processing such as notifications and future background workloads.

• Amazon S3 stores product media and static assets independently of application servers.

## Future Evolution

The architecture is intentionally designed to evolve incrementally.

Potential future enhancements include:

- Wallet extraction as an independent service
- Dedicated search service if catalog growth requires it
- NFC authentication
- Virtual GALORII
- AI Stylist
- Private GALORII
- Analytics pipeline
- Read replicas and multi-region deployment

## Conclusion

This architecture establishes a scalable, maintainable foundation for the GALORII platform while avoiding unnecessary operational complexity. It supports the current business requirements and provides clear expansion paths for future capabilities without requiring major architectural redesign.

---

# Appendix A — Assumptions

This document represents the proposed Version 1 architecture based on the current understanding of business requirements.

The architecture is intended to serve as a technical blueprint rather than a fixed implementation specification. During development, individual components, entities, and workflows may be refined to accommodate evolving business requirements, operational constraints, and implementation findings while preserving the overall architectural direction.
