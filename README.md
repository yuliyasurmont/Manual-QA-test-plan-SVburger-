# Manual-QA-test-plan-SVburger-
Manual QA Test Plan. This document includes manual test cases covering various functional, usability, boundary, and compatibility aspects. The tests were executed across multiple browsers and form fields including name, email, password, and button validation.
# A detailed test plan for the "Sign-Up" flow of the SVBurger web application.
🧪 SVBurger Sign-Up Page – QA Test Plan

## 📋 Overview
This project contains a detailed test plan created to manually validate the sign-up process of the *SVBurger* website. The testing focused on both functionality and usability across multiple input fields and buttons.

## 🎯 Goal
To ensure the *sign-up flow* works as expected in different browsers and input scenarios. The tests validate field behaviors, input constraints, button functionality, and error handling.

## 🧾 Coverage
The following form elements were tested:

- First Name
- Last Name
- Email
- Password (Create + Confirm)
- Sign-Up Button
- Location/Weather System (contextual logic)

## 🔍 Test Types Included
- ✅ *Functional tests*  
- 🧠 *Usability tests*  
- 🔄 *Sanity and boundary tests*  
- 🌐 *Cross-browser compatibility*

## 💡 Key Examples from Test Cases
| Field Tested | Scenario | Result |
|--------------|----------|--------|
| Email | Missing @ symbol | Error message in red |
| Password | Less than 8 characters | Fails validation |
| First Name | Contains numbers | Rejected |
| Sign-Up Button | All fields valid | Registration proceeds successfully |
| Browsers | Chrome + Firefox | Supported |

## 📄 File Format
- Excel Sheet (.xlsx)
- Each test case includes:
  - Test ID
  - Category
  - Description
  - Steps
  - Expected result
  - Actual result
  - Status (Pass/Fail)
  - Test Type (positive/negative/boundary)

## 👩‍💻 Created by
*Yuliya Surmont*  
QA Trainee | Manual Testing Specialist

---

🧪 *This project was created during QA training to demonstrate hands-on experience in manual testing, structured documentation, and real-world form
