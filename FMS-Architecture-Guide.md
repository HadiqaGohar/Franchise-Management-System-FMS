# Franchise Management System (FMS) — Technical Architecture Guide

**Stack:** React (Vite) + Node.js/Express + PostgreSQL + Prisma ORM + JWT Auth
**Team:** 3 Developers + 3 AI Coding Assistants
**Timeline:** 3 Days

---

## 1. Overall Project Structure (Monorepo)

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

**Key rule:** Har person sirf apne **module folder** ke andar kaam karta hai (backend `modules/xxx/` + frontend `components/xxx/` + `pages/`). Isse Git conflicts nahi hote kyunki koi bhi do log ek hi file edit nahi karte.

---

## 2. Database Schema (Prisma) — LOCK THIS ON DAY 1 MORNING

Yeh sabse zaroori step hai. Teeno log isi schema pe apna module banayenge, isliye pehle 1-2 ghante lagakar ise finalize karo, phir kisi ko iska structure change nahi karna.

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

**Kaun kya use karega:**
- Person 1 → `User`, `Outlet`, `Product`, `Inventory`, `StockTransfer`, `PurchaseOrder`, `AuditLog`
- Person 2 → `Sale`, `Invoice`, `Outlet` (royaltyPercent field)
- Person 3 → sab tables se **read** karega (dashboard summary ke liye), khud koi naya table nahi banayega

---

## 3. API Routes — Kaun Kaunse Endpoints Banayega

### Person 1 — Backend Core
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

### Person 2 — Sales, Finance, Reports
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

### Person 3 — Dashboard, Notifications, Real-time
```
GET    /api/dashboard/overview
GET    /api/settings
PUT    /api/settings

GET    /api/notifications
PUT    /api/notifications/:id/read

WS     /socket -> events: "new_sale", "low_stock_alert", "new_notification"
```

**Rule:** Har route file apne module ke andar likhi jayegi, phir `app.js` mein sirf import + mount hoga:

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

Isse teeno log **sirf apni ek line add karte hain** is file mein — koi major conflict nahi hoga.

---

## 4. Project Ko Connect Kaise Karna Hai (Integration Strategy)

### Step 1 — Day 1 Morning (30-60 min, sab sath baithke)
1. Repo bana lo (GitHub/GitLab), sabko access do
2. `schema.prisma` upar wala lock karo — sab agree karke
3. Har koi apni branch banaye: `git checkout -b person1-backend`, `person2-backend`, `person3-frontend`
4. `.env` file ka format decide karo (DATABASE_URL, JWT_SECRET, PORT) — sab same values use karein local testing ke liye

### Step 2 — Backend Base Setup (jo bhi backend kar raha ho pehle karega)
```bash
npx prisma init
npx prisma migrate dev --name init
npm install express cors dotenv jsonwebtoken bcrypt prisma @prisma/client socket.io
```

### Step 3 — Har Module Independent Chalta Hai
- Person 1 apne routes likh kar khud test karega **Postman/Thunder Client** se — usay Person 2/3 ka wait nahi karna
- Person 2 aur 3 bhi same tarah independently apne endpoints test karenge
- **Mock/dummy JWT token** generate karke sab apna module test kar sakte hain bina auth complete hone ka wait kiye

### Step 4 — Frontend Connection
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
Sab log isi ek `axiosClient` ko import karke apni-apni API file banayenge (`sales.api.js`, `outlet.api.js` etc). Isse har jagah base URL/auth handling consistent rehta hai.

### Step 5 — Real-time Connection (Person 3's Wow feature)
```js
// backend/src/server.js
const io = require('socket.io')(server, { cors: { origin: '*' } });
io.on('connection', (socket) => {
  socket.on('new_sale', (data) => {
    io.emit('sales_updated', data); // sab connected dashboards ko live update
  });
});
```
Person 2 jab sale save karega, uske service mein ek line add hogi: `io.emit('new_sale', saleData)` — bas itna sa connection chahiye real-time dashboard ke liye.

### Step 6 — Day 2 Evening (Merge Point)
- Sab apni branch `develop` branch mein merge karein
- Chunki har koi apne alag folder mein kaam kar raha tha, **merge conflicts minimal** honge
- Sirf `app.js` (route mounting) aur `schema.prisma` mein halka conflict ho sakta hai — usay sath baithke resolve karo

### Step 7 — Day 3 — Integration Testing
1. Poora app ek sath chalao (`npm run dev` backend + frontend)
2. End-to-end flow test karo: Login → Outlet add → Product add → Stock update → Sale entry → Invoice generate → Dashboard pe reflect ho raha hai ya nahi
3. Role-based access test karo (Admin sab dekhe, Franchise Owner sirf apna outlet dekhe)
4. Deploy: Backend → Render/Railway, Frontend → Vercel, DB → Supabase/Neon (free PostgreSQL hosting)

---

## 5. Golden Rules for Team (Conflict-Free Kaam)

1. **Kabhi bhi `schema.prisma` akele mat change karo** — jo bhi change chahiye, group mein baat karo pehle
2. **Har koi apne module folder ke bahar file edit na kare** (sirf `app.js` mein apni route ki ek line add karne ke ilawa)
3. **API response format sab same rakhein**, misal:
   ```json
   { "success": true, "data": {...}, "message": "..." }
   ```
4. Git commits chhote aur frequent rakho — `git push` din mein kai baar, taake AI tools (opencode/harness) bhi latest code pe kaam karein
5. Har 4-5 ghante baad 10-min sync call karo — kaun kahan atka hai batao, isse blockers jaldi solve hote hain

---

## 6. AI Assistant Usage Tip (opencode/harness ke sath)

Chunki har person ek AI agent ke sath kaam kar raha hai, in AI ko yeh context zaroor do (system prompt ya pehle message mein):
- Poora folder structure (upar wala)
- Sirf apna module ka schema portion
- API response format convention
- "Sirf apne assigned folder ke andar files banao/edit karo, bahar kuch touch mat karo"

Isse AI bhi sahi scope mein rahega aur conflicting code generate nahi karega.
