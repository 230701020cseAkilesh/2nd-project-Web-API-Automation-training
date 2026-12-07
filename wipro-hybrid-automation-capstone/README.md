# Hybrid Test Automation Framework (UI + API + Mobile)

**Wipro Web/API Automation Training – Capstone Project**

An end-to-end **hybrid test automation framework** built with **Java, Maven, Selenium WebDriver, Cucumber (BDD), TestNG, RestAssured and Appium**, following the **Page Object Model (POM)** design pattern. One framework runs Web UI tests, REST API tests, hybrid (UI + API) tests, and Android mobile tests.

---

## 1. Applications Under Test

| Layer  | Application | URL |
|--------|-------------|-----|
| Web UI | Swag Labs (Sauce Demo) e-commerce site | https://www.saucedemo.com |
| API    | JSONPlaceholder fake REST API (`/posts`) | https://jsonplaceholder.typicode.com |
| Mobile | Android built-in **Settings** app (no APK required) | via Appium on emulator/real device |

## 2. Tech Stack

| Requirement | Tool / Version |
|-------------|----------------|
| Language / Build | Java 11+, Maven 3.8+ |
| Design pattern | Page Object Model (+ API Object, ThreadLocal driver managers) |
| Web UI automation | Selenium WebDriver 4.21 |
| BDD + execution engine | Cucumber 7.14 + TestNG 7.9 (PicoContainer for dependency injection) |
| API automation | RestAssured 5.4 (+ JSON schema validation, Jackson POJOs) |
| Mobile automation | Appium Java Client 9.2 (UiAutomator2, Android) |
| Reporting | Extent Spark Report, Cucumber HTML + JSON reports |
| Failure handling | Auto screenshot on failure, rerun-failed-scenarios runner, Log4j2 logs |
| CI | GitHub Actions (`.github/workflows/ci.yml`) |

## 3. Framework Architecture

```
 Feature files (Gherkin)        <- business-readable test cases (@ui, @api, @mobile)
        |
 Step Definitions               <- glue code, no locators, no raw API calls
        |
 TestContext (PicoContainer)    <- shares state between steps of one scenario
        |
 +------------------+------------------+----------------------+
 | Page Objects     | API Objects      | Mobile Page Objects  |
 | (Selenium)       | (RestAssured)    | (Appium)             |
 +------------------+------------------+----------------------+
        |
 DriverFactory / DriverManager (ThreadLocal)  +  ConfigReader (config.properties)
        |
 Hooks (setup, teardown, screenshot on failure)  ->  Extent / Cucumber reports + Log4j2
```

## 4. Folder Structure

```
hybrid-test-automation-framework
├── .github/workflows/ci.yml            # GitHub Actions pipeline
├── pom.xml                             # Maven dependencies & plugins
├── testng.xml                          # Main suite (UI + API)
├── testng-rerun.xml                    # Re-run failed scenarios
├── README.md
├── .gitignore
└── src
    ├── main/java/com/wipro/capstone
    │   ├── config/ConfigReader.java            # reads config.properties (+ -D overrides)
    │   ├── driver/                             # DriverFactory, DriverManager, MobileDriverFactory, MobileDriverManager
    │   ├── pages/                              # BasePage, LoginPage, InventoryPage, CartPage, CheckoutPage
    │   │   └── mobile/SettingsPage.java        # Appium page object
    │   ├── api/                                # ApiClient (request spec), PostsApi
    │   │   └── models/Post.java                # POJO for request/response bodies
    │   └── utils/ScreenshotUtil.java
    └── test
        ├── java/com/wipro/capstone
        │   ├── context/TestContext.java        # per-scenario shared state
        │   ├── hooks/Hooks.java                # @Before / @After, failure screenshots
        │   ├── runners/                        # TestRunner, FailedScenariosRunner (Cucumber + TestNG)
        │   └── stepdefinitions/                # LoginSteps, ShoppingSteps, ApiSteps, MobileSteps
        └── resources
            ├── features/ui/                    # login, shopping, hybrid features
            ├── features/api/posts.feature
            ├── features/mobile/settings.feature
            ├── schemas/post-schema.json        # JSON schema for API validation
            ├── config.properties               # URLs, browser, credentials, Appium capabilities
            ├── extent.properties               # Extent report config
            └── log4j2.xml
```

## 5. Test Coverage

| Type | Scenarios |
|------|-----------|
| **UI** | Valid login, 4 data-driven negative logins (Scenario Outline), logout, add to cart, sort by price, full end-to-end checkout |
| **API** | GET all posts (200, 100 items), GET by id (data-driven + JSON schema), POST create (201), PUT update (200), DELETE (200), negative 404, response-time check |
| **Hybrid** | Verify backend API is healthy, then log in through the UI in the same scenario |
| **Mobile** | Launch Android Settings and verify connectivity options (optional, needs emulator + Appium) |

Tags: `@ui`, `@api`, `@mobile`, `@hybrid`, `@smoke`, `@regression`, `@negative`, `@e2e`

## 6. Prerequisites

- **JDK 11 or higher** (`java -version`)
- **Maven 3.8+** (`mvn -version`)
- **Google Chrome** (or Firefox / Edge) – drivers are downloaded automatically by Selenium Manager
- Internet access (the demo sites are public)
- *Only for mobile tests:* Node.js, Appium 2, Android Studio emulator (see section 9)

## 7. How to Run

```bash
# Run all UI + API tests (mobile excluded by default)
mvn clean test

# Run headless (no browser window)
mvn clean test -Dheadless=true

# Run in another browser
mvn clean test -Dbrowser=firefox

# Run only a tag
mvn clean test -Dcucumber.filter.tags="@smoke"
mvn clean test -Dcucumber.filter.tags="@api"
mvn clean test -Dcucumber.filter.tags="@ui and not @negative"

# Re-run only the failed scenarios from the last run
mvn test -DsuiteXmlFile=testng-rerun.xml
```

## 8. Reports, Logs and Failure Handling

After a run, open:

| Output | Location |
|--------|----------|
| **Extent Spark report** (main report) | `target/extent-reports/SparkReport.html` |
| Cucumber HTML report | `target/cucumber-reports/cucumber.html` |
| Cucumber JSON report | `target/cucumber-reports/cucumber.json` |
| Failure screenshots | `target/screenshots/` (also embedded in the Extent report) |
| Execution logs | `target/logs/automation.log` |
| List of failed scenarios | `target/failed_scenarios.txt` |

Failure handling: when a UI/mobile scenario fails, `Hooks.java` captures a screenshot, attaches it to the reports, then always closes the browser/session. RestAssured prints the full request/response only when a validation fails. Failed scenarios can be re-run with `testng-rerun.xml`.

## 9. Appium (Mobile) Setup – Optional

```bash
npm install -g appium
appium driver install uiautomator2
appium                                   # starts the server on http://127.0.0.1:4723
```

1. Start an Android emulator in Android Studio (or connect a real device with USB debugging) and check `adb devices`.
2. Update `mobile.device.name` in `src/test/resources/config.properties` if your device name is different.
3. Run: `mvn clean test -Dcucumber.filter.tags="@mobile"`

To test your own app, change `mobile.app.package` / `mobile.app.activity` (or add an `app` capability in `MobileDriverFactory`) and write new page objects under `pages/mobile`.

## 10. Configuration

All settings live in `src/test/resources/config.properties` and can be overridden on the command line with `-Dkey=value` (e.g. `-Dbrowser=edge -Dheadless=true`).

## 11. Key Design Decisions

- **POM**: locators and page actions live only in page classes; step definitions stay readable.
- **ThreadLocal drivers**: safe for parallel execution (set `parallel = true` in `TestRunner`).
- **Dependency injection (PicoContainer)**: one `TestContext` per scenario shares state between step classes.
- **Hybrid design**: UI, API and mobile tests share one runner, one config and one reporting setup; tags decide what runs.
- **Selenium Manager**: no manual driver downloads.

## 12. Author

**Akilesh Prasad I K** – Final-year B.E. Computer Science and Engineering, Rajalakshmi Engineering College, Chennai
GitHub: `<your-github-username>`
