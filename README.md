# 📊 UPI Transactions — Tableau Dashboard

An interactive **Tableau dashboard** designed to analyze UPI payment performance, monitor transaction KPIs, and generate actionable insights for financial stakeholders.

---

## 📌 Project Overview

This project analyzes **Unified Payments Interface (UPI)** transaction data using **Tableau Desktop** to build an interactive dashboard with business insights across:

- Banking partners
- Customer age demographics
- Payment modes
- Merchant performance
- Transaction trends

The dashboard enables users to explore transaction patterns and understand payment behavior through interactive filters and visual analytics.

---

# 🎯 Objectives

- Track transaction volume across different customer demographics
- Analyze bank-wise performance and recipient payment handlers
- Evaluate transaction value across different merchant categories
- Provide interactive filtering for better decision-making
- Generate business insights using data visualization

---

# 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Tableau Desktop 2025.2 | Dashboard development, visualization & layout design |
| Tableau Calculated Fields | Age group segmentation and custom calculations |
| Excel (UPI+Transactions.xlsx) | Primary data source |
| GitHub | Version control and project documentation |

---

# 📂 Dataset Description

| Field | Description |
|------|-------------|
| TransactionID | Unique identifier for each transaction |
| TransactionDate | Date and timestamp of transaction processing |
| Amount | Total transaction amount |
| BankNameSent / Received | Banks involved in transaction processing |
| RemainingBalance | User balance after transaction |
| City / Gender | Customer demographic information |
| DeviceType / PaymentMethod | Device and payment channel details |
| MerchantName / Purpose | Merchant details and transaction purpose |
| CustomerAge | Age of customer |
| PaymentMode / Currency | Transaction mode and currency type |

---

# 🔄 Data Processing

✔ Connected Tableau with **UPI+Transactions.xlsx** dataset  
<br>
✔ Created calculated fields for customer age segmentation  
<br>
✔ Applied custom color mapping for payment methods  
<br>
✔ Implemented interactive dashboard filters and actions  

### Calculated Field — Age Group

```text
IF [CustomerAge] <= 25 THEN "Group 1"

ELSEIF [CustomerAge] <= 35 THEN "Group 2"

ELSE "Group 3"

END
```

---

# 📊 Dashboard Pages

## Dashboard — Overview

A complete operational dashboard containing:

- Transaction volume analysis
- Customer segmentation
- Payment method analysis
- Merchant performance tracking
- Interactive filtering options

---

## 📈 Visualizations

| Visualization | Description |
|--------------|-------------|
| Card Visual | Shows transaction volume by customer age groups |
| Payment Method Bar Chart | Displays transaction value by payment methods and merchants |
| Filter Panels | Interactive filtering for Bank, Currency, Device, and Payment Mode |

### Dashboard Interaction

- Select any age group card to filter related merchant metrics
- Use checkbox filters to analyze specific transaction categories
- Click empty dashboard space to reset selections

---

# 📐 Key Measures

| Measure | Description |
|--------|-------------|
| CNT(TransactionID) | Total transaction count |
| SUM(Amount) | Total transaction value |
| Age Group | Customer segmentation based on age |

---

# 💡 Key Insights

- Identified transaction frequency patterns across different age groups
- Compared preferred payment methods such as QR Code, UPI ID, and Phone Number
- Analyzed merchant transaction performance
- Studied transaction trends across devices and currencies
- Enabled quick business analysis using interactive filters

---

# 👨‍💻 Author

**Sandeep**

**Skills:**  
Data Analytics | Tableau | SQL | Python | Business Intelligence
