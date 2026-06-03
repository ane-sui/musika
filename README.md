# Musika - Secure Zimbabwean Escrow-Based Marketplace

Musika is a secure, escrow-based online e-commerce platform tailored for Zimbabwe. This full-stack application protects both buyers and sellers by utilizing a custom escrow model. When a transaction is initiated, the buyer's funds are safely locked in **Musika Escrow** rather than being directly transferred. The funds are only released to the seller after the buyer receives the product and confirms delivery, or after a 48-hour auto-release confirmation window passes. 

Mediation is built-in for platform administrators to resolve disputes by manually releasing payments to the seller or refunding the buyer's wallet.

---

## 🛠️ Technology Stack

- **Frontend**: React.js, Custom HSL Hues (CSS3), HTML5, JavaScript (Vite compiler)
- **Backend**: Node.js, Express.js, Mongoose ODM
- **Database**: MongoDB
- **Authentication**: Role-based JSON Web Tokens (JWT)
- **Security**: Bcrypt password hashing (10 salt rounds), secure authorization middleware, input sanitizations, and safe exception error handlers (no internal stack traces leaked)

---

## 📂 Project Structure

```
musika/
├── client/                  (React frontend)
│   ├── src/
│   │   ├── components/      (Navbar, ProtectedRoute)
│   │   ├── pages/           (Home, Login, Register, Dashboards, Detail pages)
│   │   ├── context/         (AuthContext global user & wallet state)
│   │   └── App.jsx          (Vite router)
├── server/                  (Node/Express backend)
│   ├── controllers/         (Auth, Product, Order, Escrow, Review, Dispute, Admin)
│   ├── models/              (User, Product, Order, EscrowTransaction, Review, Dispute)
│   ├── routes/              (REST endpoints mapping)
│   ├── middleware/          (JWT Auth & Role validations)
│   ├── utils/               (Mock integration test script)
│   └── server.js            (Main express entry point & Escrow worker)
├── .env                     (Port & MongoDB variables)
└── README.md
```

---

## 🚀 Quick Start & Installation

### Prerequisites

Ensure you have the following installed on your machine:
- **Node.js** (v18 or higher)
- **npm** (v9 or higher)
- **MongoDB** (running locally on port `27017` or using a MongoDB Atlas connection string)

### 1. Database Setup
Ensure your local MongoDB instance is started. In most environments, you can start it via:
```bash
mongod
# Or verify service is active on windows services console
```

### 2. Environment Configurations
A `.env` file is already created at the root (`musika/.env`). Verify or update it:
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/musika
JWT_SECRET=musika_super_secure_escrow_secret_zimbabwe_2026
ESCROW_CONFIRMATION_WINDOW_HOURS=48
```
> [!TIP]
> To test the **48-Hour Escrow Auto-Release** without waiting 2 days, you can set `ESCROW_CONFIRMATION_WINDOW_HOURS=0.05` (representing 3 minutes) in the `.env` file, and restart the backend server.

### 3. Server Installation & Execution
```bash
cd server
npm install
npm run dev
```
The server will connect to MongoDB, initiate the background escrow worker thread, and start listening on port `5000`.

### 4. Client Installation & Execution
Open a new terminal window:
```bash
cd client
npm install
npm run dev
```
The Vite compiler will launch, and you can open the marketplace by visiting the address shown in the terminal (usually `http://localhost:5173`).

---

## 🧪 Testing & Escrow Simulations

To experience the platform's escrow state machine, register three separate accounts (open a standard window for the Buyer and private windows for the Seller/Admin):

### Scenario 1: Successful Escrow Cycle (Hold ➔ Dispatch ➔ Release)
1. **Register as Buyer**: Register on the site. You will start with **$1,000** in your wallet.
2. **Register as Seller**: Register a separate profile. You will start with **$0** in earnings.
3. **Seller Lists Product**: Under the Seller Dashboard, fill out the **List a New Product** form (e.g. "Zimbabwe Shona Carving", price $250).
4. **Buyer Purchases Product**: Log in as the Buyer, click on the carved sculpture, select quantity `1`, and click **🔐 Buy Now via Escrow**.
   - Notice: **$250** is instantly deducted from the Buyer's wallet (now $750).
   - Notice: Seller earnings remain at **$0** because the payment is held in escrow.
5. **Seller Ships Order**: In the Seller Dashboard under **Incoming Escrow Orders**, click **🚚 Mark Dispatched**.
6. **Buyer Confirms Delivery**: In the Buyer Dashboard under **Active Purchases**, click **Track & Manage** to view the order timeline. Click **✓ Confirm Delivery & Release Funds**.
   - Notice: Escrow status updates to `released`.
   - Notice: **$250** is instantly credited to the Seller's earnings wallet (now $250).
7. **Buyer Leaves Review**: Under the order details, rate the seller and submit a review comments. This will update the seller's average star rating on listing pages.

### Scenario 2: Administrative Dispute Resolution (Hold ➔ Dispatch ➔ Dispute ➔ Admin Refund)
1. **Buyer Places Order**: Buyer purchases a product. Funds drop into escrow.
2. **Seller Marks Dispatched**: Seller marks order as dispatched.
3. **Buyer Raises Dispute**: Buyer receives a damaged item. In the **Order Timeline**, buyer clicks **Raise Dispute**, selects "Item damaged", writes a description, and submits.
   - Notice: Order status locks in `disputed`. Escrow funds remain safely frozen.
4. **Admin Resolves (Refund Buyer)**: Log in as the Admin (Create a user with an admin role or update their role to `admin` in MongoDB). Go to the **Admin Dashboard ➔ Mediation Disputes**.
5. Admin views the claim, writes administrative mediation notes, and clicks **resolved_refunded** to refund the buyer.
   - Notice: Locked funds are safely returned back into the Buyer's wallet. Seller earnings remain unchanged.

### Scenario 3: Escrow Auto-Release Timer
1. Under `server/.env`, set `ESCROW_CONFIRMATION_WINDOW_HOURS=0.03` (representing ~2 minutes) and restart server.
2. Buyer buys a product. Seller marks it as **Dispatched**.
3. Do not take any action. Within 2 minutes, the background server thread will detect that the confirmation window has passed, auto-release the escrow funds, credit the seller, and mark the order as delivered.

---

## 🔒 Security Architectures
- **Role-Based Routing Middleware**: Express endpoint routes are guarded using modular roles validation (e.g., `authorizeRoles('seller')`, `authorizeRoles('admin')`).
- **Encrypted Passes**: Bcrypt hashes passwords at saving cycles so raw strings never touch databases.
- **Account Suspensions**: Suspended user profiles are immediately blocked from logging in or making API requests.

---

## 📈 RESTful API Routes

### Auth (`POST /api/auth`)
- `POST /register` - Register a new user (with role choice)
- `POST /login` - Login to account (returns signed JWT)
- `GET /profile` - Retrieve active profile (protected)
- `POST /topup` - Add mock funds to buyer wallet (buyer only)

### Products (`/api/products`)
- `GET /` - Fetch active listings (supports search & filters)
- `GET /:id` - Retrieve single product details
- `POST /` - Add product listing (seller only)
- `PUT /:id` - Update listing details (seller only, verified owner)
- `DELETE /:id` - Delete listing (seller only, verified owner, checks active sales)

### Orders (`/api/orders`)
- `POST /` - Place escrow order (buyer only, checks wallet balances)
- `GET /buyer` - View buyer purchase logs (buyer only)
- `GET /seller` - View seller received sales (seller only)
- `PUT /:id/dispatch` - Mark shipment as dispatched (seller only)
- `PUT /:id/confirm` - Confirm delivery and release funds (buyer only)

### Escrow (`/api/escrow`)
- `GET /:orderId` - Inspect escrow ledger (admin only)
- `PUT /:orderId/release` - Force escrow release to seller (admin only)
- `PUT /:orderId/refund` - Force escrow refund to buyer (admin only)

### Reviews (`/api/reviews`)
- `POST /` - Rate and review seller (buyer only, checks delivery status)
- `GET /seller/:id` - Fetch seller ratings and reviews list

### Disputes (`/api/disputes`)
- `POST /` - Open a transaction dispute case (buyer only, checks dispatch status)
- `GET /` - List all disputes on the system (admin only)
- `PUT /:id/resolve` - Mediate and resolve dispute with release/refund (admin only)

### Admin Operations (`/api/admin`)
- `GET /users` - List all registered user accounts (admin only)
- `PUT /users/:id/suspend` - Toggle account suspension (admin only)
- `GET /orders` - View unified platforms logs (admin only)
- `GET /stats` - Aggregate platform statistics (admin only)
# musika
