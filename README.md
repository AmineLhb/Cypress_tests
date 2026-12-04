# Cypress E2E Test Automation Framework (BDD / Cucumber)

End-to-End (E2E) test automation suite built with **Cypress 12**, **Cucumber (Gherkin BDD)**, and the **Page Object Model (POM)** for **XPL / LabProx** healthcare logistics, **Transport Management System (TMS)**, and **Inventory Management System (IMS)** web applications.

> Developed as part of an end-of-studies engineering project (PFE) covering functional test automation, Jira/Zephyr Scale BDD traceability, and automated HTML reporting.

---

## Key Features

- **Behavior-Driven Development (BDD):** Human-readable Gherkin `.feature` specifications powered by `@badeball/cypress-cucumber-preprocessor` and Browserify.
- **Page Object Model (POM):** Modular page objects and step definitions under `cypress/e2e/features/<module>/` for maintainable selectors and reusable actions.
- **API & Network Interception:** XHR/API request aliasing (`cy.intercept` / `cy.wait`) to synchronize assertions with backend responses (e.g., authentication, tracking coordinates, dashboard tokens).
- **Rich Reporting:**
  - **Multiple Cucumber HTML Reporter** (`cucumber-html-report.js`) with feature/scenario pass-rate charts, Gherkin step breakdown, and browser/OS metadata.
  - **Mochawesome** HTML & JSON test execution reports (`cypress/reports`).
- **Zephyr Scale Integration:** Test cases authored in Jira / Zephyr Scale (`XPL` project) with Gherkin scripts and execution traceability.

---

## Test Coverage

The suite covers **13 feature modules** across TMS and IMS workflows:

| Domain | Feature File | Scope |
| :--- | :--- | :--- |
| **Authentication & Navigation** | `loginPage.feature` | Valid/invalid credentials, empty fields validation, forgot-password flow, API auth redirect |
| **Navigation** | `menuBar.feature` | Sidebar navigation, role-based menu items |
| **TMS Analytics** | `dashboard.feature` | KPI widgets, filters, dashboard data loading |
| **Fleet & Logistics** | `VehicleTracking.feature` | Live vehicle tracking map, coordinates filtering, active vehicle banners |
| **Fleet & Logistics** | `TripLogPage.feature` | Trip logs, route history, search & filtering |
| **Operations & SLA** | `SLATickets.feature` | SLA ticket creation, status tracking, resolution workflows |
| **Administration** | `UserManagement.feature` | User CRUD, role assignment, search & permissions |
| **IMS & Surveys** | `Customer_Survey.feature` | Customer satisfaction survey workflows |
| **IMS & Surveys** | `Inventory_Control_Survey.feature` | Inventory control audit & survey forms |
| **IMS & Logistics** | `SCOC.feature` | Supply Chain Operations Center workflows |
| **IMS & Lab** | `SpecializedLab.feature` | Specialized laboratory management flows |
| **IMS & Procurement** | `Vendor.feature` | Vendor management & onboarding |
| **IMS & Compliance** | `non_moh.feature` | Non-MOH entity workflows |

---

## Screenshots

### 1. Cypress E2E Specs Explorer
![Cypress Specs Explorer](docs/images/cypress-specs.png)

### 2. Test Execution & API Interception (`loginPage.feature`)
All 7 login scenarios passing against `uat.labprox.com` with XHR `POST /api/1.0/auth/login` and dashboard URL assertions:
![Cypress Login Feature Passing](docs/images/cypress-login-pass.png)

### 3. Live Map & Assertion Diagnostics (`VehicleTracking.feature`)
Real-time Cypress runner debugging on the XPL TMS Vehicle Tracking map:
![Cypress Vehicle Tracking](docs/images/cypress-vehicle-tracking.jpg)

### 4. Multiple Cucumber HTML Reporter — Dashboard
Overview of 7 core TMS features and 22 scenarios passing at 100% with environment metadata:
![Cucumber HTML Report Dashboard](docs/images/cucumber-report-dashboard.png)

### 5. Multiple Cucumber HTML Reporter — Feature & Step Breakdown
Detailed scenario tags (`@US001-01` .. `@US001-07`) and step-by-step Gherkin execution status:
![Cucumber HTML Report Feature Detail](docs/images/cucumber-report-feature.png)

### 6. Jira & Zephyr Scale BDD Traceability
Gherkin test scripts (`XPL-T113`) managed in Zephyr Scale and linked to Cypress automation:
![Zephyr Scale BDD Test Case](docs/images/zephyr-scale-bdd.png)

---

## Tech Stack

- **Test Runner:** Cypress `^12.14.0`
- **BDD / Gherkin:** `@badeball/cypress-cucumber-preprocessor` `^17.0.0`, `@cypress/browserify-preprocessor`
- **Plugins:** `cypress-xpath`, `cypress-real-events`
- **Reporters:** `multiple-cucumber-html-reporter` `^3.4.0`, `cucumber-html-reporter` `^7.1.0`, `cypress-mochawesome-reporter` `^3.5.0`, `mochawesome`
- **Test Management:** Jira Software + Zephyr Scale

---

## Getting Started

### Prerequisites
- **Node.js** (v16+ recommended) & **npm**

### Installation
```bash
npm install
```

### Running Tests

**Open Cypress Interactive Runner:**
```bash
npm run cypress:open
```

**Run all E2E tests in headless mode:**
```bash
npm run cypress:execution
```

**Generate the Multiple Cucumber HTML Report:**
```bash
node cucumber-html-report.js
```
The generated HTML report will be available at `./newreports/cucumber-htmlreport.html`.
