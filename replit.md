# Pharmacy360 v2

## Overview
Pharmacy360 v2 is an Android-first pharmacy POS and inventory management application built with Expo React Native (SDK 54) and Express backend. All financial values are in PKR (Pakistani Rupees).

## Architecture
- **Frontend**: Expo React Native with file-based routing (expo-router)
- **Backend**: Express server on port 5000 (serves landing page and API)
- **Authentication**: PostgreSQL-backed email/password auth with bcrypt hashing, express-session with connect-pg-simple session store
- **Data Storage**: AsyncStorage for products/sales/expenses/returns (offline-first), PostgreSQL for users/auth
- **State Management**: React Context (AuthContext, CartContext) + useState
- **Database**: PostgreSQL with tables: pharmacy_users (auth), session (session store)

## Key Features
- Email/password authentication with registration (bcrypt hashed, PostgreSQL backed)
- Role-based access control (Admin/Staff)
- First-time pharmacy setup wizard
- Dashboard with real-time stats and alerts
- Product management with barcode/QR scanning (expo-camera)
- Full inventory management with search/filter
- POS (Point of Sale) with fast checkout, cash received input, and change calculation
- Receipt generation with print/share (expo-print, expo-sharing), 58mm thermal paper format
- Delete sale with automatic stock restoration
- Returns processing via invoice lookup
- Expense tracking with categories
- Reports (daily/weekly/monthly) with CSV export
- Staff management via API (admin only)

## File Structure
```
app/
  _layout.tsx          - Root layout with providers
  index.tsx            - Auth gate (redirects based on state)
  setup.tsx            - First-time pharmacy setup
  login.tsx            - Email/password login + registration
  scanner.tsx          - Barcode/QR scanner (full-screen modal)
  product-add.tsx      - Add new product
  product-detail.tsx   - View/edit product details
  receipt.tsx          - Sale receipt view
  return-process.tsx   - Process returns
  add-expense.tsx      - Add/view expenses
  manage-staff.tsx     - Staff management (admin)
  (tabs)/
    _layout.tsx        - Tab navigation (5 tabs)
    index.tsx          - Dashboard
    pos.tsx            - Point of Sale
    inventory.tsx      - Inventory list
    reports.tsx        - Reports & analytics
    settings.tsx       - Settings & more

lib/
  storage.ts           - AsyncStorage CRUD operations & types
  auth-context.tsx     - Server-backed authentication context
  cart-context.tsx     - Shopping cart context
  query-client.ts      - React Query configuration

server/
  auth.ts              - Auth API routes (login, register, logout, me, users CRUD)
  routes.ts            - Express route registration with session middleware

constants/
  colors.ts            - Theme colors (green/white pharmacy theme)
```

## Auth API Endpoints
- POST /api/auth/register - Create new account (name, email, password, role)
- POST /api/auth/login - Login with email/password
- POST /api/auth/logout - Destroy session
- GET /api/auth/me - Get current authenticated user
- GET /api/auth/users - List all users (admin only)
- DELETE /api/auth/users/:id - Delete user (admin only)

## Dependencies
Key packages: expo-camera, expo-print, expo-sharing, expo-crypto, react-native-qrcode-svg, bcrypt, express-session, connect-pg-simple

## APK Build
EAS configuration (eas.json) is set up for APK builds. To build:
1. Install EAS CLI: `npm install -g eas-cli`
2. Login: `eas login`
3. Build: `eas build -p android --profile preview`

## Branding
- App Name: Pharmacy360 v2
- Copyright: (c) 2026 Shah Fahad
- Theme: Green (#0D7C3E) / White
- Default admin: admin@pharmacy360.com / admin123
