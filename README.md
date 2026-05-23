# 🛒 Flipkart Web Application – Manual Testing Portfolio

![Testing](https://img.shields.io/badge/Testing-Manual-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Bugs](https://img.shields.io/badge/Bugs%20Found-12-red)
![Test Cases](https://img.shields.io/badge/Test%20Cases-25-orange)
![Tools](https://img.shields.io/badge/Tools-Excel%20%7C%20JIRA-yellow)

---

## 📌 Project Overview

This project contains a complete **manual functional testing portfolio** for the [Flipkart](https://www.flipkart.com) web application — one of India's largest e-commerce platforms.

The goal was to test key user-facing features, identify defects, and document everything in a professional format as part of a QA portfolio.

---

## 🎯 Modules Tested

| # | Module | Features Covered |
|---|--------|-----------------|
| 1 | 🔐 Login & Registration | Valid/Invalid Login, Blank Fields, Forgot Password, New Registration, Duplicate Mobile |
| 2 | 🔍 Search Functionality | Keyword Search, Auto-suggestions, Invalid Input, Price Filter, Brand Filter, Sort Options |
| 3 | 🛒 Cart & Checkout | Add/Remove Products, Quantity Update, Empty Cart, Coupon Codes, Cash on Delivery Order |

---

## 📊 Test Summary

| Module | Total Test Cases | Bugs Found | Status |
|--------|:---:|:---:|:---:|
| Login & Registration | 8 | 4 | ✅ Executed |
| Search Functionality | 8 | 4 | ✅ Executed |
| Cart & Checkout | 9 | 4 | ✅ Executed |
| **Total** | **25** | **12** | ✅ **Completed** |

---

## 🐛 Bug Summary

| Severity | Count |
|----------|:---:|
| 🔴 Critical | 3 |
| 🟠 High | 6 |
| 🟡 Medium | 3 |
| 🟢 Low | 0 |
| **Total** | **12** |

---

## 📁 Repository Structure

```
flipkart-manual-testing/
│
├── 📄 Flipkart_TestPlan.docx       # Complete test plan with scope, approach, risks & schedule
├── 📊 Flipkart_TestCases.xlsx      # 25 test cases across 3 modules with steps & expected results
├── 📊 Flipkart_BugReport.xlsx      # 12 bug reports with severity, steps to reproduce & status
└── 📝 README.md                    # Project overview (this file)
```

---

## 📋 Documents Description

### 1. Test Plan (`Flipkart_TestPlan.docx`)
A professional Word document covering:
- Project overview and objectives
- Scope (In Scope vs Out of Scope)
- Test approach and testing types
- Entry and exit criteria
- Risk analysis and mitigation
- Test schedule and deliverables

### 2. Test Cases (`Flipkart_TestCases.xlsx`)
An Excel workbook with 3 sheets:
- Each test case includes: TC ID, Module, Test Scenario, Pre-conditions, Test Steps, Test Data, Expected Result, Actual Result, Status, Priority
- Covers positive, negative, and boundary value test scenarios

### 3. Bug Report (`Flipkart_BugReport.xlsx`)
An Excel workbook with 2 sheets:
- **Bug Report Sheet** – 12 bugs with full details: Bug ID, Title, Steps to Reproduce, Expected vs Actual Result, Severity, Priority, Status, Environment
- **Bug Statistics Sheet** – Summary of bugs by Severity, Status, and Module

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Microsoft Excel | Test cases and bug report documentation |
| JIRA (concept) | Bug tracking and test management |
| Google Chrome 124 | Primary testing browser |
| Mozilla Firefox 125 | Cross-browser testing |
| Safari (iOS) | Mobile browser testing |
| Snipping Tool | Bug screenshot capture |
| Windows 11 | Test environment |
| Android 13 | Mobile test environment |

---

## 🧪 Testing Types Performed

- ✅ **Functional Testing** – Verified each feature against expected behavior
- ✅ **Negative Testing** – Tested with invalid and boundary inputs
- ✅ **UI Testing** – Verified labels, buttons, and error messages
- ✅ **Cross-browser Testing** – Chrome, Firefox, Safari
- ✅ **Mobile Testing** – Android Chrome browser

---

## 📈 Key Findings

- **Critical Bug:** Forgot Password link unresponsive on mobile browser (BUG003)
- **Critical Bug:** OTP not received during registration (BUG004)
- **Critical Bug:** Special characters in search causes page crash / 500 error (BUG008)
- **High Bug:** Price filter not applying correctly in search results (BUG006)
- **High Bug:** Cart count not updating after adding a product on Safari/iOS (BUG009)

---

## 👤 About

**Name:** QA Tester  
**Skills:** Manual Testing · Test Case Design · Bug Reporting · SDLC · STLC · Selenium (Basic) · SQL (Basic)  
**Location:** Hyderabad, India  
**LinkedIn:** [Add your LinkedIn URL here]  
**Email:** [Add your email here]

---

## 📚 What I Learned

- How to write structured test cases from scratch
- How to identify and document bugs with clear reproduction steps
- How to create a professional test plan with scope, risks, and schedule
- Cross-browser and mobile testing techniques
- How to prioritize bugs by severity and impact

---

> ⭐ If you found this portfolio useful, feel free to star this repository!
