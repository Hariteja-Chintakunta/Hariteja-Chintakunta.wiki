# My Test Automation Frameworks

I'm Hariteja Chintakunta, a QA Engineer with 12 years of experience, mostly in PEGA testing. I am moving into test automation. I built three test automation frameworks from scratch. This page explains each one in simple words: what it does, how it is built, and what I learned.

## The three projects at a glance

| Project | What it tests | Main tools | Tests |
|---|---|---|---|
| Playwright Capstone | AutomationExercise shopping site | TypeScript, Playwright | 18 |
| Selenium Capstone | SauceDemo shopping site | Java, Selenium, TestNG, Maven | 46 |
| REST Assured Capstone | GoRest Posts API | Java, REST Assured, TestNG | 3 |

## 1. Playwright Capstone

**Repo:** https://github.com/Hariteja-Chintakunta/playwright-capstone

**What it is:** An end-to-end test framework for the AutomationExercise shopping website, written in TypeScript with Playwright. It opens the site in a real browser and tests login, searching, adding to cart, and checkout — the same steps a real shopper does.

**How it is built:** It uses the Page Object Model (POM). Each page of the website has its own class (9 page classes), so a test reads like plain steps and the page details live in one place. Custom fixtures give every test the page objects it needs and block ads and tracking, so tests do not break on pop-ups. It also runs axe-core accessibility checks and visual regression checks (comparing screenshots with saved baselines), and it can intercept network calls.

**Tests:** 18 tests in 10 spec files (18 run, 1 skipped). Runs on Chromium, Firefox, and WebKit. One worker at a time because the tests share one shopping account.

**Run it:** `npm ci` then `npx playwright test`

## 2. Selenium Capstone

**Repo:** https://github.com/Hariteja-Chintakunta/Selenium-Capstone

**What it is:** An end-to-end test framework for the SauceDemo (Swag Labs) shopping website, written in Java with Selenium WebDriver, TestNG, and Maven. It tests login, sorting products, viewing a product, the cart, checkout, and the side menu.

**How it is built:** It uses the Page Object Model with PageFactory. Each page has its own class (9 page classes, for example AuthPage for login and InventoryPage for the product list). TestNG groups the tests (smoke: 8, regression: 45) and a listener takes a screenshot with a red outline around the element that failed. The browser and settings come from a config file (default: Edge, not headless). Reports are made with Extent Reports and Allure.

**Tests:** 46 tests in 8 test classes.

**Run it:** `mvn clean test`

**Honest note:** I have not yet run the full 46-test suite green on my laptop. The code is complete; the run is still to be done.

## 3. REST Assured Capstone

**Repo:** https://github.com/Hariteja-Chintakunta/restassured-capstone

**What it is:** An API test suite for the GoRest Posts API, written in Java with REST Assured and TestNG. It does not open a browser. It sends HTTP requests and checks the answers: status code, response time, and the data in the JSON.

**How it is built:** One test class (PostApiTest) with 3 tests that run in order, chained together: get the list of posts, then get one post's details, then search for a post. Each test depends on the one before it. The environment (QA or UAT) is chosen with `-Denv` and read from a properties file. Every check also confirms the answer came back in under 5 seconds.

**Tests:** 3 chained tests. GET requests only — no POST, PUT, or DELETE yet.

**Run it:** `mvn test` (use `-Denv=uat` to run against UAT)

## My real-time experience and projects

I have 12 years of experience in QA, mostly in PEGA testing. These are the real projects I worked on for clients. They are different from the three capstone frameworks above — I built those to learn automation; these are the live projects I tested at work.

### Healthfirst — PEGA migration (Perficient India, Jan 2026 – Present)

- **Role:** Senior Technical Consultant, Pega Test Lead (team of 8), Hyderabad (Hybrid).
- **Work:** Testing the migration of 18 Healthfirst applications from AWS to PEGA Cloud in 4 months, with 8 go-lives.

### Trimont — Appian testing (Maantic, Aug 2024 – Dec 2025)

- **Role:** Appian Test Lead (team of 8).
- **Work:** Tested VendReq and Appraisal Vendor Request for commercial real estate finance. Tools: Azure DevOps, HP Quality Center; also tested SharePoint integrations.

### United Fleet Management and Kornerstone BlueSky (Maantic, Jun 2023 – Jul 2024)

- **Role:** Pega Test Lead.
- **Work:** Tested the BlueSky platform for nationwide commercial vehicle leasing.

### Kornerstone Administrative Services — BlueSky (Maantic, Aug 2022 – Jun 2023)

- **Role:** Pega Test Lead.
- **Work:** Tested the BlueSky platform for automotive finance — vehicle service contracts, claims processing, and customer retention.

### NSW Strata Hub (Coforge / NSW Department, May 2021 – Jul 2022)

- **Role:** Business Analyst and PEGA QA Lead (team of 4).
- **Work:** Strata Hub and SIC Enhancements on PEGA 8.6, covering 83,000 strata schemes.

### Erste Bank, Germany (Capgemini, Sep 2020 – May 2021)

- **Role:** Pega Test Lead.
- **Work:** Tested a Guarantee processing application on PEGA 8.4.

### Vodafone, AIG, FedEx, Cotiviti (Virtusa, Mar 2014 – Sep 2020)

- **Roles:** Manual tester, PEGA tester, Senior QA Engineer.
- **Work:** Vodafone (UK telecom, manual testing, 3 years); AIG (PEGA testing for insurance claims, with AWS, databases, and API testing); FedEx (PEGA testing for courier services); Cotiviti (Senior QA Engineer, healthcare, PEGA testing with QTP and Selenium).

## What I learned

- How to build a framework from scratch, not just write single tests.
- Page Object Model: keep page details in one place so tests stay readable.
- How tests get their data, how they run, and how reports are made.
- How to be honest about what a framework does and does not do yet.

## Links

- Portfolio: https://hariteja-chintakunta.github.io/
- LinkedIn: https://www.linkedin.com/in/chintakunta-hariteja/
- Playwright Capstone: https://github.com/Hariteja-Chintakunta/playwright-capstone
- Selenium Capstone: https://github.com/Hariteja-Chintakunta/Selenium-Capstone
- REST Assured Capstone: https://github.com/Hariteja-Chintakunta/restassured-capstone