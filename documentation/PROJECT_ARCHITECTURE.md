# 🏗️ Project Architecture

## Smart Supply Chain Management System

## 1. Architecture Overview

The Smart Supply Chain Management System is developed using Zoho Creator as the application development platform and Deluge as the scripting language.

The application follows a modular architecture to manage inventory, warehouse operations, orders, sales and returns.

## 2. Application Structure

The application is divided into the following major modules:

### 📊 1. Dashboard Management
- Management Dashboard
- Inventory Summary
- Order Summary
- Sales Summary
- Outstanding Payments
- Low Stock Alerts

### 📦 2. Main Inventory
- Inventory
- Inventory Details
- Products
- Stock Details
- Stock Movement History

### 🏭 3. Warehouse Management
- Add Stock
- Warehouse Details
- Stock Transfers
- Stock Transfer History
- Stock Adjustment Requests

### 🛒 4. Order Management
- New Order Request
- All Orders
- Pending Orders
- Approved Orders
- Orders To Deliver
- Delivered Orders
- Declined Orders

### 💰 5. Sales Management
- Sales Records
- Sales Tracking
- Transaction Management

### 🔄 6. Returns Management
- Product Returns
- Return Processing
- Refund Tracking

## 3. Technology Architecture

| Layer | Technology |
|---|---|
| Application Platform | Zoho Creator |
| Data Management | Zoho Creator Forms |
| Business Logic | Deluge Scripting |
| Automation | Zoho Creator Workflows |
| Data Visualization | Reports and Dashboards |
| Integration | Zoho APIs |

## 4. Business Process Flow

The application supports the following operational flow:

**Inventory → Warehouse → Order Management → Sales → Returns**

1. Products and inventory details are maintained.
2. Warehouse operations manage available stock.
3. Customer orders are created and processed.
4. Order approvals and delivery statuses are tracked.
5. Sales transactions are maintained.
6. Product returns are processed and relevant inventory movements are recorded.

## 5. Automation Architecture

Deluge workflows handle important business operations:

- Stock status calculation.
- Inventory quantity management.
- Stock movement recording.
- Warehouse stock transfers.
- Order status management.
- Return processing.

## 6. Project Design Approach

The application uses a modular design to separate business operations into manageable sections.

This approach supports:
- Centralized data management.
- Reduced manual operations.
- Automated business processes.
- Improved inventory visibility.
- Easier application maintenance.

---

**Platform:** Zoho Creator  
**Programming Language:** Deluge  
**Project:** Smart Supply Chain Management System  
**Developer:** M Akash
