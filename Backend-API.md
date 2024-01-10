All endpoints that require authentication when requested by an unauthenticated user

* Request: `GET` or `POST` to any URI other than `/api/login` or `/api/signup` from unauthenticated user
* Error Response: Require authentication
  * Status Code: `401`
  * Headers:
    * Content-Type: `application/json`
  * Body:
    ```
    {
        "errors": { "authentication": "Authentication required!" }
    }
    ```

## Sign Up

* Request: 
  * Method: `POST`
  * URI: `/api/signup`
  * Body:
    ```
    {
        "username": "burninglog",
        "profileImageUrl": "https://images.com/image-1"
    }
    ```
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