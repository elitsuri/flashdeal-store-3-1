# flashdeal-store-3

> FlashDeal Store 3: Flash sale platform with countdown timers and inventory control

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
PHP, Laravel, MySQL, Stripe

## 🏗️ Architecture
Three-tier architecture: PHP, Laravel backend, native frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/flashdeal-store-3
cd flashdeal-store-3

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
