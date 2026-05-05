# FoodHub API - Vercel Deployment

A comprehensive food delivery backend API built with Express.js, Prisma, and TypeScript, ready for Vercel deployment.

## Features

- User Authentication (better-auth)
- Multi-role support (Admin, Customer, Provider)
- Meal & Category Management
- Order Management with Stripe Payments
- Review System
- Provider Management

## Tech Stack

- **Runtime**: Node.js 18+
- **Framework**: Express.js
- **Database**: PostgreSQL (via Prisma)
- **Authentication**: better-auth
- **Payments**: Stripe
- **Language**: TypeScript

## Project Structure

```
├── api/
│   └── index.ts          # Vercel serverless entry point
├── prisma/
│   └── schema.prisma     # Database schema
├── src/
│   ├── app.ts            # Express app configuration
│   ├── server.ts         # Local development server
│   ├── lib/              # Utilities (prisma, auth, stripe)
│   ├── middlewares/      # Auth, error handling, validation
│   ├── modules/          # Feature modules
│   │   ├── admin/
│   │   ├── category/
│   │   ├── meal/
│   │   ├── order/
│   │   ├── payment/
│   │   ├── provider/
│   │   └── review/
│   └── helpers/          # Response handlers
├── vercel.json           # Vercel configuration
└── package.json
```

## Environment Variables

Set these in your Vercel project settings:

```env
# Database
DATABASE_URL="postgresql://user:password@host:5432/database"

# Authentication
BETTER_AUTH_SECRET="your-secret-key"
BETTER_AUTH_URL="https://your-api-domain.vercel.app"

# Stripe
STRIPE_SECRET_KEY="sk_live_..."
STRIPE_WEBHOOK_SECRET="whsec_..."

# Email (optional)
SMTP_HOST="smtp.example.com"
SMTP_PORT="587"
SMTP_USER="your-email@example.com"
SMTP_PASSWORD="your-password"
FROM_EMAIL="noreply@example.com"

# CORS
CORS_ORIGIN="https://your-frontend-domain.com"
```

## Deployment to Vercel

### 1. Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/your-username/foodhub-api.git
git push -u origin main
```

### 2. Import to Vercel

1. Go to [vercel.com](https://vercel.com)
2. Click "Add New Project"
3. Import your GitHub repository
4. Add environment variables in the project settings
5. Deploy

### 3. Database Setup

After deployment, run the Prisma migration:

```bash
# Install Vercel CLI
npm i -g vercel

# Link your project
vercel link

# Run migration using Vercel environment
vercel env pull .env.local
npx prisma db push
```

### 4. Seed Admin User (Optional)

```bash
npx tsx src/scripts/seedAdmin.ts
```

## Local Development

```bash
# Install dependencies
pnpm install

# Generate Prisma client
pnpm prisma:generate

# Push schema to database
pnpm prisma:push

# Start development server
pnpm dev
```

## API Endpoints

### Authentication
- `POST /api/auth/sign-up` - Register new user
- `POST /api/auth/sign-in/email` - Login with email/password
- `POST /api/auth/sign-out` - Logout
- `GET /api/auth/session` - Get current session

### Admin
- `GET /api/admin/users` - List all users
- `PATCH /api/admin/users/:id/role` - Update user role

### Categories
- `GET /api/categories` - List categories
- `POST /api/categories` - Create category (Admin)
- `PUT /api/categories/:id` - Update category (Admin)
- `DELETE /api/categories/:id` - Delete category (Admin)

### Meals
- `GET /api/meals` - List meals (with filters)
- `GET /api/meals/:id` - Get meal details
- `POST /api/meals` - Create meal (Provider)
- `PUT /api/meals/:id` - Update meal (Provider)
- `DELETE /api/meals/:id` - Delete meal (Provider)

### Orders
- `POST /api/orders` - Create order
- `GET /api/orders` - List orders
- `GET /api/orders/:id` - Get order details
- `PATCH /api/orders/:id/status` - Update order status

### Payments
- `POST /api/payments/create-session` - Create Stripe checkout
- `POST /api/payments/webhook` - Stripe webhook handler

### Providers
- `GET /api/providers` - List providers
- `GET /api/providers/:id` - Get provider details
- `POST /api/providers/apply` - Apply to become provider
- `PATCH /api/providers/:id/status` - Update provider status (Admin)

### Reviews
- `POST /api/reviews` - Create review
- `GET /api/reviews/meal/:mealId` - Get meal reviews

## License

MIT
