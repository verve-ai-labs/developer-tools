
# Assessment 05 – API Development and REST API

## Objective

Build a Customer Enquiry Management REST API using FastAPI to perform CRUD operations.

## 1. Assessment Requirements

Create the following API endpoints:

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/enquiries/create` | Create an enquiry |
| GET | `/api/enquiries/all` | Retrieve all enquiries |
| GET | `/api/enquiries/retrieve/{id}` | Retrieve an enquiry |
| PUT | `/api/enquiries/update/{id}` | Update an enquiry |
| DELETE | `/api/enquiries/delete/{id}` | Delete an enquiry |

## 2. Enquiry Data Structure

Each enquiry must contain:

| Field | Type | Validation |
|---|---|---|
| id | Integer | Unique identifier , minimum 6 characters|
| name | String | Required, minimum 3 characters |
| email | Email | Valid email |
| company | String | Required |
| service | String | Required |
| message | String | Minimum 10 characters |
| status | String | Default: pending |

## 3. Functional Requirements

1. Implement all five CRUD endpoints.
2. Use Pydantic models for input validation.
3. Generate unique IDs for enquiries.
4. Return appropriate HTTP status codes.
5. Handle missing records using HTTPException.
6. Return JSON responses.
7. Use an in-memory list or dictionary for storage.
8. Test endpoints using Swagger UI or Postman.

## 4. Sample API Request

**POST** `/api/enquiries/create`
Request Body:
```json
{
    "name": "John Smith",
    "email": "john@example.com",
    "company": "ABC Technologies",
    "service": "AI Development",
    "message": "Interested in AI automation services."
}
```

Response :
```json

{
    "id": 123456
}
```


## 5. Testing Requirements

Test the following scenarios:

- Create an enquiry with valid data.
- Submit an invalid email.
- Retrieve all enquiries.
- Retrieve an enquiry by ID.
- Retrieve a non-existing enquiry.
- Update an enquiry.
- Delete an enquiry.
- Delete a non-existing enquiry.

## 6. Expected Deliverables

Submit a GitHub repository containing:

```text
api-assessment/
│
├── main.py
├── schemas.py
├── requirements.txt
├── README.md
└── tests/
    └── test_api.py
```


## 7. Submission Instructions

- Submit the GitHub repository link.
- Include setup instructions in README.md.
- Include API testing evidence.
- Ensure the application runs successfully.


