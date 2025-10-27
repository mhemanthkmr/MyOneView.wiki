# 🧾 Chit Funds Feature – Requirements (Simple Version)

---

## **Executive Summary**
The **Chit Funds feature** helps users manage **chit fund investments**.  
It lets users **add providers**, **record monthly bids**, and **calculate profits and payments** automatically.  
This makes tracking **member contributions** and **provider earnings** easy.

---

## **Purpose**
The purpose of this module is to:
- **Automate** chit fund records and calculations.  
- **Save time** and **reduce mistakes** in manual tracking.  
- Keep all **chit details in one place**.

---

## **Goals and Objectives**

### **Goals**
- Build a simple system to manage **monthly chits**.  
- Show **clear calculations** for each bid.  
- Keep **accurate records** of all transactions.

### **Objectives**
- Create chit with **face value**, **members**, and **frequency**.  
- Record **monthly bids** and **calculate profit/loss**.  
- View **summary** of total payments and provider earnings.

---

## **Scope**

### **Included**
- Create, view, update, delete **chit fund details**.  
- Record **monthly bids** and calculate **results**.  
- Manage **provider details** like name and phone number.  
- Track **liabilities** related to chit funds (e.g., unpaid member amounts, pending bids, or provider dues).  
- Display **summary of total assets vs liabilities** for better financial insight.

### **Not Included**
- Online payments.  
- SMS or email notifications.  
- Multi-country or currency support.


---

## **Stakeholders**
- **Provider:** Person who runs the chit.  
- **Members:** People who take part in the chit.  
- **Developer:** Builds and maintains the system.  
- **Tester:** Checks that all features work correctly.

---

## **Requirements**

### **Functional Requirements**
1. User can **create a chit** with provider info.  
2. System must **store** provider name, phone, face value, members, and frequency.  
3. User can **enter monthly bid** (name and amount).  
4. System must **calculate payout, member payment, and provider profit**.  
5. User can **view, add, delete, and update** chit data.  
6. System shows **monthly and total summaries**.

---

### **Non-Functional Requirements**
- **Fast:** All calculations done quickly.  
- **Easy to use:** Simple design for normal users.  
- **Reliable:** Data should not be lost or wrong.  
- **Secure:** Only allowed users can access data.  
- **Scalable:** Can handle many chits at once.

---

## **User Requirements**
- Easy way to **track monthly chits**.  
- Show **clear bid and payment reports**.  
- Option to **view old chit data** when needed.

---

## **System Requirements**
| **Category** | **Details** |
|---------------|-------------|
| **Frontend** | Simple web page (Flask, HTML, CSS) |
| **Backend** | Python for logic |
| **Database** | SQLite or MySQL |

---

## **Release Criteria**
- All main functions work correctly.  
- Calculations give **100% accurate** results.  
- Can handle at least **50 chit records**.  
- CRUD operations (Create, Read, Update, Delete) working fine.

---

## **Glossary**
| **Term** | **Meaning** |
|-----------|-------------|
| **Chit Fund** | Group saving plan where members contribute money monthly. |
| **Face Value** | Total chit amount (e.g., ₹1,00,000). |
| **Bid Amount** | Discount offered by the winning member. |
| **Provider** | Person who manages the chit. |
| **Member Payment** | Money each person pays monthly. |
| **Provider Profit** | Profit from bid amount shared among members or kept by provider. |
