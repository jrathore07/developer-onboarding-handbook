# ORB-101: Add Employee API

## Task Description

Create an API to add a new employee to the Orbit Employee Management System.

## API Requirements

- HTTP Method: POST
- Endpoint: /api/employees
- Content-Type: application/json

## Request Body

{
  "name": "Rahul Sharma",
  "email": "rahul@example.com",
  "department": "Engineering"
}

## Expected Response

HTTP Status: 201 Created

{
  "message": "Employee created successfully"
}

## Developer Notes

- Validate employee details.
- Email should be unique.
- Return appropriate HTTP status codes.
- Handle invalid input properly.