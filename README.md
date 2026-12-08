# E-Commerce Website – Manual QA Testing

## Project Overview

This project focuses on manual quality assurance testing of an e-commerce web application using [SauceDemo](https://www.saucedemo.com/).

The purpose was to verify major e-commerce workflows, identify potential issues, and document testing activities through test plans, test cases, execution reports, and screenshots.

## Testing Objectives

- Verify user login and authentication functionality.
- Test product listing and sorting features.
- Validate shopping cart operations.
- Verify checkout form validation.
- Test order completion functionality.
- Document test results and potential defects.

## Application Under Test

- **Website:** https://www.saucedemo.com/
- **Browser:** Google Chrome
- **Operating System:** Windows
- **Testing Approach:** Manual Testing

## Modules Tested

| Module | Test Coverage |
|---|---|
| Login | Valid login, invalid credentials, empty fields, locked-out user |
| Products | Product display and sorting |
| Shopping Cart | Add products, remove products, cart verification |
| Checkout | Form validation, checkout navigation |
| Order | Order overview and order completion |

## Testing Types

- Functional Testing
- Positive Testing
- Negative Testing
- UI Testing
- Regression Testing
- Exploratory Testing

## Test Execution Results

| Metric | Result |
|---|---:|
| Total Test Cases | 25 |
| Passed | 25 |
| Failed | 0 |
| Blocked | 0 |
| Pass Rate | 100% |

No defects were identified within the executed test scenarios.

## Tools Used

- **Microsoft Excel:** Test case design and execution tracking
- **Visual Studio Code:** Test documentation
- **Google Chrome:** Application testing
- **Markdown:** Test reports and project documentation
- **Snipping Tool:** Screenshot evidence
- **Git & GitHub:** Version control and project hosting

## Project Structure

```text
ecommerce-manual-qa-project/
│
├── Test-Plan/
│   └── test_plan.md
│
├── Test-Cases/
│   └── test_cases.xlsx
│
├── Bug-Reports/
│   └── bug_report.md
│
├── Test-Execution/
│   └── test_execution_report.md
│
├── Test-Summary/
│   └── test_summary_report.md
│
├── Screenshots/
│   ├── order_confirmation.png
│   ├── shopping_cart.png
│   ├── login_error.png
│   ├── product_sorting.png
│   └── checkout_validation.png
│
└── README.md
```

## Screenshots

The following screenshots provide visual evidence of the testing activities.

### Login Error Validation
![Login Error](Screenshots/login_error.png)

### Shopping Cart
![Shopping Cart](Screenshots/shopping_cart.png)

### Product Sorting
![Product Sorting](Screenshots/product_sorting.png)

### Checkout Form Validation
![Checkout Validation](Screenshots/checkout_validation.png)

### Order Confirmation
![Order Confirmation](Screenshots/order_confirmation.png)

## Key Learnings

- Designing structured manual test cases.
- Executing positive and negative test scenarios.
- Validating expected and actual application behavior.
- Testing e-commerce workflows.
- Recording test execution results.
- Preparing test plans and test summary reports.
- Understanding defect documentation and reporting.

## Project Outcome

Successfully executed 25 manual test cases across five major application modules, achieving a 100% pass rate.

This project demonstrates practical knowledge of manual software testing, test documentation, and quality assurance processes.