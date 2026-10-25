# 🎨 Week 2: UI/UX Design, ERD & Technical Architecture
## 🍽️ Project Name: Restaurant Ordering System (ROS)
**Course / Topic:** Topic 5: Software Project Development  
**Document Version:** 1.0.0  
**Date:** October 2026  
**Tech Stack:** React.js, Tailwind CSS, Node.js, Express.js, SQLite  

---

## 📑 តារាងមាតិកា (Table of Contents)
1. [១. ការរចនាប្រព័ន្ធ UI/UX (UI/UX Design System & Wireframes)](#1-uiux-design-system--wireframes)
2. [២. រចនាសម្ព័ន្ធទិន្នន័យលម្អិត និង ERD (Detailed ERD & Database Schema)](#2-detailed-erd--database-schema)
3. [៣. ស្ថាបត្យកម្មប្រព័ន្ធបច្ចេកទេស (System Architecture & Component Breakdown)](#3-system-architecture--component-breakdown)
4. [៤. កិច្ចព្រមព្រៀង API (RESTful API Contract Specification)](#4-restful-api-contract-specification)
5. [៥. រចនាសម្ព័ន្ធថត និងឯកសារគម្រោង (Project Directory Structure)](#5-project-directory-structure)
6. [៦. លំហូរទិន្នន័យ (Data Flow Diagrams - DFD Level 0 & Level 1)](#6-data-flow-diagrams-dfd)

---

## 1. UI/UX Design System & Wireframes

### 1.1 Design System & Color Palette
ដើម្បីបង្កើតបទពិសោធន៍អ្នកប្រើប្រាស់ (User Experience) ដ៏ទាក់ទាញ និងស្រួលប្រើទាំងលើ Mobile (សម្រាប់ភ្ញៀវ) និង Tablet/Desktop (សម្រាប់ផ្ទះបាយ) ប្រព័ន្ធត្រូវបានកំណត់ពណ៌ និង Typography តាមស្តង់ដារទំនើប៖

| ប្រភេទ (Type) | ពណ៌ (Color Code) | Tailwind Class | ការប្រើប្រាស់ (Usage) |
|---|---|---|---|
| **Primary Brand** | `#EA580C` (Warm Orange) | `bg-orange-600` | ប៊ូតុងបញ្ជាទិញ (Order CTA), តម្លៃ, Active Categories |
| **Secondary Brand** | `#0F172A` (Slate Navy) | `bg-slate-900` | Header, Sidebar, Text ចម្បង |
| **Accent / Highlight** | `#F97316` (Amber Orange)| `bg-orange-500` | Badges, Hover states, Cart notification count |
| **Status: Pending** | `#EAB308` (Yellow) | `bg-yellow-500` | Order ទើបចូលថ្មី (រង់ចាំផ្ទះបាយទទួល) |
| **Status: Preparing**| `#3B82F6` (Blue) | `bg-blue-500` | ចុងភៅកំពុងចម្អិន (Cooking in progress) |
| **Status: Ready** | `#10B981` (Green) | `bg-emerald-500` | ម្ហូបឆ្អិនរួចរាល់ (រួចរាល់សម្រាប់លើកជូនភ្ញៀវ) |
| **Status: Completed**| `#64748B` (Slate) | `bg-slate-500` | ការកម្ម៉ង់បានបញ្ចប់ និងទូទាត់រួចរាល់ |
| **Status: Cancelled**| `#EF4444` (Red) | `bg-red-500` | ការលុបចោលការកម្ម៉ង់ |

* **Typography:** `Inter` ឬ `Plus Jakarta Sans` សម្រាប់ភាសាអង់គ្លេស និង `Kantumruy Pro` សម្រាប់ភាសាខ្មែរ ដើម្បីភាពច្បាស់ និងងាយស្រួលអានលើគ្រប់អេក្រង់។
* **Responsive Breakpoints:** Mobile First (`< 640px`), Tablet (`640px - 1024px`), Desktop/Kitchen KDS (`> 1024px`)។

---

### 1.2 Layout & Wireframe Specifications

#### ក. អេក្រង់សម្រាប់អតិថិជន (Customer View Layout)
```
┌─────────────────────────────────────────────────────────────┐
│ 🍽️ FoodieHub  [ Table: 05 ▾ ]            [ 🛒 Cart (3) ]   │
├─────────────────────────────────────────────────────────────┤
│ 🔍 [ Search favorite food or drinks...                    ] │
├─────────────────────────────────────────────────────────────┤
│ [All]  [🔥 Popular]  [🥗 Appetizers]  [🍲 Main]  [🍹 Drinks] │
├─────────────────────────────────────────────────────────────┤
│  MENU GRID                                                  │
│  ┌───────────────────────┐       ┌───────────────────────┐  │
│  │ [ Image: Khmer Curry ]│       │ [ Image: Beef Lok Lak]│  │
│  │ Khmer Red Curry       │       │ Beef Lok Lak with Egg │  │
│  │ Rich coconut curry... │       │ Tender beef cubes...  │  │
│  │ $6.50   [ + Add ]     │       │ $7.00   [ + Add ]     │  │
│  └───────────────────────┘       └───────────────────────┘  │
│  ┌───────────────────────┐       ┌───────────────────────┐  │
│  │ [ Image: Iced Coffee ]│       │ [ Image: Mango Sticky]│  │
│  │ Iced Latte Coffee     │       │ Mango Sticky Rice     │  │
│  │ Fresh brewed beans... │       │ Sweet ripe mango...   │  │
│  │ $2.50   [ + Add ]     │       │ $3.50   [ + Add ]     │  │
│  └───────────────────────┘       └───────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│ 🛒 Total: $19.50 | 3 Items        [ View Cart & Order ➔ ]   │
└─────────────────────────────────────────────────────────────┘
```

#### ខ. ផ្ទាំងផ្ទះបាយ និងគ្រប់គ្រង (Kitchen Display System - KDS Wireframe)
```
┌─────────────────────────────────────────────────────────────┐
│ 👨‍🍳 KITCHEN DISPLAY SYSTEM          [Staff: Chef John] [🚪]│
├──────────────────────┬──────────────────────┬───────────────┤
│ 🟡 PENDING (2)       │ 🔵 PREPARING (1)     │ 🟢 READY (1)  │
├──────────────────────┼──────────────────────┼───────────────┤
│ ┌──────────────────┐ │ ┌──────────────────┐ │ ┌───────────┐ │
│ │ Order #104 (T-03)│ │ │ Order #102 (T-01)│ │ │Order #101 │ │
│ │ 3 mins ago       │ │ │ 12 mins ago      │ │ │Table 05   │ │
│ │ • 1x Lok Lak     │ │ │ • 2x Khmer Curry │ │ │• 1x Coffee│ │
│ │   [Note: No egg] │ │ │   [Note: Spicy]  │ │ │           │ │
│ │ • 1x Iced Tea    │ │ │                  │ │ │ [Done]    │ │
│ │ [Accept / Cook]  │ │ │ [Mark as Ready]  │ │ │           │ │
│ └──────────────────┘ │ └──────────────────┘ │ └───────────┘ │
└──────────────────────┴──────────────────────┴───────────────┘
```

---

## 2. Detailed ERD & Database Schema

### 2.1 Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS {
        INTEGER id PK "Auto-increment"
        TEXT username "Unique, Not Null"
        TEXT password "Hashed bcrypt"
        TEXT role "'admin' or 'kitchen'"
        DATETIME createdAt "Default CURRENT_TIMESTAMP"
    }

    CATEGORIES {
        INTEGER id PK "Auto-increment"
        TEXT name "Unique, Not Null"
        TEXT icon "Lucide icon name"
        TEXT description
    }

    MENU_ITEMS {
        INTEGER id PK "Auto-increment"
        TEXT name "Not Null"
        TEXT description
        REAL price "Not Null, Check >= 0"
        TEXT image "URL / path"
        INTEGER isAvailable "1 = true, 0 = false"
        INTEGER categoryId FK "References CATEGORIES(id)"
        DATETIME createdAt "Default CURRENT_TIMESTAMP"
    }

    ORDERS {
        INTEGER id PK "Auto-increment"
        INTEGER tableNumber "Not Null"
        TEXT customerNotes
        REAL totalAmount "Not Null"
        TEXT status "'pending', 'preparing', 'ready', 'completed', 'cancelled'"
        DATETIME createdAt "Default CURRENT_TIMESTAMP"
        DATETIME updatedAt "Default CURRENT_TIMESTAMP"
    }

    ORDER_ITEMS {
        INTEGER id PK "Auto-increment"
        INTEGER orderId FK "References ORDERS(id) ON DELETE CASCADE"
        INTEGER menuItemId FK "References MENU_ITEMS(id)"
        INTEGER quantity "Not Null, Check >= 1"
        REAL unitPrice "Price at time of order"
    }

    CATEGORIES ||--o{ MENU_ITEMS : "has"
    ORDERS ||--|{ ORDER_ITEMS : "contains"
    MENU_ITEMS ||--o{ ORDER_ITEMS : "included_in"
```

### 2.2 SQL DDL (SQLite Schema Script)

```sql
-- 1. Table Users
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL UNIQUE,
    password TEXT NOT NULL,
    role TEXT CHECK(role IN ('admin', 'kitchen')) NOT NULL DEFAULT 'kitchen',
    createdAt DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 2. Table Categories
CREATE TABLE IF NOT EXISTS categories (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL UNIQUE,
    icon TEXT DEFAULT 'Utensils',
    description TEXT
);

-- 3. Table MenuItems
CREATE TABLE IF NOT EXISTS menu_items (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    description TEXT,
    price REAL NOT NULL CHECK(price >= 0),
    image TEXT,
    isAvailable INTEGER NOT NULL DEFAULT 1,
    categoryId INTEGER NOT NULL,
    createdAt DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (categoryId) REFERENCES categories(id) ON DELETE RESTRICT
);

-- 4. Table Orders
CREATE TABLE IF NOT EXISTS orders (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tableNumber INTEGER NOT NULL,
    customerNotes TEXT,
    totalAmount REAL NOT NULL DEFAULT 0.0,
    status TEXT CHECK(status IN ('pending', 'preparing', 'ready', 'completed', 'cancelled')) NOT NULL DEFAULT 'pending',
    createdAt DATETIME DEFAULT CURRENT_TIMESTAMP,
    updatedAt DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 5. Table OrderItems
CREATE TABLE IF NOT EXISTS order_items (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    orderId INTEGER NOT NULL,
    menuItemId INTEGER NOT NULL,
    quantity INTEGER NOT NULL CHECK(quantity > 0),
    unitPrice REAL NOT NULL,
    FOREIGN KEY (orderId) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (menuItemId) REFERENCES menu_items(id) ON DELETE RESTRICT
);

-- Indexes for Fast Query Performance
CREATE INDEX IF NOT EXISTS idx_menu_items_category ON menu_items(categoryId);
CREATE INDEX IF NOT EXISTS idx_orders_status ON orders(status);
CREATE INDEX IF NOT EXISTS idx_order_items_orderId ON order_items(orderId);
```

### 2.3 ការវិភាគកម្រិត Normalization (Normalization Analysis)
* **1NF (First Normal Form):** រាល់ Attribute ទាំងអស់ជាតម្លៃទោល (Atomic Values) គ្មានជួរទិន្នន័យដដែលៗ (Repeating Groups)។ Order items ត្រូវបានបំបែកចេញជា Table `order_items` ដោយឡែក។
* **2NF (Second Normal Form):** គ្រប់ Non-key Attributes ទាំងអស់អាស្រ័យទាំងស្រុងលើ Primary Key (No partial dependencies)។
* **3NF (Third Normal Form):** គ្មាន transitive dependency។ ឧទាហរណ៍ `unitPrice` ត្រូវបានរក្សាទុកក្នុង `order_items` ដើម្បីការពារការផ្លាស់ប្តូរតម្លៃម្ហូបនាពេលអនាគតមិនឱ្យប៉ះពាល់ដល់ប្រវត្តិនៃការលក់ចាស់ៗ។

---

## 3. System Architecture & Component Breakdown

```mermaid
graph TB
    subgraph Client [Frontend: React 18 + Tailwind CSS]
        direction TB
        App[App Root / Router]
        CustomerApp[Customer Portal]
        KitchenApp[Kitchen Display KDS]
        AdminApp[Admin Management Portal]

        subgraph CustomerComponents [Customer Components]
            Header[Header & TableSelector]
            CategoryFilter[Category Nav Pills]
            MenuGrid[Dish Cards Grid]
            CartModal[Slide-over Cart]
            OrderStatus[Live Order Tracker]
        end

        subgraph AdminComponents [Staff & Admin Components]
            OrderBoard[Kanban Order Board]
            MenuCRUD[Dish Form Modal & Table]
            AnalyticsCard[Revenue & Stats Cards]
        end
    end

    subgraph Server [Backend: Express.js REST API]
        direction TB
        ServerEntry[server.js - Middleware: CORS, JSON]
        AuthMW[JWT Verification Middleware]

        subgraph Routers [API Routers]
            AuthRouter[/api/auth]
            MenuRouter[/api/menu]
            OrderRouter[/api/orders]
            StatsRouter[/api/stats]
        end

        subgraph Controllers [Business Logic]
            AuthController[Auth Controller]
            MenuController[Menu Controller]
            OrderController[Order Controller]
            StatsController[Analytics Controller]
        end

        DBAdapter[Database Service / better-sqlite3]
    end

    subgraph Storage [Database Engine]
        SQLiteFile[(restaurant.db)]
    end

    CustomerApp --> CustomerComponents
    KitchenApp --> AdminComponents
    AdminApp --> AdminComponents

    CustomerComponents -->|Fetch API / JSON| Routers
    AdminComponents -->|Fetch API / Bearer Token| Routers

    Routers --> AuthMW
    AuthMW --> Controllers
    Controllers --> DBAdapter
    DBAdapter --> SQLiteFile
```

---

## 4. RESTful API Contract Specification

### 4.1 Authentication Endpoints
| Method | Endpoint | Access | Body Payload | Response (200/201) |
|---|---|---|---|---|
| `POST` | `/api/auth/login` | Public | `{ username, password }` | `{ token, user: { id, username, role } }` |
| `GET` | `/api/auth/me` | Protected | None (Bearer Token) | `{ user: { id, username, role } }` |

### 4.2 Categories & Menu Items Endpoints
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/categories` | Public | យកបញ្ជីប្រភេទមុខម្ហូបទាំងអស់ |
| `GET` | `/api/menu` | Public | យកបញ្ជីមុខម្ហូបទាំងអស់ (អាច filter តាម `?category=&search=`) |
| `POST` | `/api/menu` | Staff/Admin | បង្កើតមុខម្ហូបថ្មី |
| `PUT` | `/api/menu/:id` | Staff/Admin | កែប្រែព័ត៌មានមុខម្ហូប (ឈ្មោះ, តម្លៃ, រូបភាព...) |
| `PATCH`| `/api/menu/:id/toggle` | Staff/Admin | ប្តូរស្ថានភាព `isAvailable` (1 ឬ 0) |
| `DELETE`| `/api/menu/:id` | Admin | លុបមុខម្ហូបចេញ |

### 4.3 Orders Endpoints
| Method | Endpoint | Access | Request Body | Description |
|---|---|---|---|---|
| `POST` | `/api/orders` | Public | `{ tableNumber: 5, customerNotes: "...", items: [{ menuItemId: 1, quantity: 2 }] }` | បង្កើត Order ថ្មី |
| `GET` | `/api/orders` | Staff/Admin | Query: `?status=pending,preparing` | ទាញយកបញ្ជី Order សម្រាប់ផ្ទះបាយ |
| `GET` | `/api/orders/:id` | Public | None | ពិនិត្យមើលស្ថានភាព Order សម្រាប់ភ្ញៀវ |
| `PATCH`| `/api/orders/:id/status`| Staff/Admin | `{ status: "preparing" }` | ប្តូរ Status Order (`preparing`, `ready`, `completed`) |

### 4.4 Analytics & Reports Endpoints
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/stats/summary` | Admin | របាយការណ៍សង្ខេប (Total Revenue, Active Orders, Completed Orders) |

---

## 5. Professional Project Directory Structure (Enterprise-Grade Modular Architecture)

គម្រោងត្រូវបានរៀបចំឡើងតាមស្តង់ដារ **Professional Layered & Feature-Driven Architecture** ដែលអនុវត្តតាមគោលការណ៍ **Separation of Concerns (SoC)**, **Single Responsibility Principle (SRP)** និង **DRY (Don't Repeat Yourself)** ដើម្បីធានាបាននូវ Maintainability, Scalability, និង Testability ក្នុងកម្រិតឧស្សាហកម្ម៖

### 5.1 Comprehensive Monorepo File Tree

```
restaurant-ordering-system/
│
├── 📁 .github/                              # CI/CD Workflows & Issue Templates
│   └── workflows/
│       └── node-ci.yml                      # Automated linting & build pipeline
│
├── 📁 backend/                              # Node.js + Express.js REST API Server
│   ├── 📁 data/                             # Persistent Storage & Backups
│   │   ├── restaurant.db                    # SQLite Database File
│   │   └── restaurant.db-journal            # Write-Ahead Log (WAL)
│   │
│   ├── 📁 database/                         # Database Migration & Seeding Engine
│   │   ├── 📁 migrations/                   # DDL Migration Scripts
│   │   │   ├── 001_initial_schema.sql       # Baseline tables creation
│   │   │   └── 002_add_indexes.sql          # Performance optimization indexes
│   │   ├── 📁 seeders/                      # Pre-populated Demo/Production Data
│   │   │   ├── categorySeeder.js            # Appetizers, Mains, Drinks, Desserts
│   │   │   ├── menuItemSeeder.js            # Sample dishes with realistic prices & images
│   │   │   └── userSeeder.js                # Default Admin & Kitchen Staff credentials
│   │   └── migrate.js                       # Migration runner CLI script
│   │
│   ├── 📁 src/                              # Application Source Code
│   │   ├── 📁 config/                       # Centralized Configurations
│   │   │   ├── env.config.js                # Validated Environment Variables (dotenv)
│   │   │   ├── database.js                  # better-sqlite3 singleton connection & PRAGMAs
│   │   │   └── constants.js                 # HTTP status codes, Order status enums, Roles
│   │   │
│   │   ├── 📁 middlewares/                  # Express Custom Middlewares
│   │   │   ├── auth.middleware.js           # JWT Bearer Token verification
│   │   │   ├── role.middleware.js           # Role-Based Access Control (RBAC: Admin vs Kitchen)
│   │   │   ├── validate.middleware.js       # Request Body validation runner
│   │   │   ├── error.middleware.js          # Centralized Global Error Handler (formats JSON error)
│   │   │   └── logger.middleware.js         # HTTP Request logging & execution time
│   │   │
│   │   ├── 📁 validations/                  # Input Validation Schemas
│   │   │   ├── auth.validation.js           # Login payload rules
│   │   │   ├── menu.validation.js           # Item creation/update rules (price > 0, etc.)
│   │   │   └── order.validation.js          # Order items structure & table number validation
│   │   │
│   │   ├── 📁 controllers/                  # HTTP Request Handlers (Parses request, calls service)
│   │   │   ├── auth.controller.js           # Handle staff login & token issuing
│   │   │   ├── category.controller.js       # Handle category listing & CRUD
│   │   │   ├── menu.controller.js           # Handle menu catalog & stock toggle
│   │   │   ├── order.controller.js          # Handle order placement, status change & retrieval
│   │   │   └── stats.controller.js          # Handle sales analytics & dashboard metrics
│   │   │
│   │   ├── 📁 services/                     # Business Logic Layer (Pure domain logic)
│   │   │   ├── auth.service.js              # Password hashing & JWT signing logic
│   │   │   ├── menu.service.js              # Menu query filters, pagination & availability logic
│   │   │   ├── order.service.js             # Order transaction logic (Order + OrderItems atomic commit)
│   │   │   └── stats.service.js             # Aggregations: revenue calculation & sales charts
│   │   │
│   │   ├── 📁 repositories/                 # Data Access Layer (SQL Prepared Statements)
│   │   │   ├── user.repository.js           # Users table direct SQL queries
│   │   │   ├── menu.repository.js           # Menu items & categories direct SQL queries
│   │   │   └── order.repository.js          # Orders & order_items transactional SQL queries
│   │   │
│   │   ├── 📁 routes/                       # Express Route Definitions
│   │   │   ├── 📁 api/
│   │   │   │   └── 📁 v1/                   # REST API Version 1
│   │   │   │       ├── auth.routes.js       # /api/v1/auth
│   │   │   │       ├── menu.routes.js       # /api/v1/menu
│   │   │   │       ├── order.routes.js      # /api/v1/orders
│   │   │   │       └── stats.routes.js      # /api/v1/stats
│   │   │   └── index.js                     # Root router aggregator
│   │   │
│   │   ├── 📁 utils/                        # Shared Utilities & Helpers
│   │   │   ├── apiError.js                  # Custom Operational Error class (HTTP status, message)
│   │   │   ├── apiResponse.js               # Standardized JSON response envelope
│   │   │   └── asyncHandler.js              # Async controller wrapper (eliminates try/catch boilerplate)
│   │   │
│   │   ├── app.js                           # Express application factory & middleware setup
│   │   └── server.js                        # HTTP server bootstrap & graceful shutdown handler
│   │
│   ├── 📁 tests/                            # Automated Tests
│   │   ├── 📁 integration/                  # API endpoint integration tests
│   │   │   ├── auth.test.js
│   │   │   └── order.test.js
│   │   └── 📁 unit/                         # Services unit tests
│   │       └── orderService.test.js
│   │
│   ├── .env.example                         # Template for environment variables (PORT, JWT_SECRET...)
│   ├── .gitignore                           # Backend ignore rules (node_modules, *.db, *.log)
│   └── package.json                         # Dependencies (express, better-sqlite3, bcryptjs, jsonwebtoken, cors)
│
├── 📁 frontend/                             # React.js SPA (Vite + Tailwind CSS)
│   ├── 📁 public/                           # Static assets served as-is
│   │   ├── favicon.ico
│   │   └── 📁 images/                       # Sample high-res dish photos
│   │       ├── amok.jpg
│   │       ├── lok-lak.jpg
│   │       └── iced-latte.jpg
│   │
│   ├── 📁 src/                              # React Client Source Code
│   │   ├── 📁 assets/                       # Imported styles, svgs, and fonts
│   │   │   └── logo.svg
│   │   │
│   │   ├── 📁 api/                          # Centralized HTTP Client
│   │   │   ├── axiosClient.js               # Axios instance with BaseURL & Bearer interceptors
│   │   │   ├── authApi.js                   # Auth endpoints calls
│   │   │   ├── menuApi.js                   # Menu & category API calls
│   │   │   └── orderApi.js                  # Order creation & status update calls
│   │   │
│   │   ├── 📁 components/                   # Reusable UI Component Library
│   │   │   ├── 📁 ui/                       # Primitive / Atomic Design Components
│   │   │   │   ├── Button.jsx               # Variants: primary, secondary, danger, outline
│   │   │   │   ├── Badge.jsx                # Status badges (pending, preparing, ready...)
│   │   │   │   ├── Input.jsx                # Styled text inputs & search bars
│   │   │   │   ├── Modal.jsx                # Accessible modal overlay dialog
│   │   │   │   ├── Spinner.jsx              # Loading spinner animation
│   │   │   │   └── EmptyState.jsx           # Displayed when cart or order list is empty
│   │   │   │
│   │   │   ├── 📁 layout/                   # Layout wrappers
│   │   │   │   ├── CustomerNavbar.jsx       # Branding, Table indicator & Cart trigger button
│   │   │   │   ├── AdminNavbar.jsx          # Admin top bar with user profile & logout
│   │   │   │   ├── AdminSidebar.jsx         # Navigation for Orders, Menu CRUD, Analytics
│   │   │   │   └── Footer.jsx               # Footer credits & system status
│   │   │   │
│   │   │   └── 📁 feedback/                 # Feedback & Alert widgets
│   │   │       ├── ToastNotification.jsx    # Pop-up alerts (success, error, warning)
│   │   │       └── ConfirmDialog.jsx        # Confirmation modal (Cancel order, delete dish)
│   │   │
│   │   ├── 📁 features/                     # Feature-Driven Modular Folders
│   │   │   ├── 📁 customer/                 # Customer Ordering Domain
│   │   │   │   ├── 📁 components/
│   │   │   │   │   ├── TableSelectorModal.jsx   # Select table # (1-20)
│   │   │   │   │   ├── CategoryPills.jsx        # Horizontal category filter list
│   │   │   │   │   ├── DishCard.jsx             # Dish item card with price & add button
│   │   │   │   │   ├── DishDetailModal.jsx      # Dish modal for notes & quantity selection
│   │   │   │   │   ├── CartDrawer.jsx           # Slide-over cart review & checkout
│   │   │   │   │   └── OrderTrackerCard.jsx     # Live progress bar & status tracker
│   │   │   │   └── CustomerMenuPage.jsx     # Main customer ordering screen
│   │   │   │
│   │   │   ├── 📁 kitchen/                  # Kitchen Display System (KDS) Domain
│   │   │   │   ├── 📁 components/
│   │   │   │   │   ├── OrderTicketCard.jsx      # Ticket with timer, items, notes & action buttons
│   │   │   │   │   └── KanbanColumn.jsx         # Status column (Pending, Preparing, Ready)
│   │   │   │   └── KitchenBoardPage.jsx     # Full-screen Kanban kitchen display
│   │   │   │
│   │   │   ├── 📁 admin/                    # Store Management Domain
│   │   │   │   ├── 📁 components/
│   │   │   │   │   ├── MenuTable.jsx            # Data table of all dishes with search & pagination
│   │   │   │   │   ├── DishFormModal.jsx        # Add / Edit dish form (name, price, category, photo)
│   │   │   │   │   ├── AvailabilityToggle.jsx   # One-click instant stock toggle switch
│   │   │   │   │   └── MetricsGrid.jsx          # KPI Cards (Today's Revenue, Total Orders)
│   │   │   │   ├── MenuManagementPage.jsx   # Admin menu CRUD page
│   │   │   │   └── DashboardPage.jsx        # Analytics overview page
│   │   │   │
│   │   │   └── 📁 auth/                     # Authentication Domain
│   │   │       └── LoginPage.jsx            # Staff & Manager login portal
│   │   │
│   │   ├── 📁 context/                      # React Context Global State
│   │   │   ├── CartContext.jsx              # Cart items, tableNumber, total calculation, notes
│   │   │   ├── AuthContext.jsx              # Current user token, role & logout function
│   │   │   └── ToastContext.jsx             # Global toast notification provider
│   │   │
│   │   ├── 📁 hooks/                        # Custom React Hooks
│   │   │   ├── useMenu.js                   # Fetching & filtering menu items with cache
│   │   │   ├── useOrders.js                 # Polling / fetching active orders for kitchen
│   │   │   ├── useLocalStorage.js           # Sync table selection & cart to localStorage
│   │   │   └── useDebounce.js               # Debounce hook for real-time dish search
│   │   │
│   │   ├── 📁 routes/                       # Client-side Routing (React Router v6)
│   │   │   ├── AppRoutes.jsx                # Route definitions & switches
│   │   │   └── ProtectedRoute.jsx           # Guard protecting Admin & Kitchen routes
│   │   │
│   │   ├── 📁 utils/                        # Formatting & Helper Functions
│   │   │   ├── formatCurrency.js            # Format numbers to USD currency ($0.00)
│   │   │   ├── formatDate.js                # Format timestamps (e.g. "5 mins ago")
│   │   │   └── statusStyles.js              # Dynamic color classes based on order status
│   │   │
│   │   ├── App.jsx                          # Main App Shell & Providers injection
│   │   ├── index.css                        # Tailwind CSS directives & custom scrollbars
│   │   └── main.jsx                         # React DOM root entry
│   │
│   ├── .env.example                         # Frontend envs (VITE_API_BASE_URL=http://localhost:5000/api/v1)
│   ├── .gitignore                           # Frontend ignore rules (node_modules, dist)
│   ├── index.html                           # HTML5 template
│   ├── postcss.config.js                    # PostCSS configuration
│   ├── tailwind.config.js                   # Custom theme colors, fonts & plugins
│   ├── vite.config.js                       # Vite configuration & proxy settings
│   └── package.json                         # Dependencies (react, react-router-dom, lucide-react, axios)
│
├── 📁 docs/                                 # Project Documentation & Architecture Artifacts
│   ├── API_DOCUMENTATION.md                 # Full OpenAPI / Postman collection guide
│   ├── DATABASE_SCHEMA.md                   # Data dictionary & indexing strategy
│   └── DEPLOYMENT_GUIDE.md                  # Instructions for production build & hosting
│
├── 📁 scripts/                              # Developer Automation Scripts
│   ├── setup.bat                            # Windows one-click install dependencies
│   └── start-dev.bat                        # Windows one-click run backend & frontend simultaneously
│
├── .editorconfig                            # Consistent indentation & line endings across IDEs
├── .gitignore                               # Root gitignore rules
├── package.json                             # Root package runner (runs frontend & backend concurrently)
├── week-1-wiki.md                           # Week 1: Planning & Requirements Specification
├── week-2-wiki.md                           # Week 2: UI/UX, ERD & Technical Architecture
└── README.md                                # Executive summary & Quickstart guide
```

---

### 5.2 គោលការណ៍ស្ថាបត្យកម្មដែលបានអនុវត្ត (Key Architectural Patterns Applied)

1. **Layered 3-Tier Architecture (Backend):**
   - **Controller Layer:** ទទួល Request ពី Client ត្រួតពិនិត្យ Input និងបញ្ជូនបន្ត (គ្មាន Business Logic នៅទីនេះ)។
   - **Service Layer:** ជាបេះដូងនៃ Business Logic (គណនាតម្លៃ, បញ្ចូលទិន្នន័យជា Transaction ដោយមិនឱ្យមានទិន្នន័យខូចខាត)។
   - **Repository / DAL:** សរសេរសំណួរ SQL Direct Query ទៅកាន់ Database ដោយប្រើ Prepared Statements ការពារ **SQL Injection 100%**។

2. **Feature-Driven Modular Structure (Frontend):**
   - បំបែកមុខងារទៅតាម Domain ច្បាស់លាស់ (`features/customer`, `features/kitchen`, `features/admin`, `features/auth`)។
   - វិធីសាស្ត្រនេះជួយឱ្យកូដមានភាពស្អាត ងាយស្រួលស្វែងរក និងមិនប៉ះពាល់គ្នាពេលក្រុមការងារច្រើននាក់សរសេររួមគ្នា។

3. **Standardized Response Envelope & Global Error Handling:**
   - រាល់ API Response ទាំងអស់ឆ្លើយតបជាទម្រង់ស្តង់ដារតែមួយ `{ success: true, data: ..., message: ... }`។
   - រាល់កំហុស (Errors) ត្រូវបានចាប់ដោយ `errorHandler` Middleware ដោយមិនបណ្តាលឱ្យ Server រលត់ (Crash) ឡើយ។

4. **API Versioning (`/api/v1/...`):**
   - ការដាក់ Versioning ធានាថាការកែលម្អប្រព័ន្ធនាពេលអនាគត (e.g., Mobile App Native) មិនប៉ះពាល់ដល់ Client ចាស់ៗ។

---

---

## 6. Data Flow Diagrams (DFD)

### 6.1 DFD Level 0 (Context Diagram)

```mermaid
flowchart TD
    Customer[👤 Customer]
    Staff[👨‍🍳 Kitchen Staff / Admin]
    System((🍽️ Restaurant Ordering System))

    Customer -->|1. ជ្រើសរើសមុខម្ហូប & បញ្ជាទិញ| System
    System -->|2. លេខវិក្កយបត្រ & ស្ថានភាព Order| Customer

    System -->|3. បង្ហាញ Order ថ្មីដែលទើបចូល| Staff
    Staff -->|4. ប្តូរ Status / គ្រប់គ្រងមុខម្ហូប| System
```

### 6.2 DFD Level 1 (Subsystems & Data Stores)

```mermaid
flowchart TD
    Customer[👤 Customer]
    Kitchen[👨‍🍳 Kitchen Staff]
    
    subgraph Processes [Processes]
        P1[1.0 ជ្រើសរើស & ស្វែងរកមុខម្ហូប]
        P2[2.0 គ្រប់គ្រងកន្ត្រក & បញ្ជាទិញ]
        P3[3.0 ទទួល & ចម្អិនម្ហូប]
        P4[4.0 គ្រប់គ្រងមុខម្ហូប & ស្តុក]
    end

    subgraph DataStores [Data Stores]
        D1[(Categories & Menu Items)]
        D2[(Orders & Order Items)]
    end

    D1 -->|បញ្ជីមុខម្ហូប| P1
    P1 -->|មុខម្ហូបដែលបានរើស| Customer

    Customer -->|បញ្ជាក់ការទិញ| P2
    P2 -->|កត់ត្រា Order| D2

    D2 -->|Order សកម្ម| P3
    Kitchen -->|ប្តូរ Status| P3
    P3 -->|Update Status| D2

    Kitchen -->|បន្ថែម/កែប្រែម្ហូប| P4
    P4 -->|Update Menu| D1
```

---
**Approved By:** Software Architecture Review Committee  
**Readiness:** Ready for Implementation 🚀
