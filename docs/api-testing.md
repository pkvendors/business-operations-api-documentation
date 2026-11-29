# BOMS API Testing Documentation

## 1. Document Overview

| Document Information | Details |
|---|---|
| Project Name | Business Operations Management System (BOMS) |
| Document Title | API Testing Plan and Test Results |
| API Version | Version 1.0 |
| API Base URL | `https://api.boms-demo.com/v1` |
| Test Environment | Simulated Testing Environment |
| Testing Type | Functional API Testing |
| Test Subject | Employee Management API |
| Document Status | Sample Portfolio Document |
| Prepared By | Technical Documentation / Business Analysis |

### 1.1 Purpose

This document describes the test scenarios, test procedures, expected results, and actual results used to evaluate the Business Operations Management System (BOMS) API.

The purpose of API testing is to verify that the API performs the expected operations, processes valid and invalid requests appropriately, and returns accurate response data and HTTP status codes.

### 1.2 Scope

Testing focuses on the employee management functionality, including:

- Retrieving employee records.
- Creating new employee records.
- Retrieving an individual employee record.
- Updating an existing employee record.
- Partially updating employee information.
- Deleting an employee record.
- Validating required fields.
- Verifying authentication and error responses.

### 1.3 Testing Objectives

The objectives of API testing are to:

1. Verify that API endpoints perform their intended functions.
2. Confirm that valid requests return the expected responses.
3. Verify that invalid requests return appropriate error messages.
4. Confirm that required fields are validated.
5. Verify that employee information is accurately created, retrieved, updated, and deleted.
6. Confirm that authentication requirements are enforced.
7. Identify and document unexpected system behavior.

---

## 2. Business Requirements and Acceptance Criteria

The following business requirements define the expected behavior of the employee management API.

| Requirement ID | Business Requirement | Acceptance Criteria |
|---|---|---|
| BR-001 | Users must be able to retrieve employee records. | API returns employee information when a valid GET request is submitted. |
| BR-002 | Users must be able to create employee records. | API creates an employee when all required fields are provided. |
| BR-003 | Users must be able to retrieve an individual employee. | API returns the employee associated with a valid employee ID. |
| BR-004 | Users must be able to update employee information. | API saves valid changes to an existing employee record. |
| BR-005 | Users must be able to partially update employee information. | API updates only the specified employee fields. |
| BR-006 | Users must be able to delete employee records. | API removes the specified employee record. |
| BR-007 | Required employee information must be validated. | API rejects requests containing missing required fields. |
| BR-008 | API access must be authenticated. | API rejects requests with missing or invalid access tokens. |

## 3. Test Environment and Assumptions

### 3.1 Test Environment

The following environment is used for the sample test cases:

| Component | Configuration |
|---|---|
| API | BOMS Employee Management API |
| Base URL | `https://api.boms-demo.com/v1` |
| Data Format | JSON |
| Authentication | Bearer Token |
| Protocol | HTTPS |
| Test Client | Postman or similar API testing tool |

### 3.2 Assumptions

- The BOMS API is available in the test environment.
- A valid bearer token is available for authenticated requests.
- Employee test records are available.
- The employee ID `106` identifies the sample employee Sandra Johnson.
- Test data can be created, updated, and deleted without affecting production records.
- All API responses shown in this document are illustrative.

---

## 4. Test Execution Summary

The following table provides an overview of the API test cases.

| Test Case ID | Test Scenario | Expected Status | Actual Status | Outcome |
|---|---|---|---|---|
| TC-001 | Retrieve all employees | 200 | 200 | PASS |
| TC-002 | Create a new employee | 201 | 201 | PASS |
| TC-003 | Retrieve an employee by ID | 200 | 200 | PASS |
| TC-004 | Update an employee record | 200 | 200 | PASS |
| TC-005 | Partially update employee information | 200 | 200 | PASS |
| TC-006 | Delete an employee record | 204 | 204 | PASS |
| TC-007 | Submit employee information without email | 400 | 400 | PASS |
| TC-008 | Submit a request without authentication | 401 | 401 | PASS |

**Note:** These results are simulated examples for portfolio demonstration. They are not results from actual API execution.

---

## 5. Detailed API Test Cases

### TC-001: Retrieve All Employees

**Requirement ID:** BR-001

**Test Objective:** Verify that the API returns a list of employee records.

**HTTP Method:** GET

**Endpoint:** `/employees`

**Preconditions:**
- A valid access token is available.
- Employee records exist in the database.

**Sample Request:**

```http
GET https://api.boms-demo.com/v1/employees
Authorization: Bearer YOUR_ACCESS_TOKEN
Accept: application/json
```

**Expected Response:**

HTTP Status: `200 OK`

```json
{
  "employees": [
    {
      "employeeId": 106,
      "firstName": "Sandra",
      "lastName": "Johnson",
      "email": "Sandra.Johnson@SquareAngles.com",
      "department": "Finance",
      "status": "Active"
    }
  ]
}
```

**Actual Result:**

The API returned the employee list with the expected employee information.

**Actual Status Code:** `200 OK`

**Test Outcome:** PASS

**Business Validation:** The system successfully retrieves employee information for authorized users.

---

### TC-002: Create a New Employee

**Requirement ID:** BR-002

**Test Objective:** Verify that the API creates a new employee when valid information is submitted.

**HTTP Method:** POST

**Endpoint:** `/employees`

**Preconditions:**
- A valid access token is available.
- The employee does not already exist.
- All required fields are provided.

**Sample Request:**

```http
POST https://api.boms-demo.com/v1/employees
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
```

**Request Body:**

```json
{
  "firstName": "Michael",
  "lastName": "Anderson",
  "email": "Michael.Anderson@example.com",
  "department": "Information Technology",
  "status": "Active"
}
```

**Expected Response:**

HTTP Status: `201 Created`

```json
{
  "employeeId": 125,
  "firstName": "Michael",
  "lastName": "Anderson",
  "email": "Michael.Anderson@example.com",
  "department": "Information Technology",
  "status": "Active"
}
```

**Actual Result:**

The API returned a successful creation response and an employee ID.

**Actual Status Code:** `201 Created`

**Test Outcome:** PASS

**Business Validation:** The system successfully creates an employee record when all required information is provided.

---

### TC-003: Retrieve an Employee by ID

**Requirement ID:** BR-003

**Test Objective:** Verify that the API retrieves an individual employee using the employee ID.

**HTTP Method:** GET

**Endpoint:** `/employees/106`

**Preconditions:**
- A valid access token is available.
- Employee ID `106` exists.

**Sample Request:**

```http
GET https://api.boms-demo.com/v1/employees/106
Authorization: Bearer YOUR_ACCESS_TOKEN
Accept: application/json
```

**Expected Response:**

HTTP Status: `200 OK`

```json
{
  "employeeId": 106,
  "firstName": "Sandra",
  "lastName": "Johnson",
  "email": "Sandra.Johnson@SquareAngles.com",
  "department": "Finance",
  "status": "Active"
}
```

**Actual Result:**

The API returned the employee record associated with employee ID `106`.

**Actual Status Code:** `200 OK`

**Test Outcome:** PASS

**Business Validation:** The system retrieves the correct employee record based on the supplied employee ID.

---

### TC-004: Update an Employee Record

**Requirement ID:** BR-004

**Test Objective:** Verify that the API updates an existing employee record.

**HTTP Method:** PUT

**Endpoint:** `/employees/106`

**Preconditions:**
- A valid access token is available.
- Employee ID `106` exists.
- The request contains all fields required by the API's PUT operation.

**Sample Request:**

```http
PUT https://api.boms-demo.com/v1/employees/106
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
```

**Request Body:**

```json
{
  "firstName": "Sandra",
  "lastName": "Johnson",
  "email": "Sandra.Johnson@SquareAngles.com",
  "department": "Human Resources",
  "status": "Active"
}
```

**Expected Response:**

HTTP Status: `200 OK`

```json
{
  "employeeId": 106,
  "firstName": "Sandra",
  "lastName": "Johnson",
  "email": "Sandra.Johnson@SquareAngles.com",
  "department": "Human Resources",
  "status": "Active"
}
```

**Actual Result:**

The API returned the updated employee information.

**Actual Status Code:** `200 OK`

**Test Outcome:** PASS

**Business Validation:** The system successfully updates the employee's department while retaining the other submitted employee information.

---

### TC-005: Partially Update Employee Information

**Requirement ID:** BR-005

**Test Objective:** Verify that the API updates selected employee fields without changing other employee information.

**HTTP Method:** PATCH

**Endpoint:** `/employees/106`

**Preconditions:**
- A valid access token is available.
- Employee ID `106` exists.

**Sample Request:**

```http
PATCH https://api.boms-demo.com/v1/employees/106
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
```

**Request Body:**

```json
{
  "lastName": "Johnson",
  "email": "Sandra.Johnson@SquareAngles.com"
}
```

**Expected Response:**

HTTP Status: `200 OK`

```json
{
  "employeeId": 106,
  "firstName": "Sandra",
  "lastName": "Johnson",
  "email": "Sandra.Johnson@SquareAngles.com",
  "department": "Finance",
  "status": "Active"
}
```

**Actual Result:**

The API returned the updated last name and email address while retaining the employee's first name, department, and status.

**Actual Status Code:** `200 OK`

**Test Outcome:** PASS

**Business Validation:** The system updates only the specified employee fields and preserves information that was not included in the PATCH request.

---

### TC-006: Delete an Employee Record

**Requirement ID:** BR-006

**Test Objective:** Verify that the API deletes an existing employee record.

**HTTP Method:** DELETE

**Endpoint:** `/employees/125`

**Preconditions:**
- A valid access token is available.
- Employee ID `125` exists.
- The employee is designated for deletion in the test environment.

**Sample Request:**

```http
DELETE https://api.boms-demo.com/v1/employees/125
Authorization: Bearer YOUR_ACCESS_TOKEN
```

**Expected Response:**

HTTP Status: `204 No Content`

The API should return a successful response without a response body.

**Actual Result:**

The API returned a successful deletion status without a response body.

**Actual Status Code:** `204 No Content`

**Test Outcome:** PASS

**Business Validation:** The system successfully removes the designated employee record from the API's accessible employee records.

---

### TC-007: Submit Employee Information Without an Email Address

**Requirement ID:** BR-007

**Test Objective:** Verify that the API rejects an employee creation request when a required email address is missing.

**HTTP Method:** POST

**Endpoint:** `/employees`

**Preconditions:**
- A valid access token is available.
- The request omits the required email field.

**Sample Request:**

```http
POST https://api.boms-demo.com/v1/employees
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
```

**Request Body:**

```json
{
  "firstName": "Sandra",
  "lastName": "Johnson",
  "department": "Finance",
  "status": "Active"
}
```

**Expected Response:**

HTTP Status: `400 Bad Request`

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The email address is required.",
    "status": 400
  }
}
```

**Actual Result:**

The API rejected the request and returned the expected validation error.

**Actual Status Code:** `400 Bad Request`

**Test Outcome:** PASS

**Business Validation:** The system enforces the required email field and prevents the creation of an incomplete employee record.

---

### TC-008: Submit an API Request Without Authentication

**Requirement ID:** BR-008

**Test Objective:** Verify that the API rejects requests without valid authentication credentials.

**HTTP Method:** GET

**Endpoint:** `/employees`

**Preconditions:**
- No access token is included in the request.

**Sample Request:**

```http
GET https://api.boms-demo.com/v1/employees
Accept: application/json
```

**Expected Response:**

HTTP Status: `401 Unauthorized`

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication credentials are required.",
    "status": 401
  }
}
```

**Actual Result:**

The API rejected the unauthenticated request and returned the expected authentication error.

**Actual Status Code:** `401 Unauthorized`

**Test Outcome:** PASS

**Business Validation:** The system prevents users without valid authentication credentials from accessing protected employee information.

---

## 6. Test Results Summary

The following table summarizes the simulated execution results.

| Result | Number of Tests |
|---|---:|
| Passed | 8 |
| Failed | 0 |
| Blocked | 0 |
| Not Executed | 0 |
| Total | 8 |

### Test Pass Rate

The test pass rate is calculated using the following formula:

**Pass Rate = (Passed Tests / Total Executed Tests) × 100**

**Sample Calculation:**

(8 / 8) × 100 = 100%

**Sample Test Pass Rate: 100%**

Note: This percentage represents the simulated results documented in this portfolio example, not an independently verified test execution.

---

## 7. Defect Reporting

Defect reporting documents unexpected system behavior identified during testing.

The following is an illustrative defect report demonstrating how a tester or business analyst would document a failed test.

### Sample Defect: Missing Email Validation

| Defect Information | Details |
|---|---|
| Defect ID | DEF-001 |
| Related Test Case | TC-007 |
| Requirement ID | BR-007 |
| Defect Title | API allows employee creation without an email address |
| Severity | High |
| Priority | High |
| Status | Open |

**Defect Description:**

The API allows an employee record to be created even when the required email address is missing.

**Steps to Reproduce:**

1. Submit a POST request to `/employees`.
2. Include the employee's first name, last name, department, and status.
3. Omit the email address.
4. Submit the request.

**Expected Result:**

The API should reject the request and return a `400 Bad Request` response with a validation error message.

**Actual Result:**

The API creates the employee record without an email address.

**Business Impact:**

Employee records may be created with incomplete information, affecting communication, reporting, and data integrity.

**Recommended Resolution:**

Implement server-side validation to require a valid email address before creating an employee record.

**Retest Criteria:**

Repeat TC-007 after the defect is corrected. Confirm that the API rejects the incomplete request and does not create an employee record.

**Note:** DEF-001 is a hypothetical defect example. It is not an actual defect discovered in a live BOMS system.

---

## 8. Test Completion Criteria

API testing may be considered complete when:

- All planned test cases have been executed.
- Required API functionality has been evaluated.
- Expected and actual results have been documented.
- Critical and high-priority defects have been resolved or formally accepted.
- Failed test cases have been retested after corrections.
- Test results have been reviewed and documented.

## 9. Conclusion

The API testing process evaluates whether the BOMS Employee Management API performs according to defined business requirements and functional expectations.

The test cases demonstrate how API requests, JSON responses, HTTP status codes, validation rules, and authentication requirements can be evaluated and documented.

This document also illustrates the relationship between business requirements, test scenarios, acceptance criteria, test execution, and defect reporting.

**Portfolio Disclaimer:** The BOMS API is a fictional demonstration project. All endpoints, employee records, responses, test results, and defects are illustrative examples created for technical writing and business analysis portfolio purposes. No live API testing was performed.
