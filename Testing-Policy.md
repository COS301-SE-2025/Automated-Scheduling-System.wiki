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
- Objective
- Technology 
- Process
- Output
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
	- In our current setup, we use 10 threads, simulating 10 users interacting with the application concurrently.
	- The ramp-up period is set to 1 minute , meaning the 10 users will start their requests within a 1 minute interval.    
	- Test duration is set to 60 seconds, meaning the 10 concurrent users will navigate the application in their own way for 60 seconds.

#### Integration into our CI/CD workflow:
- The Jmeter performance testing has been integrated into our GitHub Action workflow, such that after a build has completed, performance testing can be performed on the latest code changes to ensure that the code is efficient and reliable for scaling as well as performance.

#### Endpoints/Services being called within the system during the testing:
- Logging in
- Return a list of the current rules within the system.
