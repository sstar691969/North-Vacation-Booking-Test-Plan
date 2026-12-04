
# 1. Define the Test Context

## 1.1 Project Description

The North Vacation Booking application is a vacation rental booking system that allows users to select rental properties, enter check-in and checkout dates, specify the number of guests, create reservations, and view their existing bookings.

The purpose of testing is to verify that the application's booking functionality works correctly, that user inputs are validated, and that bookings are calculated and recorded accurately before the application is released.

## 1.2 Test Objectives

The following are the two primary test objectives:

**Objective 1: Verify Booking Functionality**

Confirm that users can successfully select a vacation rental, enter valid check-in and checkout dates, specify the number of guests, and create a booking. Verify that the application correctly calculates the booking cost, including nightly rates, cleaning fees, and additional guest charges.

**Objective 2: Verify Data Validation and Booking Management**

Confirm that the application prevents invalid booking information, correctly handles minimum and maximum booking limits, and allows users to view their existing bookings. Verify that increasing, decreasing, and resetting values works as expected.

## 1.3 Features In Scope

The following application features are included in the testing scope:

- Vacation rental selection.
- Check-in and checkout date selection.
- Validation of booking durations between 1 and 31 nights.
- Guest selection between 1 and 12 guests.
- Validation of minimum and maximum guest limits.
- Booking price calculations.
- Nightly rental rate of $200.
- Cleaning fee of $50.
- Additional charge of $25 per night for bookings with more than five guests.
- Creating and saving a booking.
- Viewing existing bookings.
- Increasing, decreasing, and resetting booking values.
- Error handling and validation messages.

## 1.4 Features Out of Scope

The following features are excluded from this test cycle:

- Payment gateway and credit card processing.
- Refund processing and payment disputes.
- Third-party hotel or rental integrations.
- Email and SMS notification services.
- User authentication and account registration, unless required for booking access.
- Production deployment and infrastructure testing.

## 1.5 Test Basis

Testing activities will be based on the following sources:

- Assignment requirements for the North Vacation Booking application.
- Application functionality and user workflows.
- Existing user stories and booking requirements.
- Application source code and implemented business logic.
- Booking rules for rental dates, guest limits, and price calculations.
- Application interface and expected user interactions.

These sources will be used to develop test scenarios, test cases, and expected results.

## 1.6 Assumptions and Constraints

**Assumptions:**

- The application is available in a test environment before testing begins.
- Testers have access to the booking application and the necessary test data.
- The booking rules and expected calculations are defined and available.
- Users can create and view bookings without requiring actual payment processing.

**Constraints:**

- Testing will be completed within the project schedule.
- Testing resources and available personnel may be limited.
- Testing will focus on the application's booking functionality rather than excluded third-party services.
- Testing results depend on the availability and stability of the test environment.

## 1.7 Test Context Summary

The primary focus of this test plan is to ensure that the North Vacation Booking application provides accurate booking calculations, validates user inputs, and allows users to create and view vacation rental bookings successfully.

Testing will help identify defects, reduce release risks, and improve the application's overall quality and reliability.


# 2. Identify Roles and Responsibilities

## 2.1 Testing Team Roles

The North Vacation Booking application testing process requires collaboration between testers, developers, and the product owner. Each role has specific responsibilities to ensure that the application meets its requirements and is ready for release.

### Role 1: QA Tester

**Responsibilities:**
- Review application requirements and identify testing objectives.
- Create and execute manual and automated test cases.
- Verify rental selection, booking dates, guest counts, and price calculations.
- Identify, document, and report software defects.
- Perform regression testing after defects are corrected.
- Prepare test results and communicate testing progress.

**When Involved:**

During test planning, test case development, test execution, defect verification, and final testing.

**Communication:**

Communicates with developers to report defects and with the product owner to clarify requirements and provide testing updates.

### Role 2: Software Developer

**Responsibilities:**
- Develop and maintain the booking application.
- Review application code and correct identified defects.
- Support the QA tester with technical questions.
- Verify that fixes address reported problems.
- Maintain application functionality and stability.

**When Involved:**

During development, integration testing, defect resolution, and regression testing.

**Communication:**

Communicates with QA testers regarding defects and testing results and with the product owner regarding technical progress and implementation changes.

### Role 3: Product Owner / Project Manager

**Responsibilities:**
- Define and communicate application requirements.
- Establish project priorities and release expectations.
- Review and approve the test scope and objectives.
- Clarify expected booking behavior and business rules.
- Review testing progress, risks, and unresolved defects.
- Participate in release readiness decisions.

**When Involved:**

During requirements review, test planning, testing progress reviews, and final release approval.

**Communication:**

Communicates with QA testers and developers to coordinate project activities, resolve requirement questions, and review testing outcomes.

## 2.2 Roles and Responsibilities Summary

| Role | Responsibilities | When Involved | Communication |
|---|---|---|---|
| QA Tester | Designs, executes, and documents test cases; reports defects | Planning, execution, and regression testing | Developers and product owner |
| Software Developer | Develops application features and fixes reported defects | Development, defect resolution, and regression testing | QA tester and product owner |
| Product Owner / Project Manager | Defines requirements, priorities, and release expectations | Planning, progress reviews, and release evaluation | QA tester and developers |

## 2.3 Team Collaboration

All testing team members will work together to identify problems, communicate testing progress, and ensure that the booking application meets its expected requirements.

The QA tester will report defects with supporting evidence. Developers will investigate and resolve reported issues. The product owner or project manager will review testing progress and help determine whether the application is ready for release.

Effective communication and collaboration will help reduce testing delays and improve the overall quality of the North Vacation Booking application.

# 3. Define the Test Approach

## 3.1 Testing Strategy

The North Vacation Booking application will be tested using a combination of manual and automated testing. The testing strategy will focus on verifying application functionality, identifying defects, validating booking calculations, and ensuring that users can successfully complete the booking process.

Testing will follow a structured approach, beginning with individual application components and progressing to complete booking workflows.

## 3.2 Test Levels

The following test levels will be used:

**1. Component Testing**

Individual application components will be tested to verify that they function correctly. Examples include rental selection, date selection, guest counters, and booking price calculations.

**2. Integration Testing**

Testing will verify that different application components work together correctly. For example, selected rental information, booking dates, guest counts, and calculated prices must be correctly combined when creating a booking.

**3. System Testing**

The complete booking application will be tested from the user's perspective. Testers will verify that users can select rentals, enter booking information, create reservations, and view existing bookings.

## 3.3 Test Types

The following test types will be performed:

**Functional Testing**

Verify that application features work according to the requirements, including rental selection, date entry, guest selection, booking creation, and viewing reservations.

**Boundary Value Testing**

Verify application behavior at the limits of accepted input values, including:

- Minimum booking duration: 1 night.
- Maximum booking duration: 31 nights.
- Minimum guest count: 1 guest.
- Maximum guest count: 12 guests.
- Additional guest charge when the number of guests exceeds 5.

**Regression Testing**

Verify that previously working application features continue to function correctly after developers make changes or fix reported defects.

**Usability Testing**

Evaluate whether users can understand and navigate the booking interface and complete the booking process without unnecessary difficulty.

## 3.4 Test Techniques

The following testing techniques will be used:

**1. Equivalence Partitioning**

Input values will be divided into valid and invalid groups to reduce the number of test cases while maintaining meaningful coverage.

For example:
- Valid guest values: 1–12.
- Invalid guest values: less than 1 or greater than 12.

**2. Boundary Value Analysis**

Test cases will focus on values at and around the minimum and maximum allowed limits.

Examples:
- Booking duration: 0, 1, 2, 30, 31, and 32 nights.
- Guest count: 0, 1, 2, 11, 12, and 13 guests.

**3. Decision-Based Testing**

Testers will verify that different booking conditions produce the correct results.

For example, bookings with five or fewer guests should not receive the additional guest charge, while bookings with more than five guests should receive the additional $25 per night charge.

## 3.5 Manual and Automated Testing

**Manual Testing**

Manual testing will be used to evaluate the application's user interface, navigation, booking workflows, validation messages, and overall usability.

**Automated Testing**

Automated tests will be used where appropriate to verify repeatable functionality, including:

- Guest count validation.
- Booking date validation.
- Rental price calculations.
- Cleaning fee calculations.
- Additional guest charges.
- Booking creation and retrieval.

Automated tests will help identify regressions and reduce repetitive testing work.

## 3.6 Test Deliverables

The following testing deliverables will be created:

| Deliverable | Description |
|---|---|
| Test Plan | Documents testing objectives, scope, resources, risks, and schedule |
| Test Cases | Defines test steps, input data, and expected results |
| Automated Test Files | Contains automated tests for repeatable application functionality |
| Test Results | Records passed and failed test cases |
| Defect Reports | Documents identified defects and their severity |
| Test Completion Report | Summarizes testing activities, results, and outstanding issues |

## 3.7 Test Approach Summary

The testing approach combines component, integration, and system testing with functional, boundary value, regression, and usability testing.

Manual and automated techniques will be used to verify that the North Vacation Booking application meets its requirements, calculates booking costs accurately, validates user information, and provides a reliable booking experience before release.


# 4. Identify Test Requirements

## 4.1 Test Environment

Testing will be performed in a development or dedicated test environment that provides access to the North Vacation Booking application.

The test environment must allow testers to select vacation rentals, enter booking information, create reservations, and view existing bookings.

The environment should be configured to closely represent the application's expected operating conditions.

## 4.2 Browsers and Devices

The application will be tested using the following browsers:

- Google Chrome.
- Mozilla Firefox.
- Microsoft Edge.
- Apple Safari.

Testing will include:

- Desktop computers and laptop screens.
- Mobile phone screen sizes.
- Tablet screen sizes.

Cross-browser and responsive testing will help identify display problems and differences in application behavior.

## 4.3 Testing Tools

The following tools will support testing activities:

| Tool | Purpose |
|---|---|
| Visual Studio Code | Review application code and manage test files |
| Google Chrome DevTools | Inspect application behavior and troubleshoot browser issues |
| Git and GitHub | Manage source code, test documentation, and project changes |
| Jest | Execute automated JavaScript tests where applicable |
| React Testing Library | Test user interactions and application components |
| Manual testing | Verify booking workflows and usability |
| Browser console | Identify JavaScript errors and application warnings |

## 4.4 Test Data

Test data will be prepared to verify valid and invalid booking scenarios.

Examples include:

| Test Data | Example Values | Purpose |
|---|---|---|
| Rental selection | Available vacation rentals | Verify rental selection |
| Check-in date | Valid future date | Verify date selection |
| Checkout date | One or more days after check-in | Verify booking duration |
| Minimum nights | 1 night | Test minimum booking limit |
| Maximum nights | 31 nights | Test maximum booking limit |
| Invalid duration | 0 or 32 nights | Verify date validation |
| Minimum guests | 1 guest | Test minimum guest limit |
| Maximum guests | 12 guests | Test maximum guest limit |
| Invalid guest count | 0 or 13 guests | Verify guest validation |
| Additional guest pricing | 6 guests or more | Verify additional charges |
| Booking records | Valid and invalid booking scenarios | Verify booking creation and retrieval |

The test data will help verify that the application correctly processes booking information and calculates the expected rental costs.

## 4.5 Access and Permissions

The testing team will require:

- Access to the North Vacation Booking application.
- Access to the project's source code repository.
- Permission to create and view test bookings.
- Access to the development or test environment.
- Permission to review and report application defects.
- Access to the required testing tools.

No real customer payment information will be used during testing.

## 4.6 Personnel and Training

The testing process will require participation from the following team members:

- QA tester responsible for preparing and executing test cases.
- Software developer responsible for resolving defects.
- Product owner or project manager responsible for clarifying requirements and reviewing testing progress.

Team members should understand the application's booking requirements, basic testing procedures, defect reporting, and the expected booking calculations.

## 4.7 Test Requirements Summary

The testing process requires a stable test environment, compatible browsers and devices, appropriate testing tools, prepared test data, and access to the application.

Having these resources available before testing begins will help the team execute test cases efficiently and identify application defects before release.


# 5. Create a Risk Register

## 5.1 Risk Assessment Overview

Risk assessment helps identify potential problems that could affect the quality of the North Vacation Booking application or the successful completion of testing.

The testing team will evaluate each risk based on its likelihood of occurring and its potential impact on the application or project schedule.

Risks will be monitored throughout the testing process, and mitigation strategies will be used to reduce their potential effects.

## 5.2 Risk Register

The following risks have been identified for the North Vacation Booking application:

| ID | Risk Description | Risk Type | Likelihood | Impact | Mitigation Strategy |
|---|---|---|---|---|---|
| R1 | The application may allow users to enter invalid check-in or checkout dates, resulting in incorrect bookings. | Product Risk | Medium | High | Perform date validation and boundary value testing to verify minimum and maximum booking durations. |
| R2 | The application may calculate rental costs incorrectly, including nightly rates, cleaning fees, or additional guest charges. | Product Risk | Medium | High | Create test cases covering different booking durations and guest counts. Compare calculated prices against expected results. |
| R3 | The application may fail to save bookings or correctly display previously created reservations. | Product Risk | Medium | High | Perform integration and system testing to verify booking creation, data storage, and retrieval. |
| R4 | The test environment may become unavailable or unstable during scheduled testing activities. | Project Risk | Low | High | Confirm environment availability before testing and coordinate with developers to resolve technical issues. |
| R5 | Testing activities may be delayed because of limited personnel or insufficient time. | Project Risk | Medium | Medium | Prioritize high-risk test cases, assign responsibilities, and monitor the testing schedule. |
| R6 | Changes to application code may introduce new defects into previously working functionality. | Product Risk | Medium | Medium | Perform regression testing after application updates and defect corrections. |

| R7 | A sudden increase in customer traffic during peak tourist season may overload the application, resulting in slow response times, failed booking requests, or application downtime. | Product Risk | High | High | Perform load testing and stress testing to evaluate application performance under normal, peak, and extreme customer traffic. Monitor server resources, response times, and error rates. |
| R8 | Multiple customers may attempt to reserve the same rental property at the same time, potentially resulting in duplicate or conflicting bookings. | Product Risk | Medium | High | Perform concurrent user testing to verify that the application prevents duplicate reservations and correctly manages booking availability. |

## 5.3 Risk Likelihood and Impact Definitions

The following definitions will be used to evaluate risks:

**Likelihood:**

- Low: The risk is unlikely to occur.
- Medium: The risk has a reasonable possibility of occurring.
- High: The risk is likely to occur during the project.

**Impact:**

- Low: The risk has a minor effect on testing or application functionality.
- Medium: The risk may cause delays or affect some application features.
- High: The risk may prevent important functionality from working correctly or delay release.

## 5.4 Risk Mitigation and Monitoring

The QA tester and project manager will monitor identified risks throughout the testing process.

High-impact risks involving booking validation, price calculations, and booking data will receive priority during test execution.

If a risk becomes an actual issue, the team will document the problem, communicate it to the appropriate team members, and implement corrective actions.

## 5.5 Risk Register Summary

The risk register identifies potential product and project problems that could affect the North Vacation Booking application's quality and release schedule.

Prioritizing high-impact risks and applying appropriate mitigation strategies will help reduce defects, improve testing efficiency, and support a successful application release.

## 6. Define Entry Criteria

Entry criteria are the requirements that must be satisfied before the testing team begins test execution. These conditions help ensure that the North Vacation Booking application, testing environment, and test resources are ready.

### 6.1 Entry Criteria

The following conditions must be met before testing begins:

1. **Application Availability:** The North Vacation Booking application must be installed, running, and accessible in the test environment without critical startup errors.

2. **Test Environment Readiness:** The testing environment, including the required database, browser, and application configuration, must be available and working correctly.

3. **Test Cases Prepared:** At least 90% of the planned test cases must be written, reviewed, and ready for execution.

4. **Test Data Available:** Test data must be prepared for rental selections, check-in and checkout dates, guest counts, pricing calculations, and booking records.

5. **Critical Features Available:** The main application features must be implemented and accessible, including rental selection, date selection, guest selection, booking creation, and viewing existing bookings.

6. **Team Responsibilities Assigned:** The QA Tester, Software Developer, and Product Owner/Project Manager must understand their testing responsibilities and communication procedures.

### 6.2 Entry Criteria Approval

The QA Tester will verify that the entry criteria have been met before beginning test execution. Any unmet critical condition must be reported to the Software Developer or Project Owner and resolved before testing proceeds.

### 6.3 Summary

Entry criteria ensure that the application, test environment, test cases, and required resources are ready. Meeting these conditions reduces delays and allows testing to begin in an organized and effective manner.

## 7. Define Exit Criteria

Exit criteria are the conditions that must be satisfied before testing can be considered complete. These criteria help determine whether the North Vacation Booking application meets its testing objectives and is ready for review.

### 7.1 Exit Criteria

The following conditions must be met before testing is considered complete:

1. **Test Execution Completion:** At least 95% of the planned test cases must be executed.

2. **Critical Defects Resolved:** All critical and high-priority defects identified during testing must be fixed and successfully retested, or formally documented and approved for acceptance.

3. **Booking Functionality Verified:** Rental selection, check-in and checkout dates, guest selection, booking creation, and viewing existing bookings must pass their planned functional tests.

4. **Pricing Accuracy Verified:** Booking calculations must correctly apply the $200 nightly rental rate, $50 cleaning fee, and additional $25 per night for bookings with more than five guests.

5. **Regression Testing Completed:** Regression tests must confirm that fixes and code changes have not broken previously working application features.

6. **Test Results Documented:** Test execution results, failed test cases, defects, and unresolved issues must be documented and shared with the appropriate project stakeholders.

### 7.2 Exit Criteria Approval

The QA Tester will review the test results and verify whether the exit criteria have been met. The Product Owner/Project Manager will review outstanding defects and determine whether any remaining issues can be accepted before the testing effort is formally closed.

### 7.3 Summary

Exit criteria provide measurable conditions for determining when testing is complete. They help ensure that the main booking features work correctly, important defects are addressed, and test results are documented before the application is approved for the next stage.

## 8. Create a Test Schedule

"This proposed two-week testing schedule may be organized as a testing sprint in an Agile development environment. Activities will be prioritized and monitored throughout the sprint."

The test schedule identifies the activities required to plan, execute, and complete testing of the North Vacation Booking application. Each activity includes an estimated duration, responsible role, and dependency.

### 8.1 Testing Schedule

| Activity | Description | Responsible Role | Estimated Duration | Dependency |
|---|---|---|---|---|
| 1. Test Planning | Review application requirements, testing objectives, scope, and risks. | QA Tester | 1 day | None |
| 2. Test Case Development | Create and review test cases for rental selection, dates, guests, pricing, and bookings. | QA Tester | 2 days | Test planning completed |
| 3. Test Environment Setup | Prepare the application, database, browsers, test accounts, and test data. | Software Developer | 1 day | Application available |
| 4. Functional Testing | Test rental selection, date validation, guest selection, pricing, and booking creation. | QA Tester | 2 days | Test cases and environment ready |
| 5. Integration and System Testing | Verify that application components work together and booking information is saved and retrieved correctly. | QA Tester and Software Developer | 2 days | Functional testing completed |
| 6. Performance and Security Testing | Evaluate application response under increased customer traffic and check for unauthorized access to booking information. | QA Tester and Software Developer | 2 days | Stable test environment |
| 7. Defect Reporting and Retesting | Document defects, verify fixes, and perform regression testing. | QA Tester and Software Developer | 2 days | Initial testing completed |
| 8. Final Test Report | Summarize test results, unresolved defects, exit criteria, and recommendations. | QA Tester and Product Owner/Project Manager | 1 day | Testing and retesting completed |

### 8.2 Schedule Dependencies

Testing activities depend on the successful completion of earlier activities. For example:

- Test cases must be prepared before formal test execution begins.
- The test environment must be available before functional testing starts.
- Integration and system testing follow initial functional testing.
- Defects must be documented before developers can correct them.
- Retesting and regression testing must be completed before the final test report is prepared.

### 8.3 Schedule Monitoring

The QA Tester will monitor testing progress and report delays or changes to the Product Owner/Project Manager. If testing activities take longer than expected, high-priority and high-risk test cases will receive priority.

The schedule may be adjusted based on application readiness, defect severity, available resources, and testing results.

### 8.4 Summary

The proposed testing schedule organizes the work into eight activities, from initial planning through final reporting. It establishes responsibilities, estimated durations, and dependencies to help the team complete testing in an organized and timely manner.


## 9. Create a Communication Plan

The communication plan defines how testing information will be shared among the QA Tester, Software Developer, Product Owner/Project Manager, and other project stakeholders during the North Vacation Booking application testing process.

An effective communication plan improves team efficiency, reduces unnecessary project costs, prevents duplicated work, and helps identify problems early. Clear and timely communication allows the team to resolve defects faster, avoid unnecessary delays, and reduce the cost of fixing problems later in development.

### 9.1 Project Stakeholders

The following stakeholders have an interest in the quality, development, testing, and successful delivery of the North Vacation Booking application:

- **Product Owner:** Represents the business needs and ensures the application meets project objectives.
- **Project Manager:** Oversees project activities, schedule, resources, and communication.
- **QA Tester:** Plans and performs testing, documents defects, and reports test results.
- **Software Developer:** Develops application features, investigates defects, and implements fixes.
- **Customers/End Users:** Use the booking application to select rentals, enter travel dates, make reservations, and view booking information.
- **Business Stakeholders:** Have an interest in application reliability, customer satisfaction, operational efficiency, and business performance.

### 9.2 Communication Activities

| Information to Communicate | Audience/Stakeholders | Communication Method | Frequency |
|---|---|---|---|
| Testing progress and completed activities | QA Tester, Software Developer, Product Owner, Project Manager | Progress updates or brief team meetings | Daily |
| Defects and application errors | QA Tester, Software Developer | GitHub Issues or project tracking tools | As defects are identified |
| High-priority risks and blockers | QA Tester, Software Developer, Product Owner, Project Manager | Email or team meeting | Immediately when identified |
| Test case results and failed tests | QA Tester, Software Developer, Product Owner | Test results documentation | After each testing cycle |
| Development fixes and retesting status | QA Tester, Software Developer | GitHub Issues and team communication | As fixes are completed |
| Final testing results and recommendations | Product Owner, Project Manager, Business Stakeholders | Final test report and review meeting | At the end of testing |
| Customer-impacting problems and application reliability concerns | Product Owner, Project Manager, Business Stakeholders | Status reports and stakeholder updates | When significant issues are identified |

### 9.3 Communication Responsibilities

- **QA Tester:** Reports testing progress, documents defects, communicates failed test cases, identifies testing risks, and prepares the final test report.
- **Software Developer:** Communicates development progress, investigates reported defects, provides updates on fixes, and supports retesting.
- **Product Owner:** Reviews testing progress and confirms that the application meets business and customer requirements.
- **Project Manager:** Coordinates project activities, monitors deadlines, manages resources, and communicates schedule changes.
- **Business Stakeholders:** Review significant project updates, risks, application quality, and final testing recommendations.
- **Customers/End Users:** Provide feedback about usability, booking problems, and the overall customer experience when user feedback is collected.

### 9.4 Defect Communication Process

When a defect is discovered, the QA Tester will:

1. Record the defect with a clear description and steps to reproduce it.
2. Include the expected result and actual result.
3. Assign a priority or severity level.
4. Notify the Software Developer.
5. Retest the application after the developer provides a fix.
6. Update the defect report with the final result.
7. Communicate unresolved critical defects to the Product Owner and Project Manager.

### 9.5 Communication Efficiency and Cost Reduction

An effective communication plan can improve project efficiency and reduce costs in several ways:

1. **Early Problem Detection:** Reporting defects early reduces the time and expense required to fix problems later.
2. **Reduced Rework:** Clear communication prevents misunderstandings, duplicated work, and unnecessary development changes.
3. **Faster Decision-Making:** Keeping stakeholders informed allows project decisions to be made more quickly.
4. **Reduced Meeting Costs:** Using GitHub Issues, written progress reports, and email updates can reduce unnecessary meetings and save employee time.
5. **Better Resource Management:** Assigning clear responsibilities helps the team use available personnel and development resources efficiently.
6. **Improved Customer Satisfaction:** Identifying booking, pricing, and performance problems before release helps prevent customer complaints and potential business losses.

### 9.6 Communication and Escalation

Critical defects, security concerns, booking failures, and major performance problems must be reported to the Software Developer, Product Owner, and Project Manager immediately.

If a problem cannot be resolved within the planned schedule, the QA Tester will communicate the issue and its potential impact so stakeholders can determine the next steps.

### 9.7 Summary

The communication plan ensures that testing progress, defects, risks, and final results are shared with the appropriate team members and stakeholders. Effective communication improves collaboration, reduces unnecessary costs, prevents duplicated work, and supports faster problem resolution. It also helps ensure that the North Vacation Booking application meets business requirements and provides a reliable experience for customers.