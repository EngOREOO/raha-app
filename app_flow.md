
# Service App – System Flow & User Flow Documentation

## 1. App Main Flow (System Flow)

```
Start
  │
  ▼
Open App
  │
  ▼
Splash Screen
  │
  ▼
Introduction Screens
  │
  ▼
Select Language
(Arabic / English)
  │
  ▼
Authentication
  │
  ├── Login
  │       │
  │       ▼
  │    Home Screen
  │
  └── Register
          │
          ▼
     Enter User Data
     (Name / Phone / Email / Password)
          │
          ▼
      OTP Verification
          │
          ▼
       Home Screen
```

---

# 2. Home Screen Flow

```
Home Screen
   │
   ├── Main Services
   │       │
   │       ├ Home Cleaning
   │       ├ Housemaid
   │       ├ Private Driver
   │       ├ Personal Assistant
   │       └ Event Hostesses
   │
   ├── Quick Booking
   │
   ├── Offers & Packages
   │
   ├── Upcoming Visits
   │
   └── Profile
```

---

# 3. User Flow (User Journey)

```
User Opens App
     │
     ▼
Select Service
     │
     ▼
Choose Service Type
     │
     ├ Hourly Service
     ├ Visit Package
     ├ Stay-in Service
     └ Event Service
     │
     ▼
Set Service Details
     │
     ├ Number of Hours
     ├ Number of Workers
     ├ Date
     └ Time
     │
     ▼
Worker Selection
     │
     ├ View Worker Profiles
     ├ Filter (Nationality / Rating / Price)
     └ Select Worker
     │
     ▼
Add Address
     │
     ├ City
     ├ District
     ├ Street
     └ Map Location
     │
     ▼
Review Booking
     │
     ├ Service Details
     ├ Worker
     ├ Date & Time
     └ Price
     │
     ▼
Payment
     │
     ├ Credit Card
     ├ Apple Pay
     ├ Mada
     ├ SADAD
     └ Wallet
     │
     ▼
Booking Confirmed
     │
     ▼
Tracking Worker
     │
     ├ On The Way
     ├ Arrived
     ├ In Service
     └ Completed
     │
     ▼
Rating & Review
```

---

# 4. Booking Detailed Flow

```
Choose Service
     │
     ▼
Select Service Type
     │
     ▼
Choose Worker
     │
     ▼
Select Date
     │
     ▼
Select Time
     │
     ▼
Select Visits / Duration
     │
     ▼
Confirm Address
     │
     ▼
Review Order
     │
     ▼
Payment
     │
     ▼
Order Created
     │
     ▼
Worker Assigned
     │
     ▼
Worker On The Way
     │
     ▼
Service Started
     │
     ▼
Service Completed
     │
     ▼
User Rating
```

---

# 5. Worker Assignment Flow

```
Booking Created
      │
      ▼
Check Available Workers
      │
      ├ Manual Assignment (Admin)
      │
      └ Auto Assignment (System)
              │
              ▼
        Worker Accepts Job
              │
              ▼
        Worker Goes To Location
```

---

# 6. Notification Flow

```
Booking Created
     │
     ▼
Send Notification
     │
     ├ Booking Confirmed
     ├ Worker Assigned
     ├ Worker On The Way
     ├ Worker Arrived
     └ Service Completed
```

---

# 7. Admin Flow

```
Admin Login
     │
     ▼
Dashboard
     │
     ├ Users Management
     ├ Workers Management
     ├ Bookings Management
     ├ Payments
     ├ Promotions
     └ Reports
```

---

# 8. System Architecture

```
Mobile App
   │
   ▼
API Gateway
   │
   ▼
Backend Server
   │
   ├ Authentication Service
   ├ Booking Service
   ├ Payment Service
   ├ Notification Service
   └ Chat Service
   │
   ▼
Database
   │
   ├ Users
   ├ Workers
   ├ Bookings
   ├ Payments
   └ Reviews
```
