# TransportERP — Transport, Fleet & Logistics Management SaaS

TransportERP is a multi-tenant Enterprise Resource Planning (ERP) platform designed for transport companies, fleet operators, logistics providers, and goods carriers. It brings daily transport operations and supporting business processes into one platform, helping companies manage bookings, vehicles, trips, documents, inventory, finance, employees, and branches.

The platform also includes a SaaS administration layer for managing customer companies, subscription plans, users, and platform-level operations.

---

## 1. Problem Statement

Transport businesses handle many connected activities every day, including customer bookings, LR/Bilty preparation, challans, vehicle allocation, trip tracking, fuel expenses, maintenance, payments, and GST billing.

When these activities are managed through paper registers, spreadsheets, or separate applications, businesses can face:

- Duplicate data entry and disconnected records.
- Difficulty tracking vehicles, trips, and delivery status.
- Delays in preparing transport documents and invoices.
- Limited visibility into fuel, tyre, maintenance, and operating costs.
- Challenges coordinating multiple branches, employees, and customers.
- Difficulty generating consistent financial and operational reports.

These problems make it harder for transport businesses to maintain accurate records and monitor daily operations.

## 2. Why We Built It

We built TransportERP to bring the major activities of a transport business into one organized system.

The goal is to provide transport companies with a central platform to manage their operations, reduce dependence on manual records, improve coordination between departments, and get a clearer view of business performance.

We also wanted the platform to support a SaaS model, where multiple transport companies can use the same application while keeping their business data separated.

## 3. Our Solution

TransportERP combines operational, administrative, and financial workflows in a single platform.

A company can manage customer bookings, generate transport documents, plan trips, monitor its fleet, maintain inventory, record expenses, create GST invoices, and manage employees. The platform also supports branch-level operations and role-based access.

The product is organized into three main areas:

- **Public Website:** Product information, pricing, and demo or sales inquiries.
- **SuperAdmin Console:** Platform-level management of companies, subscriptions, plans, users, support, and analytics.
- **Company ERP Dashboard:** Daily transport and business operations for each subscribed company.

This separation supports both the SaaS provider's administration and each transport company's day-to-day work.

## 4. Key Features

### Transport & Dispatch Management
- Manage customer bookings and transport orders.
- Create digital Bilty / Lorry Receipts (LR).
- Prepare challans and trip documents.
- Organize trip sheets, vehicle assignments, and delivery workflows.
- Maintain proof-of-delivery records and trip settlements.

### Fleet Management
- Maintain vehicle details and fleet records.
- Track fitness, permit, and insurance information.
- Record diesel purchases and consumption.
- Monitor vehicle mileage and operating expenses.
- Manage tyre inventory, fitment, rotation, and scrap records.
- Track workshop jobs and vehicle maintenance.

### Inventory & Purchasing
- Maintain spare-parts and stock records.
- Create purchase indents and purchase orders.
- Record Goods Receipt Notes (GRN).
- Manage stock transfers and inventory movement.

### Finance & GST Accounting
- Generate freight tax invoices with applicable CGST, SGST, and IGST details.
- Record customer receipts, vendor payments, and business expenses.
- Maintain party and vehicle ledgers.
- Support financial statements such as Trial Balance, Profit & Loss, and Balance Sheet.

### HR & Employee Management
- Maintain employee, driver, and cleaner records.
- Manage attendance and payroll-related information.
- Record advances and settlements.
- Apply role-based access permissions.

### Customer, Vendor & Branch Management
- Maintain customer, consignor, consignee, vendor, and broker records.
- Manage branches, routes, commodities, and business masters.
- Support company-branded printable ERP documents.

### SaaS Administration
- Onboard and manage transport companies.
- Configure subscription plans and billing cycles.
- Set plan limits for users, vehicles, and branches.
- Manage platform users, support tickets, and audit logs.
- View platform-level analytics and subscription information.

### Mobile Portals
- Provide a driver-facing portal for relevant driver workflows.
- Provide a customer-facing portal for customer interactions.

## 5. Technology Stack

### Frontend
- **Next.js** — Application framework and routing.
- **React** — Component-based user interface.
- **TypeScript** — Typed frontend development.
- **Tailwind CSS** — Styling and responsive layouts.
- **Radix UI** — Accessible interface primitives.
- **Lucide Icons** — Interface icons.

### Backend
- **Laravel 12** — Backend application and REST API.
- **PHP 8.2+** — Backend runtime.
- **Laravel Sanctum** — Authentication.
- **MySQL** — Relational database.
- **L5-Swagger** — API documentation.

### Testing
- **Playwright** — Browser-based end-to-end testing.
- **PHPUnit** — Backend testing.

## 6. Architecture

TransportERP follows a multi-tenant SaaS architecture.

### Application Layers

1. **Frontend Layer:** A Next.js application provides the public website, SuperAdmin console, and company ERP interface.
2. **API Layer:** Laravel exposes backend APIs and handles application workflows, authentication, validation, and business rules.
3. **Database Layer:** MySQL stores company, user, operational, inventory, and financial records.
4. **Access-Control Layer:** Authentication, role permissions, and company-level scoping control access to application data.

### Tenant Separation

Each transport company operates within its own company context. Operational queries and relevant validation rules are scoped to the authenticated user's company ID. This is intended to prevent one tenant from accessing another tenant's business records.

### Business Workflow Integrity

Important multi-record operations are handled through database transactions. Sequential document numbers are generated for records such as LR/Bilty, challans, purchase orders, invoices, and vouchers. Printable documents use a shared print engine with company-specific information and layouts.

## 7. Challenges & Learning

Building a transport ERP involves more than creating forms and dashboards. The system must represent real business processes and ensure that connected records remain consistent.

Important engineering and learning areas include:

- Designing multi-tenant data separation for multiple companies.
- Modelling transport workflows such as booking, LR, challan, trip, and settlement.
- Managing relationships between vehicles, drivers, branches, customers, and trips.
- Maintaining transactional consistency across invoices, payments, and linked records.
- Generating sequential document numbers safely.
- Implementing role-based access for different teams.
- Supporting GST-related billing and financial reporting.
- Creating reusable interfaces and printable business documents.

These areas provide practical experience in SaaS architecture, ERP workflows, database design, API development, and business process modelling.

---

## Repository Structure

```text
TransportERP_Saas/
├── README.md
└── docs/
    └── screenshots/
```

## Project Documentation

Project documentation and available screenshots are maintained in the `docs/` directory.

> **Repository note:** The current repository contents include the README and documentation directory. Application source code and verified local setup instructions are not currently present in the published repository.
