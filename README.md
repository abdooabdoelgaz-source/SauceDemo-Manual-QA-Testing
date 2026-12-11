# SauceDemo Manual QA Testing Project

## Project Overview

This repository contains a manual QA testing project for the SauceDemo
demo e-commerce application.

**Application:** https://www.saucedemo.com/

**Testing focus:** Functional testing, negative testing, exploratory
testing, UI validation, cart and checkout flows, and regression testing.

## Repository Structure

-   `Test-Documentation/`
    -   `SauceDemo_QA_Test_Cases.xlsx` --- test case register, bug
        reports, and retest results.
    -   `Final_Test_Report.pdf` --- summary of the recorded execution
        and retesting outcomes.
-   `Evidence/` --- screenshots captured during test execution. Add the
    original screenshots here and use the related Bug ID in each
    filename.

## Test Summary

The available project record contains 25 test cases with documented
outcomes (TC-019 to TC-043): - **PASS:** 17 - **FAIL:** 7 -
**OBSERVATION:** 1

There are 8 originally reported bugs: - 5 reproduced during retesting:
BUG-001, BUG-003, BUG-004, BUG-005, BUG-007. - 2 not reproduced during
retesting: BUG-006, BUG-008. - 1 not retested in a controlled way:
BUG-002.

**Documentation note:** TC-001 to TC-018 are retained in the workbook as
`NOT DOCUMENTED` because their exact test steps and execution results
were not available in the recovered project record. They are not
included in the outcome totals.

## Evidence Naming Convention

Use clear filenames, for example: - `BUG-001_Empty_Cart_Checkout.png` -
`BUG-003_Problem_User_Product_Images.png` -
`BUG-004_Wrong_Product_Details.png` -
`BUG-005_Add_To_Cart_Unresponsive.png` -
`BUG-007_Visual_User_Product_Image.png` -
`BUG-008_Checkout_Retest_Complete.png`

Only add screenshots that actually exist and clearly support the related
finding.

## Tools

-   Manual testing in a web browser
-   Microsoft Excel for test case and bug tracking
-   PDF for the final test report

## Notes

This is a learning/portfolio project on a demo application. Bug severity
and priority values in the workbook are preliminary and can be refined
after impact review.
