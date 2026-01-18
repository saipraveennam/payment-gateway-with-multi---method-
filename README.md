# 🚀 Payment Gateway with Multi-Method Processing and Hosted Checkout

This repository contains a full-stack **payment gateway system** inspired by modern fintech platforms such as Stripe and Razorpay.
The system enables merchants to create payment orders via API and allows customers to complete payments through a **hosted checkout page** using **UPI or Card** payment methods.

The project focuses on **backend system design, payment validation logic, state machine handling, and Dockerized deployment**, making it suitable for fintech and e-commerce use cases.

---

## 📌 Project Overview

The payment gateway supports the following flow:

1. Merchant authenticates using an API key and secret
2. Merchant creates an order using REST APIs
3. Customer completes payment through hosted checkout
4. System validates payment details and simulates bank processing
5. Payment transitions from `processing` → `success` / `failed`
6. Merchant dashboard displays real-time transaction data

---

## 🏗️ Architecture Overview

### High-Level Architecture

```
Client / Merchant
(Postman / Dashboard / Checkout)
            |
            v
Backend API (Port 8000)
            |
            v
PostgreSQL Database (Port 5432)

Frontend Applications:
- Merchant Dashboard (Port 3000)
- Hosted Checkout Page (Port 3001)
```

### Key Components

* **Backend API**

  * Authentication, order creation, payment processing
  * Payment lifecycle state machine
* **PostgreSQL Database**

  * Stores merchants, orders, and payments
* **Merchant Dashboard**

  * Displays API credentials and transaction statistics
* **Hosted Checkout Page**

  * Customer-facing payment interface
* **Docker Compose**

  * Single-command service orchestration

---

## 🧰 Technology Stack

| Layer            | Technology             |
| ---------------- | ---------------------- |
| Backend          | FastAPI / Node.js      |
| Frontend         | React                  |
| Database         | PostgreSQL             |
| Containerization | Docker, Docker Compose |
| API Testing      | Postman                |

---

## 📂 Project Structure

```
payment-gateway-multi-method/
├── docker-compose.yml
├── README.md
├── .gitignore
├── backend/
│   ├── Dockerfile
│   └── source code
├── frontend/
│   ├── Dockerfile
│   └── source code
└── checkout-page/
    ├── Dockerfile
    └── source code
```

---

## ⚙️ Environment Configuration

Create a `.env` file or rely on Docker defaults:

```
DATABASE_URL=postgresql://gateway_user:gateway_pass@postgres:5432/payment_gateway
PORT=8000

TEST_MERCHANT_EMAIL=test@example.com
TEST_API_KEY=key_test_abc123
TEST_API_SECRET=secret_test_xyz789

UPI_SUCCESS_RATE=0.90
CARD_SUCCESS_RATE=0.95
PROCESSING_DELAY_MIN=5000
PROCESSING_DELAY_MAX=10000

TEST_MODE=false
TEST_PAYMENT_SUCCESS=true
TEST_PROCESSING_DELAY=1000
```

---

## ▶️ Setup Instructions

### Prerequisites

* Docker Desktop
* Git

---

### Clone Repository

```
git clone https://github.com/Santhoshi003/payment-gateway-multi-method.git
cd payment-gateway-multi-method
```

---

### Start Application

```
docker compose up -d --build
```

This starts:

* PostgreSQL database
* Backend API
* Merchant dashboard
* Hosted checkout page

---

### ✅ Health Check

```
http://localhost:8000/health
```

Confirms that the API and database are operational.

---

## 🧪 Test Merchant (Auto-Seeded)

```
GET /api/v1/test/merchant
```

Credentials:

```
API Key: key_test_abc123
API Secret: secret_test_xyz789
```

---

## 🔌 API Usage

### Create Order

```
POST /api/v1/orders
```

Headers:

```
X-Api-Key: key_test_abc123
X-Api-Secret: secret_test_xyz789
```

Body:

```
{
  "amount": 50000,
  "currency": "INR",
  "receipt": "receipt_001"
}
```

---

### Create Payment (UPI)

```
{
  "order_id": "order_xxxxxxxxxxxxxxxx",
  "method": "upi",
  "vpa": "user@paytm"
}
```

---

### Create Payment (Card)

```
{
  "order_id": "order_xxxxxxxxxxxxxxxx",
  "method": "card",
  "card": {
    "number": "4111111111111111",
    "expiry_month": "12",
    "expiry_year": "2026",
    "cvv": "123",
    "holder_name": "John Doe"
  }
}
```

---

## 🖥️ Frontend Applications

### Merchant Dashboard

```
http://localhost:3000
```

Provides:

* API credentials
* Total transactions
* Total successful amount
* Success rate
* Transaction history

---

### 🧾 Hosted Checkout Page

```
http://localhost:3001/checkout?order_id=ORDER_ID
```

Flow:

* Order summary display
* UPI / Card selection
* Processing state
* Success or failure result

---

## 🔄 Reset Database (Fresh Start)

To reset all transactions before demos or recordings:

```
docker compose down -v
docker compose up -d --build
```

---

## 🎥 Demo Video

A complete walkthrough video is provided, demonstrating the end-to-end functionality of the payment gateway system, including:

Application startup using Docker

Health check verification

Test merchant validation

Order creation via API

Hosted checkout flow (UPI and Card payments)

Payment processing and status transitions

Real-time updates on the merchant dashboard

📹 Demo Video Link:
https://drive.google.com/file/d/1LHdiQhF1vBEIKtgY0skVR4kAONA5ALeP/view?usp=drive_link

---

## 🔐 Security Considerations

* Full card numbers and CVV are never stored
* Only card network and last four digits are persisted
* All merchant APIs require authentication
* Input validation is enforced for all payment methods

---

## 👤 Author

**A. Santhoshi**
GitHub: [https://github.com/Santhoshi003](https://github.com/Santhoshi003)
