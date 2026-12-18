# TransportERP — Multi-Tenant Transport, Fleet & Logistics SaaS

**TransportERP** is a full-stack, multi-tenant Software-as-a-Service (SaaS) Enterprise Resource Planning platform built for Indian transport companies, fleet operators, logistics providers, and multi-branch goods carriers.

It unifies **public SaaS onboarding**, **SuperAdmin tenant & subscription management**, and **end-to-end transport ERP operations** (Bilty/LR, Challan, Trip Tracking, GST Billing, Accounting, Tyre & Diesel Control, Workshop, and HR) in one platform.

---

## 1. Platform Surfaces

TransportERP is organized into three distinct application surfaces:

### A. Public Marketing & Lead Capture Website
- **Routes:** `/home`, `/features`, `/pricing`, `/about`, `/contact`, `/privacy`, `/terms`
- **Purpose:** Product showcase, dynamic subscription plan display (`GET /api/public/plans`), and demo/sales inquiry capture (`POST /api/public/inquiries`) that feeds directly into the SuperAdmin onboarding pipeline.

### B. SuperAdmin Platform Console (`/superadmin`)
- **Login:** `/superadmin/login`
- **Purpose:** SaaS owner control plane for managing tenant companies, subscription plans, active subscriptions, platform users, support tickets, analytics, audit logs, and global platform settings.
- **Key Modules:**
  - **Companies:** Onboard new transport companies, assign branches/plans, suspend/activate tenants.
  - **Plans & Subscriptions:** Configure pricing tiers, vehicle/branch/user limits, and billing cycles.
  - **Users & Support:** Platform-wide user directory, support ticket handling, and trash/restore management.
  - **Analytics & Audit Logs:** Tenant growth, revenue metrics, and system-wide activity trails.

### C. Tenant ERP Dashboard (`/dashboard` & `/login`)
- **Login:** `/login` (role-aware redirect to `/dashboard`, `/superadmin`, `/mobile/driver-app`, or `/mobile/customer-app`)
- **Purpose:** Daily operations, fleet control, GST accounting, inventory, and branch management scoped strictly to the authenticated company (`company_id`).

---

## 2. Core ERP Modules

| Domain | Key Capabilities |
| :--- | :--- |
| **Transport & Dispatch** | Booking Orders, Digital Bilty / Lorry Receipt (LR), Challan / Manifest, Trip Sheet & Live Tracking, Proof of Delivery (POD), Trip Settlement |
| **Fleet, Diesel & Tyres** | Vehicle Master, Fitness/Permit/Insurance Compliance, Diesel In/Out & Mileage Tracking, Tyre Inventory, Tyre Fitment/Rotation & Scrap Management |
| **Workshop & Inventory** | Job Cards, Spare Parts Stock, Purchase Indents, Purchase Orders (PO), Goods Receipt Notes (GRN), Stock Transfers |
| **Finance & GST Accounting** | Freight Tax Invoices (CGST/SGST/IGST), Payment Receipts, Vendor Payments, Expense Vouchers, Party & Vehicle Ledgers, Trial Balance, P&L, Balance Sheet |
| **HR & Crew** | Employees, Drivers & Cleaners, Attendance, Salary/Payroll, Advances & Settlements, Role-Based Access Control (RBAC) |
| **CRM & Masters** | Customers, Consignors/Consignees, Vendors, Brokers, Branches, Routes, Commodities, Print Templates & Branded ERP Vouchers |
| **Mobile Portals** | Driver App (`/mobile/driver-app`) and Customer Portal (`/mobile/customer-app`) |

---

## 3. Tech Stack

### Frontend (`frontend/`)
- **Framework:** Next.js (App Router) + React + TypeScript
- **Styling & UI:** Tailwind CSS, Radix UI primitives, Lucide Icons, Sonner toasts
- **Testing:** Playwright (`@playwright/test`) for browser E2E & visual verification

### Backend (`backend/`)
- **Framework:** Laravel 12 (`laravel/framework ^12.0`) on PHP `^8.2`
- **Authentication:** Laravel Sanctum (`laravel/sanctum ^4.0`) with role & tenant middleware (`CheckSuperAdmin`, company scoping)
- **Database:** MySQL (with database-backed sessions, cache, and queues)
- **API Docs:** L5-Swagger (`darkaonline/l5-swagger ^9.0`)
- **Testing:** PHPUnit (`phpunit/phpunit ^11.5.3`)

---

## 4. Architecture & Engineering Standards

- **Multi-Tenant Isolation:** Every tenant query, `Rule::unique`, and `Rule::exists` check is scoped to `auth()->user()->company_id`.
- **Transactional Integrity:** Multi-table writes (such as Bilty + line items, Challan + LR links, Invoices + allocations) are wrapped in `DB::transaction`.
- **Sequential Document Codes:** Transactional numbers (LR/Bilty No, Challan No, PO No, Invoice No, Voucher No) are auto-generated sequentially per tenant via `SequentialNumberService`.
- **Unified Branded Print Engine:** All printable documents (Bilty/LR, Challan, PO, Tax Invoice, Payment/Expense Vouchers) use `printErpVoucher` (`@/lib/print-receipt`) hydrated with company branding, GSTIN/PAN, bank details, and dynamic per-document layouts.

---

## 5. Repository Structure

```text
transporterp/
├── backend/                 # Laravel 12 REST API, migrations, seeders, controllers & tests
├── frontend/                # Next.js App Router SaaS frontend (Website, SuperAdmin, ERP)
├── website/                 # Extracted copy of public website frontend & backend files
├── frontend-copy/           # Extracted copy of SuperAdmin frontend pages & components
├── backend-copy/            # Extracted copy of SuperAdmin backend controllers & middleware
└── security_audit_report.md # Security & E2E audit notes
```

---

## 6. Local Development Setup

### Prerequisites
- **PHP 8.2+** & **Composer**
- **Node.js 18+** & **npm**
- **MySQL 8+**

### 1. Backend Setup (`backend/`)
```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
```
Configure your database credentials in `backend/.env` (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, `APP_URL=http://localhost:8000`, `FRONTEND_URL=http://localhost:3000`), then run migrations and start the API server:
```bash
php artisan migrate --seed
php artisan serve --host=127.0.0.1 --port=8000
```

### 2. Frontend Setup (`frontend/`)
```bash
cd frontend
npm install
```
Ensure `BACKEND_INTERNAL_URL=http://127.0.0.1:8000` and `NEXT_PUBLIC_APP_URL=http://localhost:3000` are set in `frontend/.env.local`, then start the Next.js dev server:
```bash
npm run dev
```

Open **http://localhost:3000** in your browser (`/home` for the public website, `/login` for the ERP dashboard, `/superadmin/login` for the SuperAdmin console).

---

## 7. Verification & Testing

### Backend
```bash
cd backend
php artisan test
php -l app/Http/Controllers/API/SuperAdmin/SuperAdminPlatformController.php
```

### Frontend
```bash
cd frontend
npx tsc --noEmit
npm run lint
npm run build
npm run test:browser
```
