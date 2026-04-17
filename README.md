# 💳 Card Transaction Flow Simulator

This project demonstrates a simplified simulation of how card transactions are processed in real-time banking systems.

## Overview

When a cardholder performs a transaction (ATM, POS, or online), multiple systems interact within milliseconds to validate and authorize the transaction.

This project visualizes that flow.

---

## Transaction Flow

Cardholder  
↓  
Acquirer Bank / Terminal  
↓  
Switching Network (NPSB)  
↓  
ISO 8583 Message Processing  
↓  
Card Management System (CMS - CardPro)  
↓  
Core Banking System  
↓  
Authorization Response (Approve / Decline)  

---

## Key Components

### 1. ISO 8583
Standard messaging format used for financial transactions.

### 2. NPSB
National Payment Switch that routes interbank transactions.

### 3. CMS (CardPro)
Handles:
- Card validation
- PIN verification
- Limit checks
- Security rules

### 4. Core Banking System
Responsible for account balance and ledger validation.

---

## Security Layer
- Tokenization
- Encryption
- Fraud/Risk checks

---

## Purpose of This Project

- To demonstrate real-world payment system architecture  
- To help understand transaction flow step-by-step  
- To bridge banking operations and technical systems  

---

## Future Improvements
- Add API-based simulation  
- Include JSON-based message examples  
- Build a simple UI visualization  

---

## Connect

Interested in payment systems, ISO 8583, and fintech innovation.
