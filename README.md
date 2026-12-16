<h1 align="center">
  <img src="velora-logo.png" alt="Velora coffee logo" width="92" align="middle" />
  &nbsp; Velora
</h1>

<p align="center">
  <strong>COFFEE HOUSE MANAGEMENT SYSTEM</strong><br>
  <em>A little pause in your day.</em>
</p>

<p align="center">
  An integrated café management project with a desktop point-of-sale application and web dashboards for staff operations and owner monitoring.
</p>

<p align="center">
  <a href="https://github.com/akimmstar/velora-coffee-house/releases/latest"><strong>Download Latest Release</strong></a>
  &nbsp;·&nbsp;
  <a href="#screenshots"><strong>View Screenshots</strong></a>
</p>

---

## Overview

**Velora** brings daily café operations into one connected system. The desktop application supports cashier transactions, menu and stock management, order history, queues, and owner reports. Its web interface provides a staff workspace and an owner command center for monitoring operations and the menu catalogue.

This repository is the project showcase and documentation. The distributable Windows application is published separately through **GitHub Releases**.

## Main Modules

| Module | What it does |
|---|---|
| Desktop login | Provides staff/owner access and database connection settings. |
| Menu & stock | Adds, edits, searches, and manages menu items, prices, categories, and portion stock. |
| Cashier | Builds customer orders, adjusts quantities, reviews the cart, and saves transactions. |
| Order history | Reviews transactions, payment status, order details, and receipt-related records. |
| Order queue | Tracks order progress and separates active orders from order history. |
| Owner reports | Filters a reporting period, reviews revenue and unpaid orders, views sales trends, and exports CSV data. |
| Owner stock | Monitors stock levels, records stock replenishment, and keeps a stock-addition journal. |
| Staff workspace (Web) | Gives staff a web-based place to monitor incoming orders and operational updates. |
| Owner Command Center (Web) | Summarizes business activity, sales performance, staff activity, and the menu catalogue. |

## Screenshots

The screenshots below show the latest interface supplied for this documentation. The five web screenshots have been cropped to remove the browser tabs, address bar, and browser toolbar.

### Desktop Application

#### 1. Login

![Velora desktop login](screenshots/01-login-desktop.png)

#### 2. Menu and Stock

![Menu and stock management](screenshots/02-menu-and-stock-desktop.png)

#### 3. Cashier

![Cashier screen](screenshots/03-cashier-desktop.png)

#### 4. Order History

![Order history screen](screenshots/04-order-history-desktop.png)

#### 5. Order Queue

![Desktop order queue](screenshots/05-order-queue-desktop.png)

#### 6. Owner Reports

![Owner reports dashboard](screenshots/06-owner-report-desktop.png)

The date selector can be used to set the reporting period.

![Owner report date picker](screenshots/07-report-date-picker.png)

#### 7. Owner Order Queue

![Owner order queue and order progress](screenshots/08-owner-order-queue.png)

#### 8. Owner Stock Management

The owner stock page provides a stock overview and a form for recording additional portions.

![Owner stock overview](screenshots/09-owner-stock-overview.png)

The stock journal records the time, menu item, quantity added, reason, and owner account.

![Owner stock journal](screenshots/10-owner-stock-journal.png)

### Web Application

#### 9. Staff Login

![Velora staff web login](screenshots/11-staff-login-web.png)

#### 10. Staff Workspace

![Staff operational workspace](screenshots/12-staff-workspace-web.png)

#### 11. Owner Command Center

![Owner Command Center](screenshots/13-owner-command-center-web.png)

#### 12. Sales Analytics and Staff Monitoring

![Sales analytics and staff monitoring](screenshots/14-sales-analytics-and-staff-monitor-web.png)

#### 13. Live Menu Catalogue

![Web menu catalogue and stock](screenshots/15-menu-catalog-web.png)

## Typical Workflow

1. Sign in to the desktop application with a registered staff or owner account.
2. Set up the menu catalogue and initial portion stock.
3. Create customer orders through the cashier or the supported web ordering flow.
4. Monitor incoming orders from the order queue and staff workspace.
5. Update order progress as preparation moves forward.
6. Review transactions, stock changes, and sales performance from the owner pages.

## Notes

- Configure and activate the database connection before using features that require stored data.
- Payment status and order-preparation status are separate pieces of information.
- The online staff monitor reflects activity detected on the staff website; it does not detect activity inside the desktop application.
- The screenshots are interface documentation and may contain demonstration transactions or sample operational data.
- Do not publish passwords, database credentials, private configuration files, QR tokens, or real customer information.
- Table ordering QR codes and QRIS payment codes have different purposes. Any QRIS demo mode is for demonstration only and does not process real transfers.

## Download

Download the latest reviewed Windows package from the repository's Releases page:

**[Download Velora — Latest Windows Release](https://github.com/akimmstar/velora-coffee-house/releases/latest)**

---

<p align="center">
  <strong>Velora Coffee House</strong><br>
  <em>A little pause in your day.</em>
</p>
