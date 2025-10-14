# Solution Definition Document for Chit Management System

Chit Fund -->> A rotating savings and credit scheme involving a fixed number of members contributing monthly.
Face Value -->> The total value of the chit fund (e.g., ₹1,00,000).
Bid Amount -->> The discount offered by the winning member to get the chit.
Provider -->> The organizer of the chit fund.
Member Payment -->> The amount each member pays per month after bid deduction.
Provider Profit -->> The portion of the bid amount distributed among members or retained by the provider.


## Requirements 

overview of this Features:

   -->>The Chit Funds feature helps users manage chit fund investments.
   -->>It lets users add providers, record monthly bids, and calculate profits and payments automatically.
   -->>This makes tracking member contributions and provider earnings easy.

Purpose:

   -->>Automate chit fund records and calculations.

   -->>Save time and reduce mistakes in manual tracking.

   -->>Keep all chit details in one place.

Goals:

   -->>Build a simple system to manage monthly chits.

   -->>Show clear calculations for each bid.

   -->>Keep accurate records of all transactions.


## Feautures 

Included:

   -->>Create and manage chit funds.

   -->>Add/view/update/delete provider details.

   -->>Record and calculate monthly bid transactions.

   -->>Display member-wise and provider-wise reports.

   -->>Basic authentication and user access (optional for extended version).

Excluded:

   -->>Integration with online payment gateways.

   -->>Real-time notifications or SMS alerts.

   -->>Multi-currency or cross-country chit fund management.

## Tech Stack 

Frontend: Simple web page (FastAPI, HTML, CSS).

Backend: Python for logic.

Database: MySQL for data databse.

Software: Python, FastAPI, Pandas,PowerBI for visualization.

## Functionaity 

FR1 -->> The user must be able to create a new chit fund with provider details.
FR2 -->> The system must store provider name, phone number, and chit parameters (face value, members, frequency).
FR3 -->> The user must be able to record monthly bids (bidder name, bid amount, month).
FR4 -->> The system must automatically calculate the winner payout, member payment, and provider profit.
FR5 -->> The user must be able to view, add, remove, or update chit fund entries.
FR6 -->> The system must display summaries and generate reports of chit fund performance.


## Non Functional Requirements

Performance -->> Calculations should execute within 1 second for each transaction.
Usability -->> The interface must be simple, clean, and understandable for non-technical users.
Reliability -->> The system should store and retrieve chit fund data without loss or corruption.
Security -->> Only authorized users can access chit fund details.
Scalability -->> The system should support multiple chit funds and providers.

