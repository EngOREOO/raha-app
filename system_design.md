
# Service Marketplace App – Complete System Design & Flows

## Overview
This document describes the full architecture and user flows for a **service booking marketplace app** similar to:
- najdah Company
- raha Services
- mueen Services
- saed-services

The system includes:
- User mobile app
- Worker mobile app
- Admin dashboard
- Backend APIs
- Payment integrations
- Real‑time tracking
- Chat system

---

# 1. App Main Flow

```mermaid
flowchart TD
A[User Opens App] --> B[Splash Screen]
B --> C[Introduction Screens]
C --> D[Select Language]
D --> E{Authenticated?}

E -- No --> F[Register]
E -- Yes --> G[Login]

F --> H[Enter User Data]
H --> I[OTP Verification]
I --> J[Home Screen]

G --> J
```

---

# 2. Home Screen Structure

```mermaid
flowchart TD
A[Home Screen]

A --> B[Main Services]
A --> C[Quick Booking]
A --> D[Offers & Packages]
A --> E[Upcoming Visits]
A --> F[User Profile]

B --> B1[Home Cleaning]
B --> B2[Housemaid]
B --> B3[Private Driver]
B --> B4[Personal Assistant]
B --> B5[Event Hostesses]
```

---

# 3. User Booking Flow

```mermaid
flowchart TD
A[Select Service] --> B[Choose Service Type]

B --> C1[Hourly Service]
B --> C2[Visit Package]
B --> C3[Stay in Service]
B --> C4[Event Service]

C1 --> D[Set Service Details]
C2 --> D
C3 --> D
C4 --> D

D --> E[Worker Selection]

E --> F[Add Address]

F --> G[Review Booking]

G --> H[Payment]

H --> I[Booking Confirmed]

I --> J[Track Worker]

J --> K[Service Completed]

K --> L[Rating & Review]
```

---

# 4. Booking Lifecycle

```mermaid
flowchart TD
A[Booking Created] --> B[Worker Assignment]

B --> C[Worker Accepts]

C --> D[Worker On The Way]

D --> E[Worker Arrived]

E --> F[Service Started]

F --> G[Service Completed]

G --> H[Customer Rating]
```

---

# 5. Worker Assignment Logic

```mermaid
flowchart TD
A[Booking Created] --> B{Auto Assign Enabled?}

B -- Yes --> C[Find Nearest Available Worker]

B -- No --> D[Admin Manual Assignment]

C --> E[Send Job Request]

E --> F{Worker Accepts?}

F -- Yes --> G[Worker Assigned]

F -- No --> C
```

---

# 6. Notification System

```mermaid
flowchart TD
A[Booking Event] --> B[Notification Service]

B --> C[Push Notification]
B --> D[SMS]
B --> E[Email]

C --> F[User Device]
D --> F
E --> F
```

---

# 7. Chat System

```mermaid
flowchart TD
A[User] --> B[Chat Server]

C[Support Agent] --> B

B --> D[Message Queue]

D --> E[Realtime Delivery]
```

---

# 8. System Architecture

```mermaid
flowchart TD
A[Mobile App]

A --> B[API Gateway]

B --> C1[Auth Service]
B --> C2[Booking Service]
B --> C3[Payment Service]
B --> C4[Notification Service]
B --> C5[Chat Service]

C1 --> D[(Database)]
C2 --> D
C3 --> D
C4 --> D
C5 --> D
```

---

# 9. Microservices Architecture

```
Mobile Apps
│
├── User App
├── Worker App
└── Admin Dashboard
      │
      ▼
API Gateway
      │
      ├── Authentication Service
      ├── Booking Service
      ├── Worker Management Service
      ├── Payment Service
      ├── Notification Service
      ├── Chat Service
      └── Analytics Service
```

---

# 10. Database Schema

## Users

| Field | Type |
|-----|------|
id | UUID |
name | string |
phone | string |
email | string |
password | string |
created_at | datetime |

---

## Workers

| Field | Type |
|-----|------|
id | UUID |
name | string |
nationality | string |
experience | number |
rating | float |
languages | string |
status | active/inactive |

---

## Bookings

| Field | Type |
|-----|------|
id | UUID |
user_id | UUID |
worker_id | UUID |
service_type | string |
date | datetime |
status | string |
price | decimal |

---

## Payments

| Field | Type |
|-----|------|
id | UUID |
booking_id | UUID |
amount | decimal |
method | string |
status | string |

---

## Reviews

| Field | Type |
|-----|------|
id | UUID |
booking_id | UUID |
rating | integer |
comment | text |

---

# 11. API Endpoints

## Authentication

```
POST /auth/register
POST /auth/login
POST /auth/verify-otp
POST /auth/forgot-password
```

---

## Users

```
GET /users/profile
PUT /users/profile
GET /users/bookings
```

---

## Services

```
GET /services
GET /services/{id}
```

---

## Bookings

```
POST /bookings
GET /bookings/{id}
PUT /bookings/reschedule
PUT /bookings/cancel
```

---

## Workers

```
GET /workers
GET /workers/{id}
```

---

## Payments

```
POST /payments/create
POST /payments/confirm
GET /payments/history
```

---

# 12. Worker App Flow

```mermaid
flowchart TD
A[Worker Login] --> B[View Available Jobs]

B --> C{Accept Job?}

C -- Yes --> D[Navigate To Location]

D --> E[Start Service]

E --> F[Complete Service]

F --> G[Receive Payment]
```

---

# 13. Admin Panel Flow

```mermaid
flowchart TD
A[Admin Login] --> B[Dashboard]

B --> C[Users Management]
B --> D[Workers Management]
B --> E[Bookings Management]
B --> F[Payments]
B --> G[Promotions]
```

---

# 14. Security Layer

- Data encryption
- Secure payment gateway
- JWT authentication
- Role based access control
- Fraud detection

---

# 15. Deployment Architecture

```
Mobile Apps
   │
Cloud CDN
   │
API Gateway
   │
Kubernetes Cluster
   │
Microservices
   │
Managed Database
   │
Redis Cache
```

---

# 16. Optional Advanced Systems

## Loyalty System
- Earn points per booking
- Redeem points for discounts

## Subscription System
- Monthly cleaning plans
- Visit packages

## Analytics System
- Booking trends
- Worker performance
- Revenue tracking

---

# End of Document
