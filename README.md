# SkyLink — Airline Reservation System API

A production-ready REST API powering a full-stack airline reservation platform. Handles the complete flight booking lifecycle, real-time payment processing via PayMongo, ML-powered revenue forecasting and demand analytics, and a full admin management suite — built with FastAPI, async PostgreSQL, and Redis.

🌐 **Live API:** [skylink-api.vercel.app](https://skylink-api.vercel.app)  
🎥 **Demo:** [Watch on Google Drive](https://drive.google.com/your-link-here)  
💻 **Frontend Repo:** [skylink-frontend](https://github.com/your-username/skylink-frontend)

---

## Tech Stack

| Layer | Tech |
|-------|------|
| Framework | FastAPI + Python 3.11 |
| Database | PostgreSQL (Supabase) + SQLAlchemy 2 (async) |
| Migrations | Alembic |
| Caching | Redis |
| Auth | JWT + Google OAuth2 + bcrypt |
| Payments | PayMongo |
| Email | FastAPI-Mail (SMTP) |
| ML | scikit-learn |
| Rate Limiting | SlowAPI |
| Server | Uvicorn (ASGI) |
| Containerization | Docker + Docker Compose |
| Testing | pytest |
| Linting | Ruff |

---

## Key Features

**Flight Management**
- Async flight search with Redis caching — cache hit serves results instantly, cache invalidated automatically on any flight mutation
- Full CRUD for flights with per-seat-class pricing tied to aircraft configuration
- Duplicate flight number detection and origin/destination validation

**Booking Lifecycle**
- Create, view, reschedule, and cancel bookings
- Seat availability tracked per cabin class per flight
- Bookings with existing records are protected from accidental flight deletion

**Payments**
- PayMongo integration supporting card, GCash, PayMaya, and GrabPay
- Payment intent creation and status retrieval
- Async HTTP client (httpx) for non-blocking payment gateway calls

**Authentication**
- JWT-based auth with configurable expiry
- Google OAuth2 login
- Email OTP verification, forgot password, and reset password flows
- Login attempt tracking and bcrypt password hashing

**ML Analytics (Admin)**
- Revenue forecasting up to 12 months ahead
- Flight demand forecasting
- Cancellation risk scoring per booking
- Revenue anomaly detection
- Dynamic pricing suggestions per flight

**Admin Suite**
- Dashboard KPIs and system overview
- Full CRUD for flights, aircraft, airports, and promotions
- Booking and user management
- Revenue and booking reports

**Infrastructure**
- Row Level Security enforced at the database level via Supabase
- Rate limiting per endpoint via SlowAPI
- CORS and trusted host middleware
- Fully async — SQLAlchemy 2 + asyncpg throughout
- API docs available at `/docs` in debug mode only

---

## API Overview

Base URL: `/api/v1`

| Domain | Endpoints |
|--------|-----------|
| Auth | Register, login, Google OAuth, OTP verify, forgot/reset password |
| Flights | Search with filters, get by ID |
| Bookings | Create, list, get, reschedule, cancel |
| Payments | Create payment intent, retrieve status |
| Promotions | List active promotions |
| Airports | List public airports |
| PNR | Check booking status by reference (`/api/pnr/status`) |
| Admin — Flights | Full CRUD + seat pricing |
| Admin — Aircraft | Full CRUD |
| Admin — Airports | Full CRUD |
| Admin — Bookings | View and manage all bookings |
| Admin — Promotions | Full CRUD |
| Admin — Users | View and manage all users |
| Admin — Dashboard | KPIs and system overview |
| Admin — Reports | Revenue, bookings, cancellation rate |
| Admin — ML | Forecasting, anomaly detection, pricing suggestions |

---

## Database

- **PostgreSQL** via Supabase with Row Level Security enforced at the DB level
- **Alembic** for versioned migrations
- Key tables: users, flights, aircraft, aircraft seats, airports, bookings, payments, promotions, login attempts
- Async queries via SQLAlchemy 2 + asyncpg

---

## Local Setup

### Prerequisites
- Python 3.11
- PostgreSQL or Supabase account
- Redis

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/your-username/skylink-api.git
cd skylink-api

# 2. Create and activate virtual environment
python3.11 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up environment variables
cp .env.example .env
# Fill in your values in .env

# 5. Run database migrations
alembic upgrade head

# 6. Start the server
uvicorn app.main:app --reload
```

API runs at `http://localhost:8000`. Docs at `/docs` when `DEBUG=true`.

---

## Docker Setup

```bash
cp .env.example .env
docker compose up --build
```

Starts the API, runs migrations automatically, and connects to Redis.

```bash
# Stop
docker compose down

# Logs
docker compose logs -f api

# Manual migration
docker compose exec api alembic upgrade head
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string |
| `REDIS_URL` | Redis connection URL |
| `JWT_SECRET_KEY` | Secret key for JWT signing |
| `JWT_ALGORITHM` | JWT algorithm (default: HS256) |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Token expiry in minutes |
| `FRONTEND_URL` | Allowed frontend origin |
| `ALLOWED_ORIGINS` | Comma-separated CORS origins |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_KEY` | Supabase anon or service key |
| `GOOGLE_CLIENT_ID` | Google OAuth2 client ID |
| `GOOGLE_CLIENT_SECRET` | Google OAuth2 client secret |
| `MAIL_USERNAME` | SMTP username |
| `MAIL_PASSWORD` | SMTP password |
| `MAIL_FROM` | Sender email address |
| `MAIL_SERVER` | SMTP server (default: smtp.gmail.com) |
| `PAYMONGO_SECRET_KEY` | PayMongo secret key |
| `PAYMONGO_PUBLIC_KEY` | PayMongo public key |
| `PAYMONGO_WEBHOOK_SECRET` | PayMongo webhook secret |
| `DEBUG` | Enables `/docs` and debug mode |

> Never commit your `.env` file.

---

## Running Tests

```bash
pytest
```

---

## License

For academic purposes only — SkyLink Airline Reservation System.