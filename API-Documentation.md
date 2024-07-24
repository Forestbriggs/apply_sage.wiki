## Auth
### Get the Current User
returns the information about the current user that is logged in
- Require authentication: false
- Request
  - Method: GET
  - URL: /api/session
  - Body: none

### Signup
- Request
  - endpoint: `/api/auth/signup`
  - method: `POST`
  - body: `True`

### Login
- Request
  - endpoint: `/api/auth/login`
  - method: `POST`
  - body: `True`

### Logout
- Request
  - endpoint: `/api/auth/logout`
  - method: `GET`
  - body: `False` 