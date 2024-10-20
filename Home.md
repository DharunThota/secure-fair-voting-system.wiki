# API Documentation

## Endpoints

### 1. User Login

#### POST `/api/v1/login`

This endpoint allows an admin user to log in and obtain a JWT token for authenticated routes.

- **Request Body**:
    ```json
    {
        "username": "admin",
        "password": "admin123"
    }
    ```

- **Response**:
    - `200 OK`:
      ```json
      {
          "token": "jwt_token_here"
      }
      ```
    - `401 Unauthorized` (Invalid credentials)
    - `404 Not Found` (User not found)

---

### 2. Create Voting Room (Protected)

#### POST `/api/v1/voting-room`

Create a new voting room. Admins must provide a valid JWT token to use this endpoint.

- **Request Body**:
    ```json
    {
        "name": "Room Name",
        "description": "Room Description"
    }
    ```

- **Response**:
    - `200 OK`:
      ```json
      {
          "status": "Created",
          "room_id": 1
      }
      ```
    - `500 Internal Server Error` (If an error occurs)

- **Authentication**: Bearer Token

---

### 3. Add Candidates (Protected)

#### POST `/api/v1/candidates`

Add candidates to a voting room. Admins must provide a valid JWT token.

- **Request Body**:
    ```json
    {
        "fname": "John",
        "lname": "Doe",
        "room_id": 1
    }
    ```

- **Response**:
    - `200 OK`:
      ```json
      {
          "status": "Candidate added",
          "candidate_id": 1
      }
      ```
    - `500 Internal Server Error` (If an error occurs)

- **Authentication**: Bearer Token

---

### 4. Add Voters (Protected)

#### POST `/api/v1/voters`

Add voters to the system. Each voter’s name is stored as a hash. Admins must provide a valid JWT token.

- **Request Body**:
    ```json
    {
        "fname": "Jane",
        "lname": "Smith"
    }
    ```

- **Response**:
    - `200 OK`:
      ```json
      {
          "status": "Voter added",
          "voter_id": 1
      }
      ```
    - `500 Internal Server Error` (If an error occurs)

- **Authentication**: Bearer Token

---

### 5. Cast Vote

#### POST `/api/v1/voting-room/:id/vote`

Allows a voter to cast votes in a specific voting room. The voter’s credentials (first name, last name, and voter ID) are validated before the votes are cast.

- **Request Parameters**:
    - `id`: The ID of the voting room.

- **Request Body**:
    ```json
    {
        "votes": {
            "candidate_id_1": 5,
            "candidate_id_2": 5
        },
        "voter_id": 1,
        "fname": "John",
        "lname": "Doe"
    }
    ```

- **Response**:
    - `200 OK`:
      ```json
      {
          "status": "Voted"
      }
      ```
    - `400 Bad Request`: Votes must add up to 10.
    - `401 Unauthorized`: Invalid credentials.
    - `404 Not Found`: Voter not found.
    - `500 Internal Server Error`: If an error occurs.

- **Validation**:
    - Voter credentials are hashed and checked before casting votes.
    - Votes must add up to a total of 10 points.

---

### 6. Get Results

#### GET `/api/v1/voting-room/:id/results`

Retrieve the results of a voting room. The results are weighted based on a decay factor, and the winner is selected based on the highest weighted score.

- **Request Parameters**:
    - `id`: The ID of the voting room.

- **Response**:
    - `200 OK`:
      ```json
      {
          "results": {
              "candidate_id_1": "8.50",
              "candidate_id_2": "9.00"
          },
          "winner": "candidate_id_2"
      }
      ```
    - `500 Internal Server Error`: If an error occurs.

---
