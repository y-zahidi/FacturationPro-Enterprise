# FacturationPro Enterprise

> A Windows desktop billing and inventory product for small businesses, covering quotations, invoices, payments, stock, reports, and role-aware administration.

![Portfolio case study](https://img.shields.io/badge/status-portfolio_case_study-5cf2c1?labelColor=0a0e14)
![Implementation](https://img.shields.io/badge/implementation-private-5cf2c1?labelColor=0a0e14)
![Desktop](https://img.shields.io/badge/desktop-Windows_VCL-5cf2c1?labelColor=0a0e14)
![Storage](https://img.shields.io/badge/storage-SQLite-5cf2c1?labelColor=0a0e14)

## Case file

FacturationPro is a standalone Windows application for the complete small-business billing loop:

```text
Clients → Quotes → Invoices → Payments → Stock → Reports
```

The product is designed for customers who need an installable, offline-capable application with local data ownership rather than a browser-only subscription workflow.

This repository is a **portfolio mirror**. The complete buildable application and customer-specific implementation remain private; the public material documents the product shape, architecture, UI work, and selected evidence.

## Product surface

| Module | Product responsibility |
|:--|:--|
| **Dashboard** | Revenue, top clients, low-stock alerts, and operational KPIs. |
| **Clients** | History, balances, and customer records. |
| **Articles** | Catalogue, inventory, and low-stock thresholds. |
| **Quotes** | Create, edit, and convert quotations into invoices. |
| **Invoices** | Multi-line items, taxes, discounts, and PDF export. |
| **Payments** | Partial payments and reconciliation. |
| **Reports** | Revenue, tax, and outstanding-balance reporting. |
| **Settings** | Company information, tax rules, users, and roles. |

## Architecture

```text
VCL presentation layer
  forms · frames · reusable controls
        │
        ▼
Domain and application layer
  client · article · invoice · tax · PDF generation
        │
        ▼
Persistence layer
  FireDAC repositories · SQLite · startup migrations
```

The layered design keeps UI composition separate from domain calculations and persistence concerns. It also leaves room for future backup or multi-site integration without coupling the invoice workflow to the database file.

## Technology and design choices

- **C++ and Embarcadero RAD Studio** with the VCL framework.
- **SQLite** for zero-configuration local persistence and offline operation.
- **FireDAC** for data access and migration handling.
- A small custom UI kit with reusable controls such as `ModernButton`, `ModernKPICard`, and `ModernTable`.

The desktop choice is intentional: local data ownership, predictable installation, and offline operation are part of the product requirement rather than limitations to hide.

## Visual evidence

| Dashboard | Invoices |
|:--:|:--:|
| ![FacturationPro dashboard](screenshots/dashboard.png) | ![FacturationPro invoices](screenshots/invoices.png) |

![FacturationPro PDF export](screenshots/pdf-export.png)

More UI states are available in [`screenshots/`](screenshots/), including clients, products, reports, settings, and login.

## Delivery milestones

- [x] v1 — single-user billing loop and PDF export.
- [x] v2 — roles, per-client balances, and low-stock dashboard.
- [ ] v2.1 — editable invoice lines and smarter low-stock alerts.
- [ ] v2.2 — automatic backup to USB or a network share on close.

Longer-term ideas include a PostgreSQL multi-site backend, a web companion, and multi-currency support. They are documented as possibilities, not promises.

## What this proves

This case study demonstrates desktop product thinking, domain modeling, local persistence, reporting workflows, custom interface components, and the ability to design for a real operational context rather than only a browser demo.

## Private implementation boundary

The active customer implementation is private. This mirror exists to show architecture, UI quality, and product reasoning without exposing customer data, the buildable source, or proprietary deployment details.

For licensing or custom-build discussions: **yassirzahidi8@gmail.com**.

## References

- [Portfolio](https://y-zahidi.github.io)
- [GitHub profile](https://github.com/y-zahidi)
- [LinkedIn](https://www.linkedin.com/in/yassir-zahidi/)
