# 🌍 Traveloop — Backend

Full Node.js/Express/MongoDB backend for the Traveloop travel planning app.

## 📁 Project Structure

```
traveloop/
├── server.js                  ← Entry point
├── .env.example               ← Copy to .env and fill in your values
├── package.json
│
├── config/
│   └── db.js                  ← MongoDB connection
│
├── models/
│   ├── User.js                ← User with auth, subscription, analytics
│   ├── Trip.js                ← Trip with dates, itinerary, budget
│   ├── Journal.js             ← Journal notes with mood, tags, search
│   └── AnalyticsEvent.js     ← Event tracking
│
├── middleware/
│   ├── auth.js                ← JWT protect, requirePro, restrictTo
│   ├── errorHandler.js        ← Global error handler
│   └── rateLimiter.js         ← Rate limiting
│
├── routes/
│   ├── auth.js                ← Register, login, verify email, reset password
│   ├── trips.js               ← Full trip CRUD + itinerary + collaborators
│   ├── journal.js             ← Journal CRUD + search + stats
│   ├── analytics.js           ← Dashboard metrics + event tracking
│   ├── subscriptions.js       ← Stripe checkout, webhook, portal, cancel
│   └── users.js               ← Profile, change password, delete account
│
├── utils/
│   ├── email.js               ← Nodemailer: verify, reset, welcome emails
│   └── token.js               ← JWT sign & cookie sender
│
└── public/                    ← Drop your index.html (traveloop.html) here
    └── index.html
```

---

## 🚀 Quick Start

### 1. Prerequisites

- **Node.js** v18 or higher
- **MongoDB** (local: install from https://www.mongodb.com/try/download/community, or use [MongoDB Atlas](https://cloud.mongodb.com))
- **Stripe account** (https://stripe.com) for subscription handling
- **Gmail account** with App Password for emails (or any SMTP provider)

### 2. Install dependencies

```bash
cd traveloop
npm install
```

### 3. Configure environment

```bash
cp .env.example .env
```

Open `.env` and fill in all values. **Critical ones:**

| Variable | Where to get it |
|---|---|
| `MONGO_URI` | Local: `mongodb://127.0.0.1:27017/traveloop` · Atlas: copy from dashboard |
| `JWT_SECRET` | Run: `node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"` |
| `SMTP_USER` / `SMTP_PASS` | Gmail → Google Account → Security → App Passwords |
| `STRIPE_SECRET_KEY` | Stripe Dashboard → Developers → API Keys |
| `STRIPE_WEBHOOK_SECRET` | See step 5 below |
| `STRIPE_PRICE_PRO_MONTHLY` | Stripe Dashboard → Products → Price ID |
| `STRIPE_PRICE_PRO_YEARLY` | Stripe Dashboard → Products → Price ID |

### 4. Place the frontend

Copy `traveloop.html` (the Figma-converted file) into the `public/` folder and rename it to `index.html`:

```bash
cp /path/to/traveloop.html public/index.html
```

### 5. Set up Stripe products & webhook

**Create products:**
1. Stripe Dashboard → Products → + Add product
2. Create "Traveloop Pro Monthly" ($9.99/month) — copy the Price ID → `STRIPE_PRICE_PRO_MONTHLY`
3. Create "Traveloop Pro Yearly" ($79.99/year) — copy the Price ID → `STRIPE_PRICE_PRO_YEARLY`

**Set up webhook (for local dev):**
```bash
# Install Stripe CLI
brew install stripe/stripe-cli/stripe   # macOS
# or download from https://stripe.com/docs/stripe-cli

# Login
stripe login

# Forward events to your local server
stripe listen --forward-to localhost:5000/api/subscriptions/webhook
# Copy the webhook signing secret → STRIPE_WEBHOOK_SECRET in .env
```

**For production:** Add webhook endpoint in Stripe Dashboard pointing to:
`https://yourdomain.com/api/subscriptions/webhook`

Events to listen for:
- `checkout.session.completed`
- `invoice.payment_succeeded`
- `invoice.payment_failed`
- `customer.subscription.deleted`
- `customer.subscription.updated`

### 6. Run the server

**Development (auto-restart on changes):**
```bash
npm run dev
```

**Production:**
```bash
npm start
```

Server starts at **http://localhost:5000**

---

## 📡 API Reference

### Auth
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/verify-email?token=` | Verify email |
| POST | `/api/auth/resend-verification` | Resend verify email |
| POST | `/api/auth/forgot-password` | Send reset link |
| POST | `/api/auth/reset-password?token=` | Reset password |
| GET | `/api/auth/me` | Get current user 🔒 |
| POST | `/api/auth/logout` | Logout 🔒 |

### Trips
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/trips` | List user trips 🔒 |
| POST | `/api/trips` | Create trip 🔒 |
| GET | `/api/trips/:id` | Get trip 🔒 |
| PUT | `/api/trips/:id` | Update trip 🔒 |
| DELETE | `/api/trips/:id` | Delete trip 🔒 |
| POST | `/api/trips/:id/itinerary/day` | Add day 🔒 |
| POST | `/api/trips/:id/itinerary/:dayId/items` | Add item to day 🔒 |
| PUT | `/api/trips/:id/itinerary/:dayId/items/:itemId` | Update item 🔒 |
| POST | `/api/trips/:id/collaborators` | Add collaborator by email 🔒 |

### Journal
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/journal` | List entries (search, filter) 🔒 |
| POST | `/api/journal` | Create journal entry 🔒 |
| GET | `/api/journal/:id` | Get entry 🔒 |
| PUT | `/api/journal/:id` | Update entry 🔒 |
| DELETE | `/api/journal/:id` | Delete entry 🔒 |
| GET | `/api/journal/stats/summary` | Word count, mood stats 🔒 |

### Analytics
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/analytics/dashboard` | Full dashboard metrics 🔒 |
| POST | `/api/analytics/track` | Log a frontend event 🔒 |
| GET | `/api/analytics/events` | Raw event log 🔒 |

### Subscriptions
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/subscriptions/plans` | List plans + prices 🔒 |
| POST | `/api/subscriptions/checkout` | Create Stripe checkout 🔒 |
| POST | `/api/subscriptions/portal` | Open billing portal 🔒 |
| POST | `/api/subscriptions/cancel` | Cancel subscription 🔒 |
| GET | `/api/subscriptions/status` | Get subscription status 🔒 |
| POST | `/api/subscriptions/webhook` | Stripe webhook (no auth) |

### Users
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/users/profile` | Get profile 🔒 |
| PUT | `/api/users/profile` | Update profile 🔒 |
| PUT | `/api/users/change-password` | Change password 🔒 |
| DELETE | `/api/users/account` | Delete account 🔒 |

🔒 = requires `Authorization: Bearer <token>` header or `token` cookie

---

## 🔌 Connecting the Frontend

In your `traveloop.html`, add API calls like this:

```javascript
// Store the token after login
const { token } = await fetch('/api/auth/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ email, password }),
  credentials: 'include',  // sends/receives cookies
}).then(r => r.json());

localStorage.setItem('token', token);

// Authenticated request
const { dashboard } = await fetch('/api/analytics/dashboard', {
  headers: { Authorization: `Bearer ${localStorage.getItem('token')}` },
  credentials: 'include',
}).then(r => r.json());

// Track a page view
await fetch('/api/analytics/track', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Authorization: `Bearer ${localStorage.getItem('token')}`,
  },
  body: JSON.stringify({ event: 'page_view', page: window.location.pathname }),
});
```

---

## 🔐 Security Features

- ✅ Password hashing with bcrypt (12 rounds)
- ✅ JWT access tokens (7 days) + refresh tokens (30 days)
- ✅ HttpOnly cookies
- ✅ Email verification before login
- ✅ Rate limiting on auth routes (20 req / 15 min)
- ✅ Helmet.js security headers
- ✅ CORS configured
- ✅ Stripe webhook signature verification
- ✅ Input validation with express-validator
- ✅ MongoDB injection safe (Mongoose)

---

## 🚢 Deployment (Production)

**Recommended: Railway or Render (free tiers available)**

1. Push code to GitHub
2. Connect repo on [Railway](https://railway.app) or [Render](https://render.com)
3. Add all `.env` variables in the dashboard
4. Set `NODE_ENV=production`
5. For MongoDB: use [MongoDB Atlas](https://cloud.mongodb.com) free tier
6. Update `CLIENT_URL` to your production domain
7. Update Stripe webhook URL to your production URL

---

## 📝 Notes

- **Email**: In development, emails log to console. In production, configure a real SMTP (Gmail App Password, SendGrid, Mailgun, etc.)
- **File uploads**: Not yet included. To add profile photos/journal images, integrate [Cloudinary](https://cloudinary.com) or [AWS S3](https://aws.amazon.com/s3/)
- **Real-time**: For live collaboration, add [Socket.io](https://socket.io) on top of this server

---

*Built with ❤️ for Traveloop — Plan Smarter. Travel Better.*
