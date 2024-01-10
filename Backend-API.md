All Endpoints that require authentication when requested by an unauthenticated user

* Request: `GET` or `POST` to any URI other than `/api/login` or `/api/signup` from unauthenticated user
* Error Response: Require authentication
  * Status Code: `401`
  * Headers:
    * Content-Type: `application/json`
  * Body:
    ```
    {
        "errors": ["Authentication required!"]
    }
    ```

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:
    ```
    {
      "message": "Authentication required!"
    }
    ```