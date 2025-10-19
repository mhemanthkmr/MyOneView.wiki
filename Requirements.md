# 📋 Requirements: MyOneView

> *Version 1.0 – Focused on asset aggregation and net worth tracking*

---

## 1. 🎯 Core Objective
Enable users to **view, manage, and understand their total net worth** by consolidating all personal financial assets regardless of type, location, or institution into a single, real-time dashboard.

---

## 2. ✅ Functional Requirements

### 2.1 User Management
- Users can register and log in securely (email + password).
- Support optional two-factor authentication (2FA).
- Users can delete their account and data permanently.

### 2.2 Asset Tracking
The system shall support the following asset types:
- **Equities**: Indian (NSE/BSE) and US (NYSE/NASDAQ) stocks
- **Mutual Funds**: Indian (AMFI-compliant) and international schemes
- **Gold & Silver**:
  - Physical (jewelry, coins, bars)   user-defined weight & purity
  - Digital (e.g., MMTC-PAMP, SafeGold, Gold ETFs)
- **Bonds**: Sovereign Gold Bonds (SGBs), government, and corporate bonds
- **Chit Funds**: Track contribution, cycle, maturity value, and current estimated value
- **Cash & Bank Balances**: Manual or linked balances (optional)

### 2.3 Data Ingestion
- **Manual Entry**: Users can add/edit any asset with quantity, purchase price, date, and current value.
- **File Upload**: Support CSV/Excel import of portfolio statements (with parsing templates).
- **Broker Integration (Future-Ready)**: Design system to support OAuth/API-based sync with brokers (e.g., Zerodha, Groww, Robinhood) when implemented.

### 2.4 Valuation Engine
- Automatically fetch live market prices for:
  - Stocks (via financial data APIs)
  - Mutual fund NAVs (via AMFI or global sources)
  - Gold/Silver (via MCX, LBMA, or RBI reference rates)
- For illiquid assets (e.g., physical gold, chit funds), allow user-defined valuation rules or manual override.
- Display last valuation timestamp for transparency.

### 2.5 Net Worth Dashboard
- Show **total net worth** = sum of all asset values.
- Provide visual breakdowns by:
  - Asset class (pie chart)
  - Geography (India vs. International)
  - Liquidity (liquid vs. locked-in/illiquid)
- Display historical net worth trend (7D, 30D, 90D, 1Y).
- Allow export of holdings and net worth summary as PDF or CSV.

### 2.6 Portfolio Management
- Users can categorize or tag assets (e.g., “Emergency”, “Retirement”).
- Edit or archive holdings without losing historical data.
- View holding-level details: purchase cost, current value, gain/loss %.

---

## 3. 🗃️ Data Requirements

- Each asset record must store:
  - Type (enum: stock, mutual_fund, gold, bond, chit_fund, cash)
  - Name / Symbol / Identifier
  - Quantity or weight
  - Purchase date & cost
  - Current market value (auto or manual)
  - Valuation source (API, user, file)
  - Timestamp of last update
- All user data must be **owned and controlled by the user**.
- No financial credentials (e.g., broker passwords) are stored.

---

## 4. 🔒 Non-Functional Requirements

| Category        | Requirement |
|------------------|-------------|
| **Security**     | - All data encrypted at rest and in transit<br>- Secure authentication (bcrypt hashing, HTTPS)<br>- No storage of broker login credentials |
| **Privacy**      | - Compliant with India’s DPDP Act and global privacy norms<br>- No data sharing with third parties |
| **Reliability**  | - Daily valuation updates<br>- Graceful fallback if market data APIs fail (use last known price) |
| **Usability**    | - Mobile-first responsive UI<br>- Load dashboard in <2s on 3G+ connections |
| **Maintainability** | - Modular codebase (separate valuation, ingestion, UI layers)<br>- Configurable asset types for future expansion |

---

## 5. 🚀 Future-Ready Design Principles

- **Liabilities-ready**: Data model must support future addition of loans, credit cards, EMIs.
- **Multi-user/family support**: Architecture should allow shared portfolios (Phase 2).
- **Extensible asset types**: New instruments (e.g., crypto, real estate) can be added via config/plugins.
- **API-first backend**: Enables mobile app, web, and third-party integrations later.

---

## 6. 📏 Success Criteria (MVP)

- A user can onboard and see a **complete net worth dashboard within 10 minutes**.
- All core asset types (stocks, MF, gold, bonds, chit funds) are trackable.
- Net worth updates automatically when market prices change.
- System is secure, private, and gives users full control of their data.

---

> 💡 **Note**: This document defines **what** the system must do not **how**. Technical implementation (APIs, libraries, architecture) will be detailed in design documents.