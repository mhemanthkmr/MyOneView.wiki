# 📖 User Stories: MyOneView

> *Captures real user needs to guide feature development   focused on Phase 1 (Asset Tracking & Net Worth Dashboard)*

---

## 🔐 **1. Authentication & Account Management**

- **As a** new user,  
  **I want to** sign up with my email and password,  
  **so that** I can start using MyOneView securely.

- **As a** returning user,  
  **I want to** log in with my credentials,  
  **so that** I can access my financial dashboard.

- **As a** security-conscious user,  
  **I want to** enable two-factor authentication (2FA),  
  **so that** my financial data stays protected.

- **As a** user who no longer wants to use the app,  
  **I want to** delete my account and all associated data permanently,  
  **so that** I maintain full control over my information.

---

## 📥 **2. Adding & Managing Assets**

### General
- **As a** user,  
  **I want to** manually add any type of asset (stock, gold, chit fund, etc.),  
  **so that** I can track everything I own even if it’s not linked to a broker.

- **As a** user,  
  **I want to** edit or delete an existing holding,  
  **so that** my portfolio stays accurate over time.

- **As a** user,  
  **I want to** upload a CSV/Excel file of my holdings,  
  **so that** I can quickly import data from my broker or spreadsheet.

### Equities (Indian & US)
- **As a** stock investor,  
  **I want to** add Indian or US stocks by symbol (e.g., `RELIANCE`, `AAPL`),  
  **so that** the system can auto-fetch current prices and company info.

- **As a** user,  
  **I want to** see my stock’s purchase cost, current value, and unrealized gain/loss,  
  **so that** I can assess my investment performance.

### Mutual Funds
- **As a** mutual fund investor,  
  **I want to** add a fund by name or ISIN,  
  **so that** MyOneView can fetch its latest NAV and calculate my holding value.

### Gold & Silver
- **As a** user with physical gold,  
  **I want to** enter weight (in grams), purity (e.g., 22K), and current rate per gram,  
  **so that** MyOneView can estimate its market value.

- **As a** digital gold user,  
  **I want to** link my digital gold holdings (e.g., from SafeGold or MMTC),  
  **so that** they appear alongside my other assets.

### Chit Funds
- **As a** chit fund participant,  
  **I want to** record my monthly contribution, total cycle amount, and current status,  
  **so that** I can track its estimated worth and maturity timeline.

### Bonds
- **As a** bondholder,  
  **I want to** add bond details (type, face value, interest rate, maturity date),  
  **so that** MyOneView can include it in my net worth.

---

## 📊 **3. Net Worth Dashboard**

- **As a** user,  
  **I want to** see my total net worth on the home screen,  
  **so that** I immediately know my financial standing.

- **As a** user,  
  **I want to** view a breakdown of my net worth by asset class (e.g., 40% stocks, 25% gold),  
  **so that** I can understand my portfolio allocation.

- **As a** global investor,  
  **I want to** see how much of my wealth is in India vs. international assets,  
  **so that** I can manage geographic diversification.

- **As a** user,  
  **I want to** see how my net worth has changed over time (7D, 30D, 90D, 1Y),  
  **so that** I can spot trends and measure progress.

- **As a** user preparing for a financial review,  
  **I want to** export my holdings and net worth as PDF or CSV,  
  **so that** I can share it with my advisor or family.

---

## 🛠️ **4. System & Experience**

- **As a** user on a slow network,  
  **I want** the dashboard to load quickly and show cached data if APIs are slow,  
  **so that** I’m not blocked from viewing my finances.

- **As a** user,  
  **I want** to see when each asset was last valued (e.g., “Updated 2 hours ago”),  
  **so that** I know how fresh my data is.

- **As a** user,  
  **I want** a clean, intuitive interface that works on mobile and desktop,  
  **so that** I can check my finances anytime, anywhere.

---

## 🌱 **5. Future-Ready (Not in MVP, but captured for planning)**

- **As a** borrower,  
  **I want to** add my home loan or credit card debt,  
  **so that** MyOneView can show my true net worth (assets – liabilities).

- **As a** goal-oriented user,  
  **I want to** set financial goals (e.g., “Save ₹50L for a car by 2027”),  
  **so that** MyOneView can track my progress.

- **As a** family member,  
  **I want to** view a shared household portfolio,  
  **so that** we can manage finances together.

---

> 💡 **Note**: These user stories will drive sprint planning and feature prioritization. Each story should be linked to acceptance criteria and technical tasks during development.