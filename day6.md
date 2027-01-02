# Test plan 



1. Write a one-page plan: scope, out of scope, approach, environment, risks, entry and exit criteria.

## Test Plan – Login, Cart & Checkout Functionality

**Project:** SauceDemo Website  
**Application URL:** https://www.saucedemo.com/  
**Testing Type:** Functional Testing (Manual Testing)  
**Prepared By:** Sayali

## 1. Scope of Testing

- **Login:** Verify valid and invalid login, empty fields, incorrect credentials and logout.
- **Cart:** Verify adding products, removing products, cart count and product details.
- **Checkout:** Verify checkout form, mandatory fields, order summary and successful order placement.
- **UI Validation:** Verify buttons, labels, error messages and navigation.

## 2. Out of Scope

- Payment gateway integration.
- Database and server-side testing.
- Security and penetration testing.
- Performance and load testing.
- Third-party integrations.
- Mobile application testing.

## 3. Testing Approach

Manual testing will be performed using the following approach:

1. Understand the application requirements.
2. Prepare test scenarios and test cases.
3. Execute positive and negative test cases.
4. Compare actual results with expected results.
5. Report defects with proper steps and screenshots.
6. Perform retesting after bug fixes.
7. Perform regression testing to ensure existing functionality works correctly.
8. Prepare a final test summary report.

## 4. Test Environment

| Component | Details |
|---|---|
| Application | SauceDemo |
| URL | https://www.saucedemo.com/ |
| Operating System | Windows 10/11 |
| Browser | Google Chrome |
| Testing Type | Manual Testing |
| Test Data | Valid and invalid login credentials |
| Tools | Excel, Jira (if available) |

## 5. Risks and Mitigation

| Risks | Mitigation |
|---|---|
| Website may be unavailable | Retry testing after some time. |
| Incorrect test data | Verify test data before execution. |
| Defects may affect other modules | Perform regression testing. |
| Browser compatibility issues | Test on supported browsers. |
| Limited testing time | Prioritize critical test cases. |

## 6. Entry Criteria

- Application is accessible.
- Requirements are understood.
- Test environment is ready.
- Test cases are prepared and reviewed.
- Test data is available.

## 7. Exit Criteria

- All planned test cases are executed.
- All critical test cases pass.
- Critical and high-severity defects are fixed or documented.
- Fixed defects are successfully retested.
- Regression testing is completed.
- Test summary report is prepared.

## Conclusion

The objective of this test plan is to verify that the Login, Cart and Checkout modules of SauceDemo work as expected and provide a smooth user experience.







2. Explain strategy vs plan in 3 lines.

| Point | Test Strategy | Test Plan |
| :--- | :--- | :--- |
| **Answers** | How do we test in general? | What will we test now, who, and when? |
| **Covers** | Company or whole project | One project or release |
| **Detail** | Broad | Specific |
| **Changes** | Rarely | Often |
