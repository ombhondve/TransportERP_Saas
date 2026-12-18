# TransportERP — Transport & Fleet Management SaaS

TransportERP is a multi-tenant ERP platform designed to help transport companies manage fleet operations, logistics, finance, inventory, and day-to-day business activities from one system.

## 1. Problem Statement
Transport businesses often depend on disconnected tools and manual records to manage bookings, LR/Bilty documents, trips, vehicles, expenses, billing, and branch operations. This makes tracking, reporting, and coordination difficult.

## 2. Why We Built It
We built TransportERP to bring essential transport and fleet operations into one organized platform, while supporting multiple companies and branches.

## 3. Our Solution
The platform combines transport operations, fleet management, inventory, accounting, HR, and SaaS administration. Each tenant's operational data is scoped to its company.

## 4. Key Features
- Booking, Bilty/LR, Challan, trip sheets, tracking, and proof of delivery
- Vehicle, diesel, tyre, and maintenance management
- Inventory, purchase orders, and goods receipt
- GST invoicing, receipts, expenses, and financial reports
- Employee, driver, attendance, and payroll management
- Multi-branch operations, role-based access, and tenant administration
- SuperAdmin portal for companies, plans, subscriptions, and platform settings
- Driver and customer portals

## 5. Technology Stack
- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Backend:** Laravel 12, PHP 8.2+
- **Database:** MySQL
- **Authentication:** Laravel Sanctum
- **Testing:** Playwright and PHPUnit

## 6. Architecture
TransportERP follows a multi-tenant SaaS architecture with a Next.js frontend and Laravel REST API. It separates the public website, SuperAdmin control panel, and company ERP dashboard. Tenant operations are scoped by the authenticated user's company, with transactional handling for important multi-record operations.

## 7. Challenges & Learning
Key engineering areas include tenant data isolation, role-based permissions, transactional business workflows, sequential document numbering, multi-branch operations, and consistent GST-aware business records.

## Project Structure
- `frontend/` — Next.js application
- `backend/` — Laravel API
- `docs/` — Project documentation and screenshots

## Status
This repository currently contains project documentation. Application source code and setup instructions should be added when the corresponding source files are published.
