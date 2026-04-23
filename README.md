# Automation Exercise API Testing

This project contains API testing for the Automation Exercise website using Postman.

## 📌 Project Overview
The goal of this project is to validate the functionality of different APIs including account management and product operations.

## 🔧 Tools Used
- Postman
- GitHub

## 📂 Test Coverage

### 👤 Account APIs
- Create Account - Valid
- Create Account - Existing Email
- Create Account - Invalid Email
- Valid Login
- Invalid Login
- Delete Account

### 🛍️ Product APIs
- Get All Products
- Search Product - Empty
- Search Product - Invalid

## 🧪 Testing Types
- Positive Testing
- Negative Testing
- Validation Testing

## 🐞 Bugs Found
- Invalid email is accepted during account creation (Validation Issue)
- Empty search in UI shows blank page instead of proper message (UI Bug)

## 📎 Notes
- API responses were validated using Postman test scripts
- Both API and UI behaviors were analyzed
