# Table Of Contents
1. Testing Policy Introduction
2. Unit, Integration and End-To-End Testing Policy
	1. Unit Testing
		1. Objective
		2. Backend Example & Coverage
		3. Frontend Example
		4. Technology
	2. Integration Testing
		1. Objective
		2. Example
		3. Technology 
	3. End-To-End Testing
		1. Objective
		2. Technology 
		3. Process
		4. Output
3. Automated tests
4. Quality Requirement Tests

---
## 1. Testing Policy Introduction
- This testing policy helps us greatly in our software development process. Following this policy allows us to create and write code that consistently meets the highest standards of quality and reliability. All team members are required to follow these guidelines to ensure the projects lifecycle is successful and testing is performed in all services within the system.
## 2. Unit, Integration and End-To-End Testing Policy
- This section details the testing policy for our software development initiatives, covering unit, integration and end-to-end testing policies that helps us to maintain a reliable codebase. The policy aims to enforce testing practices, encourage automation, and support team collaboration.

- All of our unit and integration tests are automated throughout the system. They are integrated into the GitHub pipeline to ensure they run consistently. The target testing goal is above 80%, however if it files that we deem unnecessary for testing such as API routes or GORM models we do not consider these as failed testing, only files that perform services or create components. 

### 2.1 Unit testing
#### **2.1.1 Objective**
- Our unit tests are performed within both the frontend and backend of our application. These tests focus on verifying the functionality of individual software components, ensuring that each method or function performs as intended. This includes writing both positive and negative tests to ensure that both the error handling and success states of a function work as intended.
#### **2.1.2 Backend Example & Coverage**
- Example:
	- <img width="806" height="895" alt="SMS_unit_test" src="https://github.com/user-attachments/assets/19a5f8ab-5950-48cf-b5f3-6595733cedcf" />
- Coverage:
	- <img width="850" height="350" alt="Unit_sms_coverage" src="https://github.com/user-attachments/assets/77078c45-83df-40e9-98a6-afecdb04d7c1" />

- As we can see in the above `GO` unit test which tests the SMS service we have within our system the unit test is created by mocking an HTTP Client as we do not actually want to test if the integration between the API and our system works, we just want to see if the functions we have created will work using a mocked client.
- We can then view how much of a function is tested by looking at the code coverage report, which highlights lines in green if these lines are run in the automated testing.
- The go unit tests are structured with the build tag `//go:build unit`.
#### **2.1.3 Frontend Example**
- <img width="607" height="877" alt="frontend_unit" src="https://github.com/user-attachments/assets/d158125e-9839-4ffb-acd0-1938fc881572" />
- As we can in the image above the frontend tests mainly test if the REACT components we have created can render, allow for inputs, send the correct requests and are all used with a mock API and do not integrate with the real Go API.
#### **2.1.4 Technology**
- Backend unit tests are tested using GO's built in testing feature called go test and can be run as follows:
	- Files meant only for unit testing include the build tag `//go:build unit`. and can be run using the command `go test -v -tags=unit`
- Frontend unit tests are tested using `vitest` which can be executed using the command:
	- `npm run test`

### 2.2 Integration Testing

#### **2.2.1 Objective**
  - Integration tests are used to verify interactions between components and with services and resources such as between the table that stores the events and the API events handler. 
  - These files using the build constraint `//go:build !unit` (these tests are excluded when `-tags=unit` is used).
#### **2.2.2 Example**
- <img width="872" height="782" alt="Integration_events" src="https://github.com/user-attachments/assets/b1776791-cc3e-4cda-9b3b-e05c77ddaeab" />
- As we can see in the image Test functions are prefixed with the word `Test` and work with the actual TestDB instead of a mocked DB. These tests actually check if the request to get and update event definitions will work correctly and return with a successful response or fail and return an error code.

#### **2.2.3 Technology**
- Integration tests are tested using GO's built in testing feature called go test and can be run as follows:
	- Files meant only for integration testing include the build tag `//go:build !unit`. and can be run using the command `go test ./internal/`

### 2.3 End-To-End Testing
#### **Objective**
- End-to-end testing ensures that the entire system functions as intended by simulating from front to backend scenarios. This involves checking the application's behaviour during user interactions, ensuring that data is correctly passed between components.

- The objective of this testing process is to detect any issues that might arise during  the actual usage of the system and not only between the API and the database, such as functional errors and system integration problems. By verifying the application's functionality from user interfaces to backend databases, end-to-end testing allows us to verify that the system should perform correctly in when deployed and in production.

#### **Technology** 
- #### Cypress:
	- **Cypress** was our technology of choice for creating and running E2E tests.  We chose cypress due to it being a modern, all-in-one JavaScript-based framework built for testing anything that runs in a browser. Cypress tests were also integrate into our workflow such that whenever any new code was to be merged into `dev` we could verify that Cypress testing occurred on this new code and did not break anything. 
#### **Example**

<img width="845" height="446" alt="Cypress test" src="https://github.com/user-attachments/assets/7c8cb91e-e99b-4d3a-bd8c-287f7401dc53" />

<img width="886" height="406" alt="Cypress test_2" src="https://github.com/user-attachments/assets/7022be98-ebb2-475b-8b82-d1b402683948" />

- As we can see by the screenshot above this cypress test is used to test user management. It sets the `authToken` for the user, using a mock auth token and calls the employee profile endpoint. Then all of the `cy.intercept` calls are made to ensure the test runs correctly on all of the endpoints and if a user us able to create a user, update a user and delete a user.

---
## 3. Automated tests
- Tests are automated within our system through the use of GitHub actions. This Action is run every time a team member is trying to merge new code into our default `dev` branch through the user of a Pull Request.
- The `go-test.yml` workflow (triggered on `push` and `pull_request` to the `dev` branch) performs the following high-level steps:
	1. Checkout repository (`actions/checkout@v4`).
	2. Setup Go (`actions/setup-go@v5`) with `go-version: '1.24'` and caching enabled.
	3. Setup Node.js (`actions/setup-node@v4`) with `node-version: '22'` (cache enabled, uses `frontend/package-lock.json`).
	4. Build: `make build` — compiles backend (`go build`) and builds frontend (`npm install` + frontend build). This ensures build-time errors are caught before running tests.
	5. GO Integration Tests: `make test` — expands to:
		- `go test ./internal/... -cover -covermode=atomic -coverprofile=coverage.out -v`
	6. Go Unit Tests: `make utest` — expands to:
		- `go test -v -tags=unit ./internal/... -covermode=atomic -coverprofile=coverage.out`
		- Running with `-tags=unit` includes only files that declare `//go:build unit` and excludes `//go:build !unit` files (so you get the unit test suite only).
	7. Test frontend with Vitest: `make ftest` — runs frontend tests.
	8. Golangci-lint: `golangci/golangci-lint-action@v8.0.0` runs the configured Go linters (CI only, flags `only-new-issues: true`).
	9. Lint frontend with ESLint: `make flint`.
	10. Upload coverage to Codecov: `codecov/codecov-action@v4` (uploads `coverage.out` by default).

## 4. Quality Requirement Tests

### Performance testing:
- For the performance testing of our system we have chosen to use `Jmeter` to simulate different loads on our system to test if concurrent usage from multiple users causes any major failures or slow speeds. `Jmeter` allows us to efficiently look at stress testing, and is a great performance measurement for our API.
#### Thread Groups:
- This is the main feature of JMeter's performance testing setup. A thread group represents a number of users (or threads) that are going to simulate requests to the application.
	- In our current setup, we use 50 threads, simulating 50 users interacting with the application concurrently.
	- The ramp-up period is set to 1 minute , meaning the 50 users will start their requests within a 1 minute interval.    
	- The Loop count is set to 5, meaning that each user will try and complete all of their tasks (call of the endpoints) 5 times.

#### Endpoints/Services being called within the system during the Jmeter testing:
- POST login
	- Logging in first to get a authToken
- Rules Metadata
- Health

#### GET requests:
- List Employment History
- List Employee Competencies
- GET Profile
- Get My Permissions
- Get Job Requirements
- Get Event Schedules
- Get Event Definitions
- Get Employee Visualization Data
- Get Employee Competencies
- Get All Users
- Get All Roles
- Get All Job Positions
- Get All Competency Types
- Get All Competencies
- Get Admin Compliance Data
#### POST requests:
- Create an Event Defintion
- Create (Schedule) a New Event
- Create a Competency
- Create a Competency Type
- Create a Role
- Create a Job Position

### Jmeter Report of our system:

#### Failed vs. Passed Responses:

<img width="811" height="305" alt="Jmeter pie chart" src="https://github.com/user-attachments/assets/5a819017-8d4a-4903-aa92-7d31953f8dbd" />

- The reason for the failed requests is due to error handling. The API ensures that duplicate instances of a Competency, Competency Type, Role and Job Position cannot be created, which occurs when threads create a New type of each these at the same millisecond.

#### Statistics:

<img width="1614" height="568" alt="Jmeter stats" src="https://github.com/user-attachments/assets/b0d821ab-db9b-4c3e-9b77-395e4985e983" />

- The statistics show us exactly how many times each endpoint was called and its success vs. failure rate.

#### Response Times Over Time:

<img width="1636" height="584" alt="Jmeter response times" src="https://github.com/user-attachments/assets/3b55a682-7761-418b-9606-9f86a5fdfb39" />

- The graph above indicates how long each endpoint takes to responds to a request over the entire testing suites time period. we can see that the Login endpoint takes the longest due to the extraction of an auth token for a user to get send in all subsequent requests.

#### Response Time Overview:

<img width="1634" height="539" alt="Jmeter Response Time overview" src="https://github.com/user-attachments/assets/12477934-5fba-4cc5-a7ac-048c4153a4a1" />

- As we can see for all the successful requests our API is able to respond within a time of less than or equal to 500ms, which achieves our quality requirement of performance as well as scalability. 

### Overview:
- The Jmeter Performance tests allowed us to see that our API is able to handle intensive loads of multiple users interacting with the system at the same time. Meaning that even with numerous concurrent requests to the same endpoints our system is still able to respond in a timely manner. Looking at the response times graph we can see that the time it takes for the application to respond does increase, but very marginally, meaning that the system is highly scalable allowing for and more users to use it efficiently.


### Security Testing:
#### ZAP Scan

We opted to use ZAP for our security Non Functional testing, due to it being a free, open-source, and actively maintained dynamic application security testing (DAST) tool.
<img width="1100" height="406" alt="Screenshot from 2025-09-28 13-38-32" src="https://github.com/user-attachments/assets/e69175ff-16b7-49c2-9dd3-a9134c767759" />

#### Scan on our deployed system:
- After running a scan on our deployed version of the system, 9 security alerts across various severity levels were identified.

<img width="400" height="250" alt="Screenshot from 2025-09-28 13-47-05" src="https://github.com/user-attachments/assets/02da7f63-4ba0-40be-8533-32f9dc4828eb" />

#### High Priority Issues:

- The highest priority issue identified on our system was the lack of our Content Security Policy (CSP). Meaning that we have No protection against XSS and data injection attacks.
<img width="1913" height="543" alt="Screenshot from 2025-09-28 13-43-57" src="https://github.com/user-attachments/assets/98fde011-bb6d-4560-ad1c-a789b63d7d1f" />

#### Missing Strict Transport Security
- Allows potential man-in-the-middle attacks on HTTPS connections
<img width="1919" height="556" alt="Screenshot from 2025-09-28 13-44-06" src="https://github.com/user-attachments/assets/88d7cfcf-67ad-4241-a27b-8aaa3fb7a8f3" />

#### Server Information Disclosure
- The Web server reveals version information that could aid attackers
<img width="1919" height="556" alt="Screenshot from 2025-09-28 13-44-06" src="https://github.com/user-attachments/assets/80470c0c-da06-4dde-84fe-b5f555c0c67a" />

#### Missing X-Content-Type-Options Header
 - This could Enable MIME-sniffing vulnerabilities in older browsers.
<img width="1919" height="570" alt="Screenshot from 2025-09-28 13-44-26" src="https://github.com/user-attachments/assets/13f30b26-e1d1-40b9-97cc-ea5e4989bd91" />

### Medium Priority Issues:

#### Timestamp Disclosure
 - Unix timestamp exposed (1473231341 = Sept 7, 2016)
<img width="1919" height="579" alt="Screenshot from 2025-09-28 13-44-19" src="https://github.com/user-attachments/assets/de412243-05bd-407c-8c6d-7cda8ef4e9a0" />


#### Information Disclosure via Comments
 - After running another analysis no comments expose any sensitive information.
<img width="1914" height="590" alt="Screenshot from 2025-09-28 13-44-36" src="https://github.com/user-attachments/assets/c1eca505-de01-44f2-a451-f43a638e573a" />

#### Cache Control Issues
 - No sensitive data was retrieved from cache when the analysis was run.
<img width="1919" height="573" alt="Screenshot from 2025-09-28 13-44-53" src="https://github.com/user-attachments/assets/85668751-4549-4ec9-b8bb-b7e45baae70d" />

#### Risk Assessment

The web application currently demonstrates a medium risk posture. While no active exploitation was observed, the absence of essential security headers and the presence of information disclosure issues represent exploitable weaknesses. We have contacted our server admin to make changes to fix those vulnerabilities since.

#### NMAP Scan:
Our HTTPS service shows an excellent security configuration:
<img width="1066" height="136" alt="image" src="https://github.com/user-attachments/assets/2e65f52f-6f92-4378-a337-e27a3340e872" />
#### Security headers that are present:
- All major security headers present: HSTS, X-Frame-Options (DENY), X-Content-Type-Options (nosniff), X-XSS-Protection.
- Proper SSL certificate with valid dates (expires Dec 2, 2025.)
- Modern nginx server (1.18.0) with good configuration.

### Further Issue: 
- HTTP (Port 80):
	- Our HTTP service (Kestrel/.NET Core) has some security gaps:

- The nmap scan shows the same vulnerably that was found by ZAP and will be fixed by our server admin at Discon
<img width="902" height="206" alt="image" src="https://github.com/user-attachments/assets/18c3dd7e-9374-4200-8c4c-6eb7b2d414f4" />

### Library Comments;
- Comments were found from libraries we use. However, none of these comments exploited any sensitive information:
<img width="783" height="534" alt="image" src="https://github.com/user-attachments/assets/5e9f6f6f-8a15-44f1-b73d-81143fcb3406" />

### Potentially vulnerability to DDOS attacks
<img width="774" height="239" alt="image" src="https://github.com/user-attachments/assets/a6ed326c-2388-48f2-af40-eed2528ed67b" />

### Manual login, cookie and header checks
- Checking source for secret reveals no sensitive data.
<img width="1207" height="720" alt="image" src="https://github.com/user-attachments/assets/ece65bc8-ddbf-4494-93c2-a8b5eb1919c4" />

### Local Storage storing of the authToken
- Our authToken is stored in localStorage, however we have account for this vulnerability by refreshing sessions regularly.
<img width="1305" height="148" alt="Screenshot from 2025-09-28 14-51-42" src="https://github.com/user-attachments/assets/82bdb252-4766-41d8-b75c-66bcae8207a0" />

### HTTP header manual checks:
- Manually checking http headers reveal the following - keep in mind these have been fixed:
	- Missing Content Security Policy (CSP) - No content-security-policy header, which is a major modern security control
	- Server header reveals technology stack - nginx/1.18.0 (Ubuntu) gives attackers information about your server software and OS version
	- No Referrer Policy - Missing referrer-policy header to control referrer information leakage

<img width="570" height="346" alt="image" src="https://github.com/user-attachments/assets/9e2bb9a7-645e-4091-af08-6f957107866f" />

