## Auth

### Login
Logs in a current user with valid credentials and returns the current user's information
- Require Authentication: false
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
- Require Authentication: false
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
Returns all Companies created by User.
- Require Authentication: true
- Request
  - Method: GET
  - URL: `/api/companies`
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "Companies": [
          {
            "id": 1,
            "user_id": 1,
            "user": {
              "id": 1,
              "email": john.smith@gmail.com,
              "username": JohnSmith
            },
            "name": "Company Name",
            "website": "Company website URL",
            "created_at": "11-19-2024 12:40:36",
            "updated_at": "11-30-2024 16:20:28",
          }
        ]
      }
    ```

### Get Company details by id
Returns the details of a company specifed by its id
- Require Authentication: true
- Request
  - Method: GET
  - URL: `/api/companies/<int:company_id>`
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "id": 1,
        "user_id": 1,
        "user": {
          "id": 1,
          "email": john.smith@gmail.com,
          "username": JohnSmith
        },
        "name": "Company Name",
        "website": "Company website URL",
        "created_at": "11-19-2024 12:40:36",
        "updated_at": "11-30-2024 16:20:28",
      }
    ```
- Error response: Couldn't find a Company with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "message": "Company couldn't be found",
      }
    ```
           

### Create a Company
Creates and returns a new company
- Require Authentication: true
- Request
  - Method: POST
  - URL: `/api/companies`
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "name": "Company Name",
        "website": "Company website URL",
      }
    ```
- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "id": 1,
        "user_id": 1,
        "user": {
          "id": 1,
          "email": john.smith@gmail.com,
          "username": JohnSmith
        },
        "name": "Company Name",
        "website": "Company website URL",
        "created_at": "11-28-2024 11:30:27",
        "updated_at": "11-28-2024 11:30:27",
      }
    ```
  - Error Response: Body validation errors
    - Status Code: 400
    - Headers:
      - Content-Type: application/json
    - Body:
      ```json
        {
          "message": "Bad Request",
          "errors": {
            "name": "Name must be 100 characters or less",
            "website": "Website must be a valid URL"
          }
        }
      ```

### Edit a Company
Updates and returns an existing Company
- Require Authentication: True
- Require proper authorization: Company must belong to current user
- Request
  - Method: PUT
  - URL: `/api/companies/<int:company_id>`
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "name": "Company Name",
        "website": "Company website URL",
      }
    ```  
  - Successful Response
    - Status Code: 200
    - Headers:
      - Content-Type: application/json
    - Body:
  - Body:
    ```json
      {
        "id": 1,
        "user_id": 1,
        "user": {
          "id": 1,
          "email": john.smith@gmail.com,
          "username": JohnSmith
        },
        "name": "Company Name",
        "website": "Company website URL",
        "created_at": "11-28-2024 11:30:27",
        "updated_at": "11-30-2024 12:40:17",
      }
    ```
  - Error Response: Body validation error
    - Status Code: 400
    - Headers:
      - Content-Type: application/json
    - Body:
      ```json
        {
          "message": "Bad Request",
          "errors": {
            "name": "Name must be 100 characters or less",
            "website": "Website must be a valid URL"
          }
        }
      ```
 - Error Response: Couldn't find a Company with the specified id
   - Status Code: 404
   - Headers:
     - Content-Type: application/json
   - Body:
     ```json
       {
         "message": "Company couldn't be found"
       }
     ``` 

### Delete a Company
Deletes an existing Company
- Require Authentication: true
- Require proper authorization: Company must belong to the current user
- Request
  - Method: DELETE
  - URL: `/api/companies/<int:company_id>`
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "message": "Successfully deleted"
      }
    ```
- Error Response: Couldn't find a Company with specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "message": "Company couldn't be found"
      }
    ```

## Job Applications

### Get all User's Job Applications
Returns all Job Applications created by user.
- Require Authentication: true
- Request
  - Method: GET
  - URL: `/api/applications`
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "JobApplications": [
          {
            "id": 1,
            "user_id": 1,
            "company_id": 1,
            "category_id": 1,
            "status_id": 1,
            "title": "Job title",
            "location": "Job location",
            "salary_min": 80000,
            "salary_max": 100000,
            "resume": "resume URL",
            "cover_letter": "cover letter URL",
            "applied_date": "11-19-2024",
            "interview_date": "11-30-2024",
            "created_at": "11-19-2024 12:40:36",
            "updated_at": "11-30-2024 16:20:28",
          }
        ]
      }
    ```
### Get Job Application details by id
Returns the details of a Job Application by its id.
- Require Authentication: true
- Request
  - Method: GET
  - URL: `/api/applications/<int:application_id>`
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
     ```json
       {
         "id": 1,
         "user_id": 1,
         "company_id": 1,
         "category_id": 1,
         "status_id": 1,
         "title": "Job Title",
         "location": "Job location",
         "salary_min": 80000,
         "salary_max": 100000,
         "resume": "resume URL",
         "cover_letter": "cover letter URL",
         "applied_date": "11-19-2024",
         "interview_date": "11-30-2024",
         "created_at": "11-19-2024 12:40:36",
         "updated_at": "11-30-2024 16:20:28",
       }
    ```
- Error Response: Couldn't find a Job Application with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "message": "Job application couldn't be found",
      }
    ```

### Create a Job Application
Creates and returns a new Job Application
- Require Authentication: true
- Request
  - Method: POST
  - URL: `/api/applications`
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "title": "Fullstack Engineer",
        "location": "Remote",
        "salary_min": 80000,
        "salary_max": 100000,
        "resume": "resume url",
        "cover_letter": "cover letter url",
        "applied_date": "11-20-2024"
      }
    ```
- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:
     ```json
       {
         "id": 1,
         "user_id": 1,
         "company_id": 1,
         "category_id": 1,
         "status_id": 1,
         "title": "Job Title",
         "location": "Job location",
         "salary_min": 80000,
         "salary_max": 100000,
         "resume": "resume URL",
         "cover_letter": "cover letter URL",
         "applied_date": "11-19-2024",
         "interview_date": null,
         "created_at": "11-20-2024 12:40:36",
         "updated_at": "11-20-2024 12:40:36",
       }
    ``` 
- Error Response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body
    ```json
      {
        "message": "Bad Request",
        "errors": {
            "title": "Title must be 100 characters or less",
            "location": "Location must be 100 characters or less",
            "salary_min": "Salary min must be greater than 0",
            "salary_max": "Salary max must be greater than minimum salary",
            "resume": "Resume URL must be a valid URL",
            "cover_letter": "Cover letter URL must be a valid URL",
            "applied_date": "Applied date must be a valid date"
        }
      }
    ```

### Edit a Job Application
Updates and returns a new Job Application
- Require Authentication: true
- Require proper authorization: Job application must belong to the current user
- Request
  - Method: PUT
  - URL: `/api/applications/<int:application_id>`
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "title": "Fullstack Engineer",
        "location": "Remote",
        "salary_min": 80000,
        "salary_max": 100000,
        "resume": "resume url",
        "cover_letter": "cover letter url",
        "applied_date": "11-20-2024"
      }
    ```
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
     ```json
       {
         "id": 1,
         "user_id": 1,
         "company_id": 1,
         "category_id": 1,
         "status_id": 1,
         "title": "Job Title",
         "location": "Job location",
         "salary_min": 80000,
         "salary_max": 100000,
         "resume": "resume URL",
         "cover_letter": "cover letter URL",
         "applied_date": "11-19-2024",
         "interview_date": null,
         "created_at": "11-20-2024 12:40:36",
         "updated_at": "11-27-2024 14:37:18",
       }
    ``` 
- Error Response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body
    ```json
      {
        "message": "Bad Request",
        "errors": {
            "title": "Title must be 100 characters or less",
            "location": "Location must be 100 characters or less",
            "salary_min": "Salary min must be greater than 0",
            "salary_max": "Salary max must be greater than minimum salary",
            "resume": "Resume URL must be a valid URL",
            "cover_letter": "Cover letter URL must be a valid URL",
            "applied_date": "Applied date must be a valid date"
        }
      }
    ```
- Error Response: Couldn't find a Job Application with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "message": "Job application couldn't be found",
      }
    ```

### Delete a Job Application
Deletes an existing Job Application
- Require Authentication: true
- Require proper authorization: Job application must belong to the current user
- Request
  - Method: DELETE
  - URL: `/api/applications/<int:application_id>`
  - Headers:
    - Content-Type: application/json
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "message": "Successfully deleted"
      }
    ```
- Error Response: Couldn't find a Job Application with specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
      {
        "message": "Job application couldn't be found"
      }
    ```