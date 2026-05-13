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
Email: mobeso2721@imashr.com
Password: @A123qwer
```

> These credentials are used for accessing the ReqRes dashboard and generating API keys.

---

# API Authentication

ReqRes API uses `x-api-key` authentication.

## Add Header in Postman

```text
x-api-key: pub_e400e380bbb4e44dc56b21c249efe959f5a0625c24f3edd46c0777b82bcc627f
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
- Login with registered credentials — capture authToken
- GET user by userId — verify name & email match
- PUT Updated profile — verify updatedAt timestamp
- PATCH single field — verify only that field changed
- Execute bad requests using stored data — assert 4xx errors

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
GET /users/1
```

### Test Script

```javascript
const response = pm.response.json();

pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Verify email is correct", function () {
    pm.expect(response.data.email)
      .to.eql("george.bluth@reqres.in");
});

pm.test("Verify first name is correct", function () {
    pm.expect(response.data.first_name)
      .to.eql("George");
});
```

---

## Q5 | PUT Updated Profile — Verify updatedAt Timestamp

### Endpoint

```http
PUT /users/1
```

### Request Body

```json
{
    "id":1,
    "first_name": "Tamim",
    "last_name": "Bluth"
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

pm.test("Verify first_name is correct", function () {
    pm.expect(response.first_name).to.eql("Tamim");
});

pm.test("Verify last_name is correct", function () {
    pm.expect(response.last_name).to.eql("Bluth");
});
```

---

## Q6 | PATCH Single Field — Verify Only That Field Changed

### Endpoint

```http
PATCH /users/1
```

### Request Body

```json
{
     "last_name": "Rohan"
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

pm.test("Only Last Name is updated", function () {
    pm.expect(response.last_name).to.eql("Rohan");
});
```

---

## Q8 | Execute Bad Requests Using Stored Data — Assert 4xx Errors

### Negative Test Cases

| Scenario | Expected Status |
|---|---|
| Missing password | 400 |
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
