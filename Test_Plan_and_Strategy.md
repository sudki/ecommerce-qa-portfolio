# Test Plan & Strategy: E-Commerce Platform

## 1. Introduction & Objectives
This document defines the test strategy and plan for the Micro E-Commerce Platform. The objective is to ensure the functional, non-functional, and integration quality of the platform before production release.

## 2. Scope of Testing
### In-Scope (ما سيتم فحصه):
- Authentication (Register, Login, Role-based redirection).
- Cart & Products (Guest cart, merging carts, out-of-stock validation).
- Checkout & Payment (Credit Card, COD, shipping fee rules).
- API Testing (Authentication and Product endpoints).
- Database Testing (Data integrity for orders and users).

### Out-of-Scope (خارج النطاق):
- Performance and Load Testing.
- Security Penetration Testing.

## 3. Test Types to be Executed
- **Functional Testing:** Smoke, Sanity, and Regression testing on Core features.
- **Integration Testing:** Verification of Cart-to-Checkout and Stock deduction workflows.
- **Compatibility Testing:** Google Chrome, Safari, Firefox, and Mobile Responsive views.
- **API Testing:** Testing endpoints using Postman.
- **Database Testing:** Verifying data transactions via SQL.

## 4. Test Environment & Tools
- **Defect Management:** Jira / Azure DevOps.
- **API Testing:** Postman.
- **DB Testing:** DBeaver / pgAdmin (MySQL/PostgreSQL).
- **Test Automation (Optional/Future):** Selenium with Java or Cypress.
