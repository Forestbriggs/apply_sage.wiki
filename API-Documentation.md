## Auth
### Get the Current User
returns the information about the current user that is logged in
- Require authentication: false
- Request
  - Method: GET
  - URL: `/api/session`
  - Body: none
- Successful Response when there is a logged in user
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "user": {
      "id": 1,
      "username": "JohnSmith",
      "email": "john.smith@gmail.com"
    }
  }
  ```


### Signup
- Request
  - method: POST
  - endpoint: `/api/auth/signup`
  - body: `True`

### Login
- Request
  - method: POST
  - endpoint: `/api/auth/login`
  - method: `POST`
  - body: `True`

### Logout
- Request
  - method: GET
  - endpoint: `/api/auth/logout`
  - body: none