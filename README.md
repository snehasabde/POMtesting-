OrangeHRM Automation Testing Using Playwright (POM)

** Project Overview:-

This project automates the testing of the OrangeHRM web application using Playwright, JavaScript, and the Page Object Model (POM) design pattern.

The project is designed to maintain reusable and organized automation scripts by separating page locators, page actions, common methods, and test scripts.

** Technologies Used:-

- JavaScript

- Playwright Test

- Node.js

- Visual Studio Code

- Page Object Model (POM)

- Git & GitHub

** Application Under Test

OrangeHRM Demo Application:-

https://opensource-demo.orangehrmlive.com/

** Project Structure:-
POMsimple/
│
├── BaseLibrary/
│   └── BaseClass.js
│
├── PageObject/
│   ├── LoginPageObject.js
│   ├── AdminPageObject.js
│   └── MyInfoPageObject.js
│
├── PageActions/
│   ├── LoginPageActions.js
│   ├── AdminPageActions.js
│   └── MyInfoPageActions.js
│
├── TestScript/
│   ├── LoginTest.spec.js
│   ├── AdminTest.spec.js
│   └── MyInfoTestScript.spec.js
│
├── playwright.config.js
├── package.json
├── package-lock.json
└── README.md

**Modules Covered:-

1. Login Module

Launch OrangeHRM application.

Enter username and password.

Click Login button.

Verify successful navigation to the Dashboard.

2. Admin Module

Navigate to Admin menu.

Add a new user.

Select User Role.

Enter Employee Name.

Select user Status.

Enter Username and Password.

Save the user.

Search for the created user.

Delete the user.

Verify successful deletion notification.

3. My Info Module

Navigate to My Info menu.

Enter First Name, Middle Name, and Last Name.

Enter Employee ID and Other ID.

Enter Driver's License Number.

Enter License Expiry Date.

Select Nationality.

Select Marital Status.

Enter Date of Birth.

Select Gender.

Save Personal Details.

Verify successful save notification.

**Page Object Model Architecture

This project follows the Page Object Model design pattern.

BaseLibrary

Contains common browser methods.

Handles application navigation and browser closing.

PageObject:-

Stores web element locators.

Maintains separate locator classes for each application module.

PageActions:-

Contains reusable methods to perform actions on web elements.

Extends the corresponding Page Object classes.

TestScript:-

Contains test cases for Login, Admin, and My Info modules.

Executes test scenarios using Playwright Test.

** Installation and Setup

Step 1: Clone Repository
git clone YOUR_GITHUB_REPOSITORY_URL

Step 2: Navigate to Project Folder

cd POMsimple

Step 3: Install Dependencies

npm install

If Playwright Test is not installed correctly, install it using:

npm install -D @playwright/test

Step 4: Install Playwright Browsers

npx playwright install

** Execute Test Cases

Run all test cases:

npx playwright test

Run Login Test:

npx playwright test TestScript/LoginTest.spec.js

Run Admin Test:

npx playwright test TestScript/AdminTest.spec.js

Run My Info Test:

npx playwright test TestScript/MyInfoTestScript.spec.js

** Test Reports:-

Generate and view the Playwright HTML report:

npx playwright show-report

The project uses the HTML reporter configured in playwright.config.js.

** Demo Login Credentials:-

Username: Admin

Password: admin123

**Project Objectives:-

Understand Playwright automation using JavaScript.

Implement Page Object Model architecture.

Create reusable page action methods.

Maintain separate Page Object and Test Script classes.

Automate Login, Admin, and My Info modules.

Perform CRUD-related user management operations.

Generate Playwright HTML test reports.
