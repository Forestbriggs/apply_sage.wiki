## Auth

### Login
Logs in a current user with valid credentials and returns the current user's information
- Require Auth: false
- Request
  - Method: POST
  - Endpoint: `/api/auth/login`
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "credential": "john.smith@gmail.com",
        "password": "secret password"
      }
    ```
  - Successful Response
    - Status Code: 200
    - Headers:
      - Content-Type: application/json
    - Body:
      ```json
        {
          "user": {
            "id": 1,
            "username": "JohnSmith",
            "email": "john.smith@gmail.com",
          }
        }
      ```
  - Error Response: Invalid Credentials
    - Status Code: 401
    - Headers:
      - Content-Type: application/json
    - Body:
    ```json
      {
        "message": "Invalid Credentials"
      }
    ```

  - Error Response: Body Validation Errors
    - Status Code: 400
    - Headers:
      - Content-Type: application/json
    - Body:
    ```json
      {
        "message": "Bad Request",
        "errors": {
          "credential": "Email or username is required",
          "password": "Password is required"
        }
      }
    ```

### Signup
Creates a new user, logs them in as the current user, and returns the current user's information
- Require Auth: false
- Request
  - Method: POST
  - Endpoint: `/api/auth/signup`
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "username": "JohnSmith",
        "email": "john.smith@gmail.com",
        "password": "secret password"
      }
    ```
  - Successful Response
    - Status Code: 200
    - Headers:
      - Content-Type: application/json
    - Body:
      ```json
        {
          "user": {
            "id": 1,
            "username": "JohnSmith",
            "email": "john.smith@gmail.com",
          }
        }
      ```
  - Error Response: User already exists with the specified email
    - Status Code: 500
    - Headers:
      - Content-Type: application/json
    - Body:
    ```json
      {
        "message": "User already exists",
        "errors": {
          "email": "User with that email already exists"
        }
      }
    ```

  - Error Response: User already exists with the specified username
    - Status Code: 500
    - Headers:
      - Content-Type: application/json
    - Body:
    ```json
      {
        "message": "User already exists",
        "errors": {
          "email": "User with that username already exists"
        }
      }
    ```

  - Error Response: Body Validation Errors
    - Status Code: 400
    - Headers:
      - Content-Type: application/json
    - Body:
    ```json
      {
        "message": "Bad Request",
        "errors": {
          "email": "Invalid Email",
          "username": "Username is required"
        }
      }
    ```

## Companies

### Get all User's Companies

### Get Company details by id

### Create a Company

### Edit a Company

### Delete a Company

## Job Applications

### Get all User's Job Applications

### Get Job Application details by id

### Create a Job Application

### Edit a Job Application

### Delete a Job Application