# Claire Sales KB — What the repo will cover (for review)

> **Purpose:** the source content for the **Claire SC (Sales Coordinator)** chatbot. Audience = **prospects who haven't onboarded** + merchants looking to expand. Bounded on purpose (per Ben) so Claire answers *"what does StoreHub do?"* and routes the rest to a rep.

## What's inside

- **`content/`** — human-readable feature descriptions, one file per product area. Each entry = *Who it's for* + *What it does* + a *Learn more* link to the live article.
- **`data/features.json`** — the same content in a structured format Claire can ingest directly.
- **`README.md`** + **`GUARDRAILS.md`** — how to use it + the rules Claire must follow.

## The rules baked in (guardrails)

- **No pricing, ever.** Plan-tier names (e.g. "Advanced Plan") were auto-scrubbed and verified — 0 left. No prices, no RM/$ figures.
- **No support how-tos.** Troubleshooting, refunds/voids, resets, migrations were excluded — this is *what StoreHub does*, not *how to operate it*.
- **Route-to-rep fallback.** Anything beyond "what it does" → "book a demo / talk to a StoreHub rep."

## Coverage — 154 features across 14 areas

| Product area | Features |
|---|---|
| Getting Started | 5 |
| Online Store & Beep (QR Order, Webstore) | 18 |
| Food Delivery Integrations | 4 |
| Payments & StoreHub Pay | 10 |
| Promotions & Loyalty | 13 |
| Products & Inventory | 19 |
| Reports & Insights | 13 |
| Employees & Staff | 3 |
| Hardware & Devices | 12 |
| Integrations & Add-ons | 1 |
| Compliance (e-Invoice / BIR) | 4 |
| BackOffice & Setup | 8 |
| POS App | 19 |
| Other | 25 |
| **Total** | **154** |

## Known limitations (your call on these)

- Wording is lifted from the support KB, so some "What it does" lines still read *how-to* ("this guide shows you…"). Fine as facts; can be re-toned to sales voice if you want.
- **"Other"** is a catch-all bucket — worth a trim pass.
- Source is the snapshot cached **2026-05-21**; re-running the build refreshes it. Links always resolve live.

---

## Appendix — every feature that will be included

### Getting Started (5)
- [PH] How to Get Started with POS and BackOffice (F&B)
- [PH] How to Get Started with POS and BackOffice (Retail)
- How to Get Started with Food Delivery Integrations (FoodPanda, ShopeeFood, GrabFood)
- How to Get Started with Promotions
- StoreHub e-Invoice: Your Quick Start Guide to Compliance

### Online Store & Beep (QR Order, Webstore) (18)
- [PH] How to Use Beep Cashback with BIR Special Discounts
- How to Connect Webstore to Facebook and Marketing Tools
- How to Go Online and Offline for QR Orders
- How to Manage and Fulfill Webstore Orders
- How to Manage Beep Delivery Logistics, Self-Delivery, and StoreHub Riders
- How to Manage Beep Delivery Orders and Availability
- How to Manage Beep Menu, Promotions, and Pricing
- How to Manage Incoming QR Orders on POS
- How to Set Up and Configure Beep Delivery
- How to Set Up and Configure QR Order and Pay
- How to Set Up Webstore Pricing, Tax, and Promotions
- How to Set Up Your Webstore Catalog and Storefront
- How to Set Up Your Webstore in BackOffice
- How to Use Beep Delivery (Order Flow Overview)
- How to Use QR Order and Pay (Order Flow Overview)
- How to Use Your Webstore (Order Flow Overview)
- How to View Beep Delivery Reports and Inventory
- StoreHub Manager App: Manage Beep Delivery Orders

### Food Delivery Integrations (4)
- How Food Delivery Integration Works with BIR Compliance
- How to Manage Food Delivery Orders
- How to Manage Your Food Delivery Menus and Products
- How to Set Up and Use Marketplace Integration

### Payments & StoreHub Pay (10)
- [MY] How to Set Up DuitNow Maybank QR Pay Biz
- [PH] How to Set Up and Manage QR Ph Payments
- [TH] How to Set Up K-Bank QR Payment
- How StoreHub Pay Work
- How to Make a Payment with the StoreHub Pay Terminal
- How to Manage Your Payment Options
- How to Set Up Kiosk Menu, Branding, and Payments
- How to Set Up the StoreHub Pay Terminal and Docking Station
- How to Share One StoreHub Pay Terminal Across Multiple POS Registers
- How to Use the StoreHub Pay Merchant Portal

### Promotions & Loyalty (13)
- [MY] StoreHub Engage: Campaign Types
- How to Apply BIR Special Discounts on Your POS
- How to Apply Discounts and Takeaway on POS
- How to Configure MEMC Base Value for Senior/PWD Discounts
- How to Import Your Existing Loyalty Data
- How to Manage Membership Customers
- How to Monitor Membership Performance and Insights
- How to Set Up and Launch Your Membership Program
- How to Set Up Cashback and Store Credits
- How to Set Up Manager Approval for Special Discounts (BIR)
- How to Set Up Membership Tiers and Rewards
- How to Set Up Online Promotions
- How to Set Up POS Promotions

### Products & Inventory (19)
- How to Arrange Your Product Layouts on the StoreHub POS App
- How to Hide Product Cost Information in BackOffice
- How to Manage Product Suppliers
- How to Manage Products and Orders on POS
- How to Manage Products in Bulk and Export to CSV
- How to Manage Purchase Orders
- How to Manage Stock Returns to Suppliers
- How to Manage Your Products
- How to Perform a Stock Take
- How to Set Up and Track Product Inventory
- How to Set Up and Use Barcode Scanners
- How to Set Up and Use Composite Inventory
- How to Set Up Barcodes and Serial Numbers
- How to Set Up BIR Tax Codes and Product Eligibility
- How to Set Up Product Modifiers & Variants
- How to Set Up Your Bixolon Label Printer and Print Barcodes (Desktop)
- How to Track and Report Stock Loss
- How to Transfer Stock Between Stores
- How to Use the Bixolon Label Artist Mobile App to Print Barcodes

### Reports & Insights (13)
- [TH] How to Export the Goods & Raw Materials Report
- How to Set Up Employee Security and Shift Reports on POS
- How to Understand and Customize Your StoreHub Reports
- How to Understand Differences in Sales Reports
- How to Understand Your Dashboard Sales Comparisons
- How to Understand Your PH Shift Report
- How to Understand Your Shift Report
- How to Understand Your StoreHub Sales Reports
- How to Understand Your Tax Report
- How to Understand Your Z-Reading Report
- How to View and Customize Your StoreHub Sales Reports
- How to View and Download BIR Reports (POS & BackOffice)
- Understanding Recent Changes to BackOffice Reports

### Employees & Staff (3)
- How to Manage Your Employees
- How to Track Employee Activities with the Activity Log
- How to View and Manage Employee Timesheets

### Hardware & Devices (12)
- How to Activate and Manage Your KDS and NCS Licenses
- How To Manage Kiosk Order Flow and Table Service
- How to Manage Network Settings for Your StoreHub POS and Printer
- How to Set Up and Customize Your StoreHub Kiosk
- How to Set Up and Manage POS Hardware
- How to Set Up and Use Your Kitchen Display System (KDS)
- How to Set Up and Use Your Number Calling System (NCS)
- How to Set Up Your StoreHub Printer
- How to Update Your StoreHub POS Device and App
- How to Wall Mount Your iMin Swan 1K Kitchen Display System
- Step 1: How to Set Up Your F&B Hardware
- Step 1: How to Set Up Your Retail Hardware

### Integrations & Add-ons (1)
- How to Export Accounting Systems Sales Data

### Compliance (e-Invoice / BIR) (4)
- How to Enable BIR Compliance and Configure Receipt Details
- How to Get StoreHub e-Invoices for Expenses
- How to Manage e-Invoice Transactions
- How to Set Up & Manage e-Invoice Settings

### BackOffice & Setup (8)
- How to Manage Customers in BackOffice
- How to Manage Receipts and Kitchen Dockets on POS
- How to Record Wastage in BackOffice
- How to Set Up and Access BackOffice
- How to Set Up and Manage Kitchen Stations and Dockets
- How to Set Up F&B Operating Hours
- Step 2: How to Set Up Your F&B BackOffice for the First Time
- Step 2: How to Set Up Your Retail BackOffice for the First Time

### POS App (19)
- [TH] How to Register Your POS with the Thai Revenue Department
- How to Install the Shifty Mobile App
- How to Manage Customers on POS
- How to Manage Receipt Settings
- How to Manage Time Off and Shift Coverage
- How to Manage Your POS Layouts
- How to Manage Your POS Registers
- How to Perform Transactions on POS
- How to Set Up and Update Your POS App
- How to Set Up and Use Table Layout on POS
- How to Set Up F&B Checkout Options
- How to Set Up Tables and QR Codes
- How to Set Up Your POS Register
- How to Set Up Your StoreHub POS Register (Download, Activate, Deactivate)
- How to Sign In, Sign Out, and Manage Shifts on POS
- How to Understand and Set Up Multiple Register Sync (MRS)
- Setting Up Your Organization in Shifty
- Step 3: How to Activate Your POS and Make Your First F&B Sale
- Step 3: How to Activate Your POS and Make Your First Retail Sale

### Other (25)
- [MY] How to Get Renewal Quotations and Upload Bank Transfer Proof
- [MY] How to Understand StoreHub Transaction Fees and Taxation
- [PH] How to Set Up and Manage Amusement Tax
- [PH] How to Understand Multi-Channel Payouts
- Emergency Guide If Your Account Is Compromised
- How to Access and Read Your Payout Summary
- How to Analyze Customer Feedback on Google Reviews
- How to Contact StoreHub Support
- How to Create and Publish Schedules
- How to Handle Payout Adjustments
- How to Import and Export Customer Data
- How to Manage and Reply to Google Reviews
- How to Manage Your StoreHub Account
- How to Manage Your StoreHub Subscription
- How to Manage Your Stores
- How to Manage Your Tax Codes
- How to Monitor Google Review Performance
- How to Receive Your Payouts
- How to Send SMS to Customers
- How to Set Up and Manage Service Charges
- How to Set Up and Use the StoreHub Manager App
- How to Set Up Google Review Management
- How to Set Up Variable Pricing and Price Books
- How to Set Up Your Customer-Facing Display (CFD)
- How to Use Time Tracking and Timesheets
