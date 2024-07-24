## Auth
### Signup
- endpoint: `/api/auth/signup`
- method: `POST`
- body: `True`

### Login
- endpoint: `/api/auth/login`
- method: `POST`
- body: `True`

### Logout
- endpoint: `/api/auth/logout`
- method: `GET`
- body: `False`

### Get the Current User
returns the information about the current user that is logged in
- Require authentication: false
- Request
  - Method: GET
  - URL: /api/session
  - Body: none

## 