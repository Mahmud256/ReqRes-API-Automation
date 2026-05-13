# ReqRes API Automation Testing

This project contains API Automation test scenarios using Postman for the ReqRes API.

## Base URL

```text
https://reqres.in/api
```

---

# Website Login

ReqRes dashboard login:

Website: https://app.reqres.in/

## Website Credentials

```text
Email: mb@gmail.com
Password: 1236987
```

> These credentials are used for accessing the ReqRes dashboard and generating API keys.

---

# API Authentication

ReqRes API uses `x-api-key` authentication.

## Add Header in Postman

```text
x-api-key: YOUR_API_KEY
```

Generate API Key from:

https://app.reqres.in/api-keys

---

# API Demo Login Credential

ReqRes supports predefined demo credentials for API login testing.

## API Login Request Body

```json
{
  "email": "eve.holt@reqres.in",
  "password": "cityslicka"
}
```

---

# Project Objective

The main goal of this project is to perform:

- API Authentication Testing
- CRUD API Testing
- Response Validation
- Status Code Validation
- Negative Testing
- Token Handling
- API Chaining using Stored Data

---

# Tools & Technologies

- Postman
- ReqRes API
- JavaScript
- Postman Environment Variables

---

# Collection Name

```text
ReqRes API Automation
```

---

# Test Scenarios

## Q3 | Login with Registered Credentials — Capture authToken

### Endpoint

```http
POST /login
```

### Validation

- Verify status code is 200
- Capture auth token
- Store token in environment variable

### Test Script

```javascript
const response = pm.response.json();

pm.environment.set("authToken", response.token);

pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Token captured successfully", function () {
    pm.expect(response.token).to.not.be.null;
});
```

---

## Q4 | GET User by userId — Verify Name & Email Match

### Endpoint

```http
GET /users/2
```

### Test Script

```javascript
const response = pm.response.json();

pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Verify email is correct", function () {
    pm.expect(response.data.email)
      .to.eql("janet.weaver@reqres.in");
});

pm.test("Verify first name is correct", function () {
    pm.expect(response.data.first_name)
      .to.eql("Janet");
});
```

---

## Q5 | PUT Updated Profile — Verify updatedAt Timestamp

### Endpoint

```http
PUT /users/2
```

### Request Body

```json
{
  "name": "Tamim",
  "job": "QA Engineer"
}
```

### Test Script

```javascript
const response = pm.response.json();

pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("updatedAt exists", function () {
    pm.expect(response.updatedAt).to.exist;
});
```

---

## Q6 | PATCH Single Field — Verify Only That Field Changed

### Endpoint

```http
PATCH /users/2
```

### Request Body

```json
{
  "job": "Senior QA"
}
```

### Test Script

```javascript
const response = pm.response.json();

pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Verify job updated", function () {
    pm.expect(response.job)
      .to.eql("Senior QA");
});
```

---

## Q8 | Execute Bad Requests Using Stored Data — Assert 4xx Errors

### Negative Test Cases

| Scenario | Expected Status |
|---|---|
| Missing password | 400 |
| Invalid token | 401 |
| Invalid user ID | 404 |

---

# Environment Variables

| Variable | Description |
|---|---|
| authToken | Stores login token |

---

# How to Run

1. Open Postman
2. Import Collection
3. Add API Key in Headers
4. Execute requests individually or using Collection Runner

---

# Expected Outcome

- Successful API authentication
- Proper response validation
- Correct status code verification
- Successful token handling
- Proper negative testing validation

---

# Author

Mahmudul Hasan Sarkar