🚀 Payment Gateway with Multi-Method Processing and Hosted Checkout
This repository features a complete full-stack payment gateway platform modeled after leading fintech services like Stripe and Razorpay.
Merchants generate payment orders through APIs, while customers finalize transactions on a hosted checkout interface supporting UPI or Card options.

The implementation emphasizes backend architecture, payment verification mechanisms, state management flows, and containerized deployment, ideal for fintech and online commerce applications.

📌 Project Overview
The payment gateway follows this sequence:

Merchant verifies identity with API key and secret

Merchant generates order through REST endpoints

Customer processes payment on hosted checkout

System checks payment info and emulates bank approval

Payment moves from processing → success / failed

Merchant panel shows live transaction updates

🏗️ Architecture Overview
High-Level Architecture
text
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
Key Components
Backend API

Handles authentication, order generation, payment flows

Manages payment state transitions

PostgreSQL Database

Maintains merchants, orders, payments data

Merchant Dashboard

Shows API keys and transaction metrics

Hosted Checkout Page

User payment interface

Docker Compose

Orchestrates all services with one command

🧰 Technology Stack
Layer	Technology
Backend	FastAPI / Node.js
Frontend	React
Database	PostgreSQL
Containerization	Docker, Docker Compose
API Testing	Postman
📂 Project Structure
text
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
⚙️ Environment Configuration
Set up .env file or use Docker defaults:

text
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
▶️ Setup Instructions
Prerequisites
Docker Desktop

Git

Clone Repository
text
git clone https://github.com/saipraveennam/payment-gateway-multi-method.git
cd payment-gateway-multi-method
Start Application
text
docker compose up -d --build
This launches:

PostgreSQL database

Backend API

Merchant dashboard

Hosted checkout page

✅ Health Check
text
http://localhost:8000/health
Verifies API and database status.

🧪 Test Merchant (Auto-Seeded)
text
GET /api/v1/test/merchant
Credentials:

text
API Key: key_test_abc123
API Secret: secret_test_xyz789
🔌 API Usage
Create Order
text
POST /api/v1/orders
Headers:

text
X-Api-Key: key_test_abc123
X-Api-Secret: secret_test_xyz789
Body:

text
{
  "amount": 50000,
  "currency": "INR",
  "receipt": "receipt_001"
}
Create Payment (UPI)
text
{
  "order_id": "order_xxxxxxxxxxxxxxxx",
  "method": "upi",
  "vpa": "user@paytm"
}
Create Payment (Card)
text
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
🖥️ Frontend Applications
Merchant Dashboard
text
http://localhost:3000
Offers:

API credentials

Total transactions

Total successful amount

Success rate

Transaction history

🧾 Hosted Checkout Page
text
http://localhost:3001/checkout?order_id=ORDER_ID
Sequence:

Order details view

UPI / Card choice

Processing indicator

Success or failure outcome

🔄 Reset Database (Fresh Start)
Reset transactions for demos:

text
docker compose down -v
docker compose up -d --build
🎥 Demo Video
Full demo video covers end-to-end operations:

Docker startup

Health verification

Test merchant check

API order creation

Checkout flows (UPI/Card)

Status updates

Dashboard refreshes

📹 Demo Video Link:
https://drive.google.com/file/d/1LHdiQhF1vBEIKtgY0skVR4kAONA5ALeP/view?usp=drive_link

🔐 Security Considerations
Card numbers and CVV not stored fully

Only network and last four digits saved

Merchant APIs need authentication

Payment inputs validated strictly

👤 Author
Sai Praveen
GitHub: https://github.com/saipraveennam
