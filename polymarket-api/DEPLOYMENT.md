# Polymarket API Deployment Guide

## Quick Start (1-2 hours to revenue)

### 1. Environment Setup
```bash
cp .env.example .env
# Edit .env with your Stripe keys
```

### 2. Get Stripe Keys
- STRIPE_SECRET_KEY & STRIPE_PUBLISHABLE_KEY: 
  Stripe Dashboard → Developers → API keys
- STRIPE_PRICE_ID:
  Stripe Dashboard → Products → [Your Product] → Pricing → API ID
  (Format: price_1234567890...)
- STRIPE_WEBHOOK_SECRET:
  ```bash
  stripe listen --forward-to localhost:3000/api/stripe/webhook
  ```

### 3. Database
```bash
npm run db:push  # Development
# OR for production:
npm run db:migrate
```

### 4. Run
```bash
npm run dev  # Development
npm run build && npm run start  # Production
```

## Verification
- API Health: http://localhost:3000/api/health
- Test subscription: Create in Stripe Dashboard
- Webhooks: Check Stripe logs for 200 responses

## What This Enables
- Subscription checkout for Polymarket API
- Recurring billing via Stripe
- Customer portal for subscription management

## Current Status
✅ FastAPI backend complete
✅ Next.js storefront complete
✅ Database schema configured
⚠️ Stripe keys missing (BLOCKING)
