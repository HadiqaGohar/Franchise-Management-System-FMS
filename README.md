# Franchise Management System (FMS) — Complete Project Guide

**Stack**: Next.js + TypeScript + Tailwind CSS + FastAPI + PostgreSQL + SQLAlchemy + JWT Auth + WebSockets
**Team:** 3 Developers + 3 AI Coding Assistants
**Timeline:** 3 Days
**Total Features:** 26

---

## PART 1 — Feature List

### 👤 Person 1 + AI — Backend Core (Auth, Outlet, Inventory)

1. Auth + Role-based login (Admin, Franchise Owner, Staff)
2. Two-factor authentication (2FA)
3. Activity log / audit trail (backend logic)
4. Outlet CRUD (add/edit/delete, status, agreement info)
5. Product catalog CRUD
6. Stock levels per outlet
7. Low-stock alerts (threshold logic)
8. Stock transfer (outlet ↔ HQ)
9. Purchase orders

### 👤 Person 2 + AI — Sales, Finance & Reports

10. Sales entry (daily)
11. Sales history per outlet
12. Royalty % setup + auto-calculation
13. Invoice generation
14. Payment tracking (paid/pending/overdue)
15. Profit/Loss per outlet
16. Sales trend reports (daily/weekly/monthly)
17. Best/worst performing outlets
18. Export reports (PDF/Excel)
19. Payment due reminders (notification)

### 👤 Person 3 + AI — Dashboard, Frontend & Wow Features

20. HQ overview dashboard
21. Settings (brand, tax %, currency)
22. Notifications system (UI + low-stock alerts)
23. Real-time dashboard (WebSocket live sales updates)
24. Predictive stock alerts (simple trend logic)
25. PWA setup (installable, mobile-app feel)
26. Activity log UI visualization (audit trail dashboard)

### Priority Order (if time runs short)

**Phase 1 — Day 1-2 (must complete, non-negotiable):**
Features 1, 3–21 — this is the core system; the project looks incomplete without these.

**Phase 2 — Day 3 (do these if time allows):**
Pick only the **2 best** from features 2, 23–26:
- Real-time dashboard (best demo impact)
- PWA setup (instantly impresses judges/clients)
- Skip or move to next phase: 2FA, Predictive alerts, Activity log visualization

**Realistic 3-day target:** 21 core features + 2 extra = **23 features fully working**

---

## PART 2 — Technical Architecture

### 1. Overall Project Structure (Monorepo)

```
fms-project/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── db.js                 # PostgreSQL/Prisma connection
│   │   │   └── env.js                # Environment variables loader
│   │   ├── middleware/
│   │   │   ├── auth.middleware.js    # JWT verify
│   │   │   ├── role.middleware.js    # Role-based access check
│   │   │   ├── error.middleware.js   # Global error handler
│   │   │   └── audit.middleware.js   # Auto-logs every action (Person 1)
│   │   ├── modules/
│   │   │   ├── auth/                 # PERSON 1
│   │   │   │   ├── auth.routes.js
│   │   │   │   ├── auth.controller.js
│   │   │   │   └── auth.service.js
│   │   │   ├── outlet/               # PERSON 1
│   │   │   │   ├── outlet.routes.js
│   │   │   │   ├── outlet.controller.js
│   │   │   │   └── outlet.service.js
│   │   │   ├── inventory/            # PERSON 1
│   │   │   │   ├── inventory.routes.js
│   │   │   │   ├── inventory.controller.js
│   │   │   │   └── inventory.service.js
│   │   │   ├── sales/                # PERSON 2
│   │   │   │   ├── sales.routes.js
│   │   │   │   ├── sales.controller.js
│   │   │   │   └── sales.service.js
│   │   │   ├── finance/              # PERSON 2
│   │   │   │   ├── finance.routes.js       (royalty, invoice, payments)
│   │   │   │   ├── finance.controller.js
│   │   │   │   └── finance.service.js
│   │   │   ├── reports/              # PERSON 2
│   │   │   │   ├── reports.routes.js
│   │   │   │   ├── reports.controller.js
│   │   │   │   └── reports.service.js
│   │   │   ├── dashboard/            # PERSON 3
│   │   │   │   ├── dashboard.routes.js
│   │   │   │   ├── dashboard.controller.js
│   │   │   │   └── dashboard.service.js
│   │   │   ├── notifications/        # PERSON 3
│   │   │   │   ├── notifications.routes.js
│   │   │   │   ├── notifications.controller.js
│   │   │   │   └── notifications.service.js
│   │   │   └── realtime/             # PERSON 3 (WebSocket - Wow feature)
│   │   │       └── socket.js
│   │   ├── prisma/
│   │   │   └── schema.prisma         # SHARED — locked on Day 1
│   │   ├── app.js                    # Express app, mounts all routes
│   │   └── server.js                 # Entry point, starts server + socket
│   ├── .env
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   │   ├── axiosClient.js        # Base axios instance (baseURL, interceptors)
│   │   │   ├── auth.api.js
│   │   │   ├── outlet.api.js
│   │   │   ├── inventory.api.js
│   │   │   ├── sales.api.js
│   │   │   ├── finance.api.js
│   │   │   ├── reports.api.js
│   │   │   └── dashboard.api.js
│   │   ├── components/
│   │   │   ├── common/                # Shared UI: Button, Table, Modal, Sidebar
│   │   │   ├── outlet/                # Person 1's UI
│   │   │   ├── inventory/             # Person 1's UI
│   │   │   ├── sales/                 # Person 2's UI
│   │   │   ├── finance/               # Person 2's UI
│   │   │   ├── reports/               # Person 2's UI (charts)
│   │   │   └── dashboard/             # Person 3's UI
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   ├── AdminDashboard.jsx     # Person 3
│   │   │   ├── OutletList.jsx         # Person 1
│   │   │   ├── InventoryPage.jsx      # Person 1
│   │   │   ├── SalesPage.jsx          # Person 2
│   │   │   ├── FinancePage.jsx        # Person 2
│   │   │   ├── ReportsPage.jsx        # Person 2
│   │   │   └── SettingsPage.jsx       # Person 3
│   │   ├── context/
│   │   │   └── AuthContext.jsx        # Global login state, role
│   │   ├── hooks/
│   │   │   └── useSocket.js           # Person 3 — real-time hook
│   │   ├── routes/
│   │   │   └── AppRoutes.jsx          # React Router — all pages mapped
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
└── README.md
```

**Key rule:** Each person works only inside their own **module folder** (backend `modules/xxx/` + frontend `components/xxx/` + `pages/`). This avoids Git conflicts since no two people edit the same file.

---

### 2. Database Schema (Prisma) — LOCK THIS ON DAY 1 MORNING

This is the most critical step. All three people will build their module on top of this schema, so spend 1–2 hours finalizing it first — after that, no one changes its structure.

```prisma
// schema.prisma

model User {
  id          String   @id @default(uuid())
  name        String
  email       String   @unique
  password    String
  role        Role     @default(STAFF)
  outletId    String?
  outlet      Outlet?  @relation(fields: [outletId], references: [id])
  createdAt   DateTime @default(now())
  auditLogs   AuditLog[]
}

enum Role {
  ADMIN
  REGIONAL_MANAGER
  FRANCHISE_OWNER
  STAFF
}

model Outlet {
  id             String   @id @default(uuid())
  name           String
  location       String
  contact        String
  status         String   @default("active")
  agreementStart DateTime?
  agreementEnd   DateTime?
  royaltyPercent Float    @default(5.0)
  users          User[]
  inventory      Inventory[]
  sales          Sale[]
  invoices       Invoice[]
  createdAt      DateTime @default(now())
}

model Product {
  id        String   @id @default(uuid())
  name      String
  category  String
  price     Float
  inventory Inventory[]
}

model Inventory {
  id         String   @id @default(uuid())
  outletId   String
  outlet     Outlet   @relation(fields: [outletId], references: [id])
  productId  String
  product    Product  @relation(fields: [productId], references: [id])
  quantity   Int      @default(0)
  lowStockThreshold Int @default(10)
  updatedAt  DateTime @updatedAt
}

model StockTransfer {
  id           String   @id @default(uuid())
  fromOutletId String?
  toOutletId   String
  productId    String
  quantity     Int
  status       String   @default("pending") // pending, approved, completed
  createdAt    DateTime @default(now())
}

model PurchaseOrder {
  id         String   @id @default(uuid())
  outletId   String
  productId  String
  quantity   Int
  status     String   @default("pending")
  createdAt  DateTime @default(now())
}

model Sale {
  id         String   @id @default(uuid())
  outletId   String
  outlet     Outlet   @relation(fields: [outletId], references: [id])
  productId  String
  quantity   Int
  amount     Float
  date       DateTime @default(now())
}

model Invoice {
  id          String   @id @default(uuid())
  outletId    String
  outlet      Outlet   @relation(fields: [outletId], references: [id])
  amount      Float
  royaltyDue  Float
  status      String   @default("pending") // pending, paid, overdue
  issuedAt    DateTime @default(now())
  dueDate     DateTime
}

model AuditLog {
  id        String   @id @default(uuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id])
  action    String
  module    String
  timestamp DateTime @default(now())
}
```

**Who uses which tables:**
- Person 1 → `User`, `Outlet`, `Product`, `Inventory`, `StockTransfer`, `PurchaseOrder`, `AuditLog`
- Person 2 → `Sale`, `Invoice`, `Outlet` (royaltyPercent field)
- Person 3 → **reads** from all tables (for dashboard summaries), doesn't create any new table

---

### 3. API Routes — Who Builds Which Endpoints

**Person 1 — Backend Core**
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/2fa/verify
GET    /api/auth/me

GET    /api/outlets
POST   /api/outlets
GET    /api/outlets/:id
PUT    /api/outlets/:id
DELETE /api/outlets/:id

GET    /api/products
POST   /api/products
PUT    /api/products/:id

GET    /api/inventory/:outletId
PUT    /api/inventory/:outletId/:productId
GET    /api/inventory/low-stock

POST   /api/stock-transfer
GET    /api/stock-transfer
PUT    /api/stock-transfer/:id/approve

POST   /api/purchase-orders
GET    /api/purchase-orders

GET    /api/audit-logs
```

**Person 2 — Sales, Finance, Reports**
```
POST   /api/sales
GET    /api/sales/:outletId
GET    /api/sales/history

GET    /api/finance/royalty/:outletId
POST   /api/finance/invoice
GET    /api/finance/invoices
PUT    /api/finance/invoice/:id/pay
GET    /api/finance/profit-loss/:outletId

GET    /api/reports/sales-trend
GET    /api/reports/top-outlets
GET    /api/reports/export?type=pdf|excel
```

**Person 3 — Dashboard, Notifications, Real-time**
```
GET    /api/dashboard/overview
GET    /api/settings
PUT    /api/settings

GET    /api/notifications
PUT    /api/notifications/:id/read

WS     /socket -> events: "new_sale", "low_stock_alert", "new_notification"
```

**Rule:** Each route file is written inside its own module folder; `app.js` only imports and mounts it:

```js
// backend/src/app.js
app.use('/api/auth', require('./modules/auth/auth.routes'));
app.use('/api/outlets', require('./modules/outlet/outlet.routes'));
app.use('/api/inventory', require('./modules/inventory/inventory.routes'));
app.use('/api/sales', require('./modules/sales/sales.routes'));
app.use('/api/finance', require('./modules/finance/finance.routes'));
app.use('/api/reports', require('./modules/reports/reports.routes'));
app.use('/api/dashboard', require('./modules/dashboard/dashboard.routes'));
app.use('/api/notifications', require('./modules/notifications/notifications.routes'));
```

This way each person only adds **one line** to this file — no major conflicts happen.

---

### 4. How to Connect the Project (Integration Strategy)

**Step 1 — Day 1 Morning (30-60 min, all together)**
1. Create the repo (GitHub/GitLab), give everyone access
2. Lock the `schema.prisma` above — with everyone's agreement
3. Everyone creates their own branch: `git checkout -b person1-backend`, `person2-backend`, `person3-frontend`
4. Decide the `.env` format (DATABASE_URL, JWT_SECRET, PORT) — use the same values for local testing

**Step 2 — Backend Base Setup (whoever sets up the backend first)**
```bash
npx prisma init
npx prisma migrate dev --name init
npm install express cors dotenv jsonwebtoken bcrypt prisma @prisma/client socket.io
```

**Step 3 — Each Module Runs Independently**
- Person 1 writes their routes and tests them independently with **Postman/Thunder Client** — no need to wait for Person 2/3
- Person 2 and 3 test their endpoints the same way, independently
- Everyone can test their module using a **mock/dummy JWT token** without waiting for auth to be fully complete

**Step 4 — Frontend Connection**
```js
// frontend/src/api/axiosClient.js
import axios from 'axios';

const axiosClient = axios.create({
  baseURL: 'http://localhost:5000/api',
});

axiosClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

export default axiosClient;
```
Everyone imports this same `axiosClient` to build their own API file (`sales.api.js`, `outlet.api.js`, etc). This keeps the base URL/auth handling consistent everywhere.

**Step 5 — Real-time Connection (Person 3's Wow feature)**
```js
// backend/src/server.js
const io = require('socket.io')(server, { cors: { origin: '*' } });
io.on('connection', (socket) => {
  socket.on('new_sale', (data) => {
    io.emit('sales_updated', data); // live update to all connected dashboards
  });
});
```
When Person 2 saves a sale, their service just adds one line: `io.emit('new_sale', saleData)` — that's all the connection needed for the real-time dashboard.

**Step 6 — Day 2 Evening (Merge Point)**
- Everyone merges their branch into the `develop` branch
- Since everyone worked in separate folders, **merge conflicts will be minimal**
- Only `app.js` (route mounting) and `schema.prisma` might have minor conflicts — resolve these together

**Step 7 — Day 3 — Integration Testing**
1. Run the whole app together (`npm run dev` for backend + frontend)
2. Test the end-to-end flow: Login → Add outlet → Add product → Update stock → Enter sale → Generate invoice → Check dashboard reflects it
3. Test role-based access (Admin sees everything, Franchise Owner sees only their own outlet)
4. Deploy: Backend → Render/Railway, Frontend → Vercel, DB → Supabase/Neon (free PostgreSQL hosting)

---

### 5. Golden Rules for the Team (Conflict-Free Work)

1. **Never change `schema.prisma` alone** — discuss any needed change with the group first
2. **Don't edit files outside your own module folder** (except adding your one route line in `app.js`)
3. **Keep the API response format the same everywhere**, for example:
   ```json
   { "success": true, "data": {...}, "message": "..." }
   ```
4. Make small, frequent Git commits — push several times a day so AI tools (opencode/harness) also work on the latest code
5. Do a 10-minute sync call every 4-5 hours — share where you're stuck so blockers get resolved quickly

---

### 6. AI Assistant Usage Tip (for opencode/harness)

Since each person is working with an AI agent, make sure to give the AI this context (in the system prompt or first message):
- The full folder structure (above)
- Only their module's portion of the schema
- The API response format convention
- "Only create/edit files inside your assigned folder, don't touch anything outside it"

This keeps the AI within the correct scope and prevents it from generating conflicting code.
