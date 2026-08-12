# Setup Guide - OutreachAI & CryptoBot

## Prerequisites

### 1. Install PostgreSQL
**Windows:**
Download from: https://www.postgresql.org/download/windows/
- During installation, remember your postgres user password
- Default port: 5432

**Or use Docker (easier):**
```bash
docker run -d \
  --name cryptobot-postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=cryptobot \
  -p 5432:5432 \
  postgres:15
```

### 2. Node.js & pnpm
Already installed ✓

---

## Quick Start

### 1. Database Setup

**Option A: Local PostgreSQL**
```bash
# Create database
psql -U postgres
CREATE DATABASE cryptobot;
\q
```

**Option B: Docker PostgreSQL**
```bash
docker run -d \
  --name cryptobot-postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=cryptobot \
  -p 5432:5432 \
  postgres:15
```

**Option C: Use a cloud database (recommended for demo)**
- Neon.tech (free tier): https://neon.tech
- Supabase (free tier): https://supabase.com
- Railway (free tier): https://railway.app

After creating, copy the connection string and update `.env`:
```
DATABASE_URL=postgresql://user:password@host:5432/database
```

### 2. Install Dependencies
```bash
cd "C:\Users\charl\1TRADING_APP_MOTHERSHIP(2)\Algo-Trade-Hub"
pnpm install
```

### 3. Run Database Migration
```bash
# This creates all tables including the new password field
cd lib/db
pnpm push
```

### 4. Start Backend Server
```bash
cd artifacts/api-server
pnpm dev
```

Backend will run on: http://localhost:5000

### 5. Start Frontend (OutreachAI)
```bash
# In a new terminal
cd artifacts/outreach-ai
pnpm dev
```

Frontend will run on: http://localhost:5173

### 6. Start Frontend (CryptoBot)
```bash
# In a new terminal
cd artifacts/cryptobot
pnpm dev
```

Frontend will run on: http://localhost:5174

---

## Testing Checklist

### Phase 1: Backend Testing

#### Test 1: Server Starts
```bash
cd artifacts/api-server
pnpm dev
```
**Expected**: Server starts on port 5000 without errors

#### Test 2: Database Connection
```bash
curl http://localhost:5000/api/health
```
**Expected**: `{"status":"ok"}`

#### Test 3: Markets Endpoint (CryptoBot)
```bash
curl http://localhost:5000/api/markets
```
**Expected**: JSON array with BTC/USDT, ETH/USDT prices

---

### Phase 2: OutreachAI Testing

#### Test 4: Signup Flow
1. Open http://localhost:5173/signup
2. Fill in:
   - Name: Test User
   - Email: test@example.com
   - Password: testpass123
   - Company: Test Corp
3. Click "Sign Up"

**Expected**: Redirects to /campaigns, shows empty campaign list

#### Test 5: Login Flow
1. Open http://localhost:5173/login
2. Login with test@example.com / testpass123
3. Click "Login"

**Expected**: Redirects to /campaigns dashboard

#### Test 6: Create Campaign
1. From dashboard, click "New Campaign"
2. Fill in:
   - Name: Test Campaign
   - Subject: Hello {{firstName}}
   - Content: Hi there!
3. Save

**Expected**: Campaign appears in list

#### Test 7: Authentication Works
1. Logout
2. Try accessing /campaigns directly
**Expected**: Redirects to /login

---

### Phase 3: CryptoBot Testing

#### Test 8: Real Price Streaming
Open browser console, run:
```javascript
const ws = new WebSocket('ws://localhost:5000/api/ws');
ws.onmessage = (e) => console.log(JSON.parse(e.data));
```
**Expected**: Real prices from Binance every 2 seconds

#### Test 9: Connect Exchange (No API Keys)
```bash
curl -X POST http://localhost:5000/api/exchanges \
  -H "Content-Type: application/json" \
  -d '{"name":"binance"}'
```
**Expected**: Success response (balance will be 0 without API keys)

#### Test 10: Run Backtest with Real Data
```bash
curl -X POST http://localhost:5000/api/backtests \
  -H "Content-Type: application/json" \
  -d '{
    "symbol": "BTC/USDT",
    "startDate": "2024-01-01",
    "endDate": "2024-01-31",
    "initialCapital": 10000
  }'
```
**Expected**: Real metrics from historical Binance data

#### Test 11: Paper Trading
1. Open http://localhost:5174
2. Create paper account
3. Create paper bot with MA crossover strategy
4. Start bot
5. Watch it trade on real prices

**Expected**: Bot executes trades based on real market data

---

## Known Issues & Fixes

### Issue 1: Lead Scoring Returns Random Values
**File**: `artifacts/api-server/src/routes/leads.ts`
**Status**: ❌ FAKE - needs ML model or scoring algorithm
**Fix Required**: Implement real scoring based on engagement, demographics

### Issue 2: PostgreSQL Not Installed
**Solution**: Use Docker or cloud database (Neon.tech recommended)

### Issue 3: SMTP Not Configured
**File**: `.env`
**Solution**: Add real SMTP credentials:
```
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-specific-password
```

---

## Environment Variables

Copy `.env` file and update:

```bash
# Database (REQUIRED)
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/cryptobot

# JWT (REQUIRED for OutreachAI)
JWT_SECRET=change-this-to-a-long-random-string
JWT_EXPIRES_IN=7d

# Server
PORT=5000
NODE_ENV=development

# Email (OPTIONAL - for testing OutreachAI campaigns)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password

# Exchange APIs (OPTIONAL - for real trading)
# BINANCE_API_KEY=
# BINANCE_API_SECRET=
```

---

## Demo Video Recording Checklist

### OutreachAI Demo (3-5 min)
- [ ] Show signup/login (proves auth works)
- [ ] Create campaign with sequences
- [ ] Add contacts/leads
- [ ] Show analytics dashboard
- [ ] Briefly show code (JWT auth, no Clerk)
- [ ] Mention: $0/mo vendor costs, self-hosted

### CryptoBot Demo (5-7 min)
- [ ] Show real-time price chart (Binance data)
- [ ] Connect to exchange (show API integration)
- [ ] Run backtest, show real historical results
- [ ] Create paper trading bot
- [ ] Watch bot execute on real prices
- [ ] Show strategy builder
- [ ] Briefly show code (ccxt integration)
- [ ] Mention: Real data, not simulation

---

## Deployment Checklist

### Before Listing
- [ ] All tests pass
- [ ] Demo videos recorded
- [ ] Documentation complete
- [ ] .env.example created
- [ ] Security audit (no hardcoded secrets)
- [ ] Performance test (can handle 100+ requests/sec)

### Sales Prep
- [ ] Code walkthrough video
- [ ] Architecture diagram
- [ ] API documentation
- [ ] Deployment guide
- [ ] Handoff checklist

---

## Quick Database Setup (Cloud - Recommended)

### Option 1: Neon.tech (Free, Easiest)
1. Go to https://neon.tech
2. Sign up (free tier)
3. Create project "cryptobot"
4. Copy connection string
5. Update `.env`:
```
DATABASE_URL=postgresql://user:pass@host.neon.tech/cryptobot?sslmode=require
```

### Option 2: Supabase (Free)
1. Go to https://supabase.com
2. Create project
3. Go to Settings > Database
4. Copy connection string (Direct Connection)
5. Update `.env`

### Option 3: Railway (Free Trial)
1. Go to https://railway.app
2. New Project > PostgreSQL
3. Copy DATABASE_URL from variables
4. Update `.env`

After setting up database:
```bash
cd lib/db
pnpm push
```

---

## Support

**Technical Issues**: Check logs in `artifacts/api-server/logs/`
**Database Issues**: Verify DATABASE_URL in `.env`
**Frontend Issues**: Check browser console

**Current Status**:
- ✅ Code complete (both projects)
- ⚠️ Database setup needed
- ⚠️ Testing needed
- ❌ Demo videos not created
- ❌ Sales listings not written
