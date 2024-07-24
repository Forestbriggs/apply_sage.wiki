## Auth
### Get the Current User
returns the information about the current user that is logged in
- Require authentication: false
- Request
  - Method: GET
  - URL: `/api/session`
  - Body: none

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