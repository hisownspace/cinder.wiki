## All endpoints that require authentication when requested by an unauthenticated user

- Request: `GET` or `POST` to any URI other than `/api/login` or `/api/signup` from unauthenticated user
- Error Response: Require authentication
  - Status Code: `401`
  - Headers:
    - Content-Type: `application/json`
  - Body:
    ```
    {
        "errors": { "unauthorized": "Authentication required!" }
    }
    ```

## Sign Up

- Request:
  - Method: `POST`
  - URI: `/api/signup`
  - Body:
    ```
    {
        "username": "burninglog",
        "profileImageUrl": "https://images.com/image-1"
    }
    ```

### SUCCESS

- Response:
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "user": 1
    }
    ```

### FAILURE

- Response (existing username):
  - Status Code: 409
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "errors": { "username": "Username already exists!" }
    }
    ```
- Response (username too long):
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "errors": { "username": "Username cannot be more than 50 characters!" }
    }
    ```

## Log In

- Request:
  - Method: `POST`
  - URI: `/api/login`
  - Body:
    ```
    {
        "username": "burninglog"
    }
    ```

### SUCCESS

- Response:
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "user": 1
    }
    ```

### FAILURE

- Request:
  - Method: `POST`
  - URI: `/api/login`
  - Body:
    ```
    {
        "username": "notarealuser"
    }
    ```
- Response:
  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "errors": { "unauthorized": "Username does not exist!" }
    }
    ```

## Get All Users

- Request:
  - Method: `GET`
  - URI: `/api/users`
  - Body: None

### SUCCESS

- Response:
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "users": [
            {
                "username": "burninglog",
                "profileImageUrl": "https://images.com/image-1",
                "imageIds": [5, ...]
            },
            ...
        ]
    }
    ```

## Get A Single User

- Request:

  - Method: `GET`
  - URI: `/api/users/1`
  - Body: None

### SUCCESS

- Response:
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "user": {
            "username": "burninglog",
            "profileImageUrl": "https://images.com/image-1",
            "imageIds": [5, ...]
        }
    }
    ```

### FAILURE

- Response:
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "errors": { "user": "User does not exist!" }
    }
    ```

## Add an Image to Profile

- Request:

  - Method: `POST`
  - URI: `/api/images`
  - Body:
    ```
    {
        "userId": 1,
        "imageUrl": "https://images.com/image-3"
    }
    ```

### SUCCESS

- Response:
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "image": {
            "userId": 1,
            "profileImageUrl": "https://images.com/image-16"
        }
    }
    ```

## Get All Images

- Request:

  - Method: `GET`
  - URI: `/api/images`
  - Body: None

### SUCCESS

- Response:
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "images": [
            {
            "userId": 1,
            "profileImageUrl": "https://images.com/image-16"
            },
            ...
        ]
    }
    ```

## Get A Single Image

- Request:

  - Method: `GET`
  - URI: `/api/images/1`
  - Body: None

### SUCCESS

- Response:
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "image": {
            "userId": 1,
            "profileImageUrl": "https://images.com/image-16"
        }
    }
    ```

### FAILURE

- Request:

  - Method: `GET`
  - URI: `/api/images/111`
  - Body: None

- Response:
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "errors": { "image": "Image does not exist!" }
    }
    ```

## Delete A Single Image

- Request:

  - Method: `DELETE`
  - URI: `/api/images/1`
  - Body: None

### SUCCESS

- Response:
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "success": { "image": "Image successfully deleted!!!" }
    }
    ```

### FAILURE

- Response:
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "errors": { "image": "Image does not exist!" }
    }
    ```

## Match with a Specific User

### SUCCESS

- Request:

  - Method: `POST`
  - URI: `/api/match`
  - Body:
    ```
    {
        "selectedUserId": 1,
        "selectingUserId": 5,
    }
    ```

- Response:
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "success": { "match": "Successfully matched!" },
    }
    ```

## Get All Matches

### SUCCESS

- Request:

  - Method: `GET`
  - URI: `/api/users/<int:id>/matches`
  - Body: None

- Response:
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "matches": [5, ...] // Each element represents a user id
    }
    ```

## Unmatch With a Specific User

- Request:

  - Method: `DELETE`
  - URI: `/api/users/<int:id>/matches<int:id>`
  - Body: None

### SUCCESS

- Response:
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "success": { "match": "Successully unmatched!" }
    }
    ```

### FAILURE

- Response:
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "errors": { "match": "You are not matched with this user!" }
    }
    ```

## Send A Message To a Specific User

### SUCCESS

- Request:

  - Method: `POST`
  - URI: `/api/messages`
  - Body:
    ```
    {
        "sender_id": 1,
        "recipient_id": 5,
        "content": "You're so hot!"
    }
    ```

- Response:
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "message": {
            "id": 1,
            "sender_id": 1,
            "recipient_id": 5,
            "content": "You're so hot!",
            "created_at": "1971-01-01 00:00:00",
            "updated_at": "1971-01-01 00:00:00"
        },
    }
    ```

## Get All Messages

- Request:
  - Method: `GET`
  - URI: `/api/users/<int:id>/messages`
  - Body: None

### SUCCESS

- Response:
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "messages": [
            {
                "id": 1,
                "sender_id": 1,
                "recipient_id": 5,
                "content": "You're so hot!",
                "created_at": "1971-01-01 00:00:00",
                "updated_at": "1971-01-01 00:00:00"
            },
            ...
        ]
    }
    ```

## Get All Messages With A specific User

- Request:
  - Method: `GET`
  - URI: `/api/users/<int:id>/messages/<int:id>`
  - Body: None

### SUCCESS

- Response:
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "messages": [1, ...] // Each element represents a message id
    }
    ```

## Update a Specific Message

- Request:
  - Method: `UPDATE`
  - URI: `/api/messages/<int:id>`
  - Body:
    ```
    {
        "content": "Hey, you're on fire.",
    },
    ```

### SUCCESS

- Response:
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "success": { "message": "Message successfully updated!" }
    }
    ```

### FAILURE

- Response:
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "errors": { "message": "Message cannot be more than 500 characters!" }
    }
    ```

## Delete a Specific Message

- Request:
  - Method: `DELETE`
  - URI: `/api/messages/<int:id>`
  - Body: None

### SUCCESS

- Response:
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```
    {
        "success": { "message": "Successfully unmatched!" }
    }
    ```