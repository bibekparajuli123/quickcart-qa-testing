# QA Internship – QuickCart Testing Project

This repo has the work I did for my QA / Software Testing internship. The whole project is built around one made-up e-commerce website called **QuickCart**, where users can browse products, add them to a cart, place orders and pay online. There is also an admin panel for managing products and orders.

Nothing here is tested against a real application. The idea is to practise the planning and documentation side of QA the way it would happen on a real project. I'll keep adding to this repo as the internship goes on.

## What's inside

```
.
├── Week1_Test_Plan/
│   └── QuickCart_Test_Plan_Week1.docx
├── Week2_Test_Cases/
│   ├── QuickCart_TestCases_Login_Registration.xlsx
│   └── QuickCart_TestCases_Shopping_Cart.xlsx
└── README.md
```

## Week 1 – Test Planning and Strategy

**File:** `QuickCart_Test_Plan_Week1.docx`

The test plan for QuickCart. It covers:

- the functional and non-functional requirements of the app
- test objectives and success criteria
- what is in scope and out of scope
- manual and automated testing approach (Selenium, TestNG, Postman, JMeter, OWASP ZAP, Jenkins)
- people, hardware, software and test environments
- an 8-week schedule with milestones and entry/exit criteria
- a risk table with mitigation for each risk
- how defects will be handled in JIRA

## Week 2 – Test Case Design and Documentation

I picked two modules from the Week 1 plan and wrote a separate Excel file for each.

| File | Module | Test cases |
|------|--------|-----------|
| `QuickCart_TestCases_Login_Registration.xlsx` | FR-01 User Registration / Login / Password Reset | 55 |
| `QuickCart_TestCases_Shopping_Cart.xlsx` | FR-03 Shopping Cart | 45 |

Every workbook has three sheets:

1. **Module Overview** – what the module does, the business rules, the test data used and the assumptions I made.
2. **Test Cases** – the actual test cases. Each one has an ID, description, preconditions, test data, steps, expected result, postconditions, and a reference to the business rule it checks. There are also columns for actual result and status so the sheet can be used when the tests are run.
3. **Coverage Summary** – counts by test type, priority, feature, status and business rule. These are formulas, so they update by themselves when the status column is filled in.

The test cases are a mix of four types:

- **Functional** – the normal, expected behaviour
- **Boundary** – values at the edge of a rule (for example password of 7, 8, 20 and 21 characters, or a cart total of $99.99, $100.00 and $100.01)
- **Negative** – invalid input, wrong credentials, empty fields, injection text
- **Edge** – unusual situations like double-clicking Register, or changing the cart in two browser tabs

## How to use the files

Open the `.xlsx` files in Excel, LibreOffice or Google Sheets. In the **Test Cases** sheet, write what actually happened in *Actual Result* and pick Pass, Fail or Blocked in *Status*. The Coverage Summary sheet will update on its own.

## Notes

- QuickCart, its prices, products and test accounts are all invented for this exercise.
- Time-based cases (account lock, session timeout, reset link expiry) assume the timeouts can be changed or the clock moved in the QA environment.

## Author

**Bibek Parajuli**
QA / Software Testing Intern
