# Velora — Coffee House Management System

**Velora** is a café operations management application that combines a desktop application and web dashboards to help manage menus, inventory, cashier transactions, customer orders, staff activities, and owner monitoring.

> *A little pause in your day.*

This repository serves as a **project showcase and application documentation**. The distributable application package can be published on the **GitHub Releases** page.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Application Workflow](#application-workflow)
- [Screenshot Documentation](#screenshot-documentation)
- [Usage Notes](#usage-notes)
- [Download the Application](#download-the-application)

## Overview

Velora has three main areas of use shown in this documentation:

1. **Desktop Application**
   for menu and inventory management, cashier transactions, payment history, order queues, and owner reports.
3. **Owner Command Center (Web)**
   for monitoring business summaries, sales charts, staff activity, and table QR settings.
5. **Staff Workspace (Web)**
   for receiving customer orders and updating their preparation status.

## Key Features

| Area | Features |
|---|---|
| Desktop Authentication | Log in with a username and password, and configure the database connection. |
| Menu & Inventory | Add, edit, delete, and search menu items, and view available stock. |
| Cashier | Select menu items, adjust order quantities, review the cart, and save orders. |
| Order History | View transactions, open order details, process payments, and reprint receipts. |
| Desktop and Owner Order Queues | Monitor order progress, view active queues, and access order history. |
| Owner Inventory Management | Add stock with a reason and keep a record of stock additions. |
| Owner Reports | Select a date range, view sales summaries, monitor unpaid orders, and export data to CSV. |
| Owner Command Center | View operational summaries, sales charts, staff status, and café settings. |
| Table QR Codes | Generate ordering QR codes for customer tables and open the related ordering links. |
| Staff Workspace | Monitor new orders and update their preparation status. |

## Application Workflow

The following sequence is organized according to the functions and statuses visible in the Velora interface.

### 1. Open the Application and Log In

Launch the Velora desktop application and sign in using an account that has already been set up. If the database connection is not available, open **Database Connection Settings** before continuing.

![Velora desktop login screen](screenshots/01-login-desktop.png)

### 2. Set Up the Menu and Initial Inventory

On the **Menu & Inventory** page, authorized users can manage the menu catalog. The form includes an item code, menu name, category, price, and portion stock. Menu items can be searched and selected for editing.

![Menu and inventory page](screenshots/02-menu-dan-stok.png)

To replenish inventory, open the **Owner Stock** page. Enter the additional quantity and the reason for the stock addition. The system displays each menu item's stock level along with the stock addition history. In the application interface, stock levels of **5 portions or fewer** are specially highlighted.

![Owner stock replenishment](screenshots/06-restok-owner.png)

### 3. Set Up Table QR Codes and Payment Settings

Open **Owner Command Center → Settings**. In the **Manage Table QR Codes** section, enter a table label and generate an ordering QR code. Each table QR code has a customer link that can be opened to access the ordering page.

Table QR codes are used for ordering and are **separate from QRIS payment codes**.

![Table QR and QRIS settings](screenshots/10-pengaturan-qr-meja.png)

**QRIS note:** The application screenshot shows **DEMO MODE**. This mode does not process real transfers. For actual operations, use an official merchant QRIS code and a website served over HTTPS. Payments should still be verified by matching the transaction with the official merchant application.

### 4. Receive Customer Orders Through the Web

Once the table QR codes have been set up, customers can open the link from a QR code to access the ordering page. Orders submitted through the web can be monitored from the web orders area and the staff workspace.

### 5. Process Orders in the Staff Workspace

Staff members use the **Staff Workspace** to monitor new orders and orders currently being prepared. The workspace displays an order-count summary and automatically refreshes every 10 seconds.

![Staff dashboard](screenshots/11-workspace-staf.png)

On the order processing page, staff can open an order card and start preparing it by selecting **Start Preparing**.

The order statuses shown in the application follow this sequence:

**Waiting → Preparing → Ready for Pickup → Completed**

![Staff order processing](screenshots/12-proses-pesanan-staf.png)

### 6. Monitor the Order Queue in the Desktop Application

The **Order Queue** page in the desktop application displays the order number, customer or table, service type, preparation status, payment status, and notes. From this page, users can open order details or update the order status, as well as open the customer display.

![Desktop order queue](screenshots/13-antrean-pesanan-desktop.png)

### 7. Handle In-Person Transactions at the Cashier

For orders handled directly at the cashier, open the **Cashier** page in the desktop application. Select menu items, set their quantities, add them to the cart, and save the order. The cashier interface provides an estimated total and a **Save Order · Unpaid** option.

![Desktop cashier page](screenshots/03-kasir.png)

### 8. Monitor the Owner Queue and Order History

The **Owner Order Queue** page displays active orders along with their timestamps, customer or table, menu items, portion quantities, totals, payment statuses, and preparation statuses. Active orders and order history are available in separate tabs.

![Desktop owner order queue](screenshots/05-antrean-owner-desktop.png)

The **Order History** page is used to review saved transactions. From this page, users can open order details, continue with payment processing, or reprint receipts.

![Order history](screenshots/04-riwayat-pesanan.png)

**Important:** The **Paid** payment status is different from the **Completed** order status. According to the application interface, an order must be fully paid before its preparation status can be marked as completed.

### 9. Monitor Operations and Owner Reports

Owners can use the **Owner Command Center** to view an overview of business operations.

![Owner Command Center](screenshots/08-owner-command-center.png)

The analytics section displays sales charts and staff activity status. In this view, a staff member's online status is based on activity on the staff website within the last 90 seconds; desktop application usage is not detected by this web monitor.

![Sales chart and staff status](screenshots/09-analitik-penjualan-dan-staf.png)

In the desktop application, the **Owner Reports** page provides date filters, a display button, sales revenue summaries, unpaid-order information, a sales chart, and CSV export.

![Desktop owner reports](screenshots/07-laporan-owner.png)

## Screenshot Documentation

The following screenshots are included in the `screenshots/` folder:

| No. | File | Description |
|---:|---|---|
| 1 | `01-login-desktop.png` | Desktop application login |
| 2 | `02-menu-dan-stok.png` | Menu catalog and inventory management |
| 3 | `03-kasir.png` | Cashier transactions |
| 4 | `04-riwayat-pesanan.png` | Transaction and payment history |
| 5 | `05-antrean-owner-desktop.png` | Owner's active queue and order history |
| 6 | `06-restok-owner.png` | Stock replenishment and stock records |
| 7 | `07-laporan-owner.png` | Sales reports and CSV export |
| 8 | `08-owner-command-center.png` | Web-based owner dashboard |
| 9 | `09-analitik-penjualan-dan-staf.png` | Sales chart and staff monitoring |
| 10 | `10-pengaturan-qr-meja.png` | Table QR settings and QRIS demo status |
| 11 | `11-workspace-staf.png` | Staff dashboard |
| 12 | `12-proses-pesanan-staf.png` | Order preparation workflow |
| 13 | `13-antrean-pesanan-desktop.png` | Desktop application order queue |

## Usage Notes

- Make sure the database connection is configured before using features that require stored data.
- Table QR codes and QRIS payment codes serve different purposes.
- QRIS is in **Demo Mode** in this documentation; it does not represent real payment acceptance.
- Do not publish passwords, database credentials, private configuration files, QR tokens, or customer data.
- The QR code and local link in the table QR settings screenshot have been obscured so local network information and tokens are not exposed.
- This documentation describes the features visible in the screenshots. Installation instructions, version details, and technical specifications can be added according to the released application build.

## Download the Application

The application package can be distributed through the repository's **Releases** page. Upload the reviewed distribution package to the *Assets* section of the relevant release.

Replace the link below after setting up the repository:

**[Download Velora — GitHub Releases](https://github.com/akimmstar/velora-coffee-house/releases/latest)**

---


<h1 align="center">
  <img src="velora-logo.png" alt="Velora Logo" width="110" align="middle" />
  Velora
</h1>

<p align="center">
  <strong>COFFEE HOUSE MANAGEMENT SYSTEM</strong><br />
  <em>A little pause in your day.</em>
</p>

<p align="center">
  A café operations management application that combines a desktop application and web dashboards to help manage menus, inventory, cashier transactions, customer orders, staff activities, and owner monitoring.
</p>
