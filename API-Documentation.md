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

### Signup
- Request
  - Method: POST
  - Endpoint: `/api/auth/signup`
  - Body: `True`


### Logout
- Request
  - Method: GET
  - Endpoint: `/api/auth/logout`
  - Body: none