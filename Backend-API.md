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
### SUCCESS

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
* Response:
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```
    {
        "user": 1            
    }
    ```


## Sign Up
### FAILURE

* Request: 
  * Method: `POST`
  * URI: `/api/signup`
  * Body:
    ```
    {
        "username": "burninglog",
        "profileImageUrl": "https://images.com/image-2"
    }
    ```
* Response (existing username):
  * Status Code: 409
  * Headers:
    * Content-Type: application/json
  * Body:
    ```
    {
        "errors": { "username": "Username already exists!" }            
    }
    ```
* Response (username too long):
  * Status Code: 409
  * Headers:
    * Content-Type: application/json
  * Body:
    ```
    {
        "errors": { "username": "Username cannot be more than 50 characters!" }            
    }
    ```

## Log In
### SUCCESS

* Request: 
  * Method: `POST`
  * URI: `/api/login`
  * Body:
    ```
    {
        "username": "burninglog"
    }
    ```
* Response:
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```
    {
        "user": 1            
    }
    ```


## Log In
### FAILURE

* Request: 
  * Method: `POST`
  * URI: `/api/login`
  * Body:
    ```
    {
        "username": "notarealuser"
    }
    ```
* Response:
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```
    {
        "errors": { "authentication": "Username does not exist!" }            
    }
    ```
