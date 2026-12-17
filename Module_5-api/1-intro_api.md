
# 5. API DEVELOPMENT AND REST API

## Learning Objective

Understand how frontend and backend applications communicate through APIs. Learn REST API principles, HTTP methods, JSON, API endpoints and how to build, test and connect REST APIs using Python and FastAPI.

---

## 5.2 Understanding APIs

### 5.2.1 What is an API?

API stands for Application Programming Interface.

An API allows two or more software applications to communicate and exchange data.

**Example:**

When a customer submits a contact form on a website:

1. JavaScript collects the form information.
2. The frontend sends an HTTP request to the backend API.
3. Python processes the request.
4. The backend stores the information in a database.
5. The API returns a response to the frontend.

### 5.2.2 What is a REST API?

REST stands for Representational State Transfer.

A REST API is an API designed around resources and HTTP methods. It allows frontend applications and other clients to communicate with backend services using standard HTTP requests.

**Key Concepts:**

- **Client:** Sends requests to the API.
- **Server:** Processes requests and returns responses.
- **Resource:** Data managed by the API, such as customers or products.
- **Endpoint:** URL used to access a resource.
- **JSON:** Data format commonly used for communication.
- **Statelessness:** Each request contains the information needed to process it.

### 5.2.3 HTTP Methods

Understand the main HTTP methods used in REST API development.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | Get all customers |
| POST | Create a resource | Add a customer |
| PUT | Replace a resource | Update customer details |
| PATCH | Partially update a resource | Update customer email |
| DELETE | Delete a resource | Remove a customer |

Example endpoints:

```text
GET     /api/customers
GET     /api/customers/1
POST    /api/customers
PUT     /api/customers/1
PATCH   /api/customers/1
DELETE  /api/customers/1
```

### 5.2.4 HTTP Status Codes

Status codes indicate the result of an API request.

| Code | Meaning |
|---|---|
| 200 | Request successful |
| 201 | Resource created |
| 204 | Successful request with no response body |
| 400 | Bad request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Resource not found |
| 422 | Validation error |
| 500 | Internal server error |

### 5.2.5 Understanding JSON

JSON stands for JavaScript Object Notation.

It is a lightweight format used to exchange information between frontend and backend applications.

Example:

```json
{
    "name": "John",
    "email": "john@example.com",
    "company": "VerveAI"
}
```

Understand:
- JSON objects and arrays.
- Key-value pairs.
- Strings and numbers.
- Boolean values.
- Null values.
- Nested JSON structures.

### 5.2.6 API Requests and Responses

An HTTP request contains:

- Method.
- URL.
- Headers.
- Query parameters.
- Request body (when applicable).

An HTTP response contains:

- Status code.
- Response headers.
- Response body.

Learn how to send requests and inspect responses using Postman and browser developer tools.

---

## 5.3 Building REST APIs Using Python and FastAPI

### 5.3.1 What is FastAPI?

FastAPI is a Python framework used to develop web APIs and backend applications.

It provides:
- REST API development.
- Automatic request validation.
- JSON responses.
- API documentation.
- Asynchronous programming support.
- Integration with databases.

### 5.3.2 Setting Up the Project

Create a project directory:

```bash
mkdir verveai_api
cd verveai_api
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

Install FastAPI:

```bash
pip install "fastapi[standard]"
```

### 5.3.3 Create Your First API

Create a file named `main.py`.

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def home():
    return {
        "message": "Welcome to VerveAI API!"
    }
```

Run the development server:

```bash
fastapi dev main.py
```

Open:

```text
http://127.0.0.1:8000
```

The API should return:

```json
{
    "message": "Welcome to VerveAI API!"
}
```

**Understand:**

- `FastAPI()` creates the application.
- `@app.get()` defines a GET endpoint.
- `home()` handles the request.
- `return` sends a JSON response.

### 5.3.4 Understanding API Endpoints

An endpoint is a URL through which clients access backend resources.

Example:

```python
@app.get("/about")
def about():
    return {
        "company": "VerveAI",
        "industry": "Technology"
    }
```

Common endpoint structures:

```text
GET /api/customers
GET /api/customers/1
POST /api/customers
PUT /api/customers/1
DELETE /api/customers/1
```

Learn:
- Creating routes.
- Using path parameters.
- Using query parameters.
- Returning JSON.
- Organising API endpoints.

### 5.3.5 Creating a REST API Using CRUD Operations

CRUD stands for:

- **Create:** Add new information.
- **Read:** Retrieve existing information.
- **Update:** Modify information.
- **Delete:** Remove information.

Build a simple customer management REST API.

Create `main.py`:

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

# Temporary data storage
customers = []
next_id = 1


class Customer(BaseModel):
    name: str
    email: str
    company: str


# CREATE - Add a customer
@app.post("/api/customers", status_code=201)
def create_customer(customer: Customer):
    global next_id

    new_customer = {
        "id": next_id,
        **customer.model_dump()
    }

    customers.append(new_customer)
    next_id += 1

    return new_customer


# READ - Get all customers
@app.get("/api/customers")
def get_customers():
    return customers


# READ - Get one customer
@app.get("/api/customers/{customer_id}")
def get_customer(customer_id: int):

    for customer in customers:
        if customer["id"] == customer_id:
            return customer

    raise HTTPException(
        status_code=404,
        detail="Customer not found"
    )


# UPDATE - Update a customer
@app.put("/api/customers/{customer_id}")
def update_customer(customer_id: int, updated_data: Customer):

    for customer in customers:
        if customer["id"] == customer_id:
            customer.update(updated_data.model_dump())
            return customer

    raise HTTPException(
        status_code=404,
        detail="Customer not found"
    )


# DELETE - Remove a customer
@app.delete("/api/customers/{customer_id}")
def delete_customer(customer_id: int):

    for index, customer in enumerate(customers):
        if customer["id"] == customer_id:
            customers.pop(index)

            return {
                "message": "Customer deleted successfully"
            }

    raise HTTPException(
        status_code=404,
        detail="Customer not found"
    )
```

**Important:** This example uses temporary in-memory storage. Data will be lost when the server restarts. A real application should use a database such as SQLite or PostgreSQL.

### 5.3.6 Understanding Pydantic

Pydantic is used by FastAPI to validate and manage incoming data.

Example:

```python
from pydantic import BaseModel, EmailStr


class Customer(BaseModel):
    name: str
    email: EmailStr
    company: str
```

Understand:
- Creating data models.
- Validating input.
- Defining required fields.
- Defining optional fields.
- Using appropriate data types.
- Handling validation errors.

For `EmailStr`, install the email validation dependency:

```bash
pip install email-validator
```

### 5.3.7 Testing REST APIs

FastAPI automatically generates API documentation.

Run:

```bash
fastapi dev main.py
```

Open Swagger UI:

```text
http://127.0.0.1:8000/docs
```

Use Swagger UI to:
- Test GET requests.
- Submit POST requests.
- Update records using PUT.
- Delete records using DELETE.
- Inspect JSON responses.
- Check HTTP status codes.

Also learn to test APIs using Postman.

### 5.3.8 Connecting REST APIs with JavaScript

Frontend applications communicate with backend APIs using JavaScript Fetch API.

Example:

```javascript
async function getCustomers() {

    try {
        const response = await fetch(
            "http://127.0.0.1:8000/api/customers"
        );

        if (!response.ok) {
            throw new Error("Unable to retrieve customers");
        }

        const customers = await response.json();

        console.log(customers);

    } catch (error) {
        console.error(error);
    }
}

getCustomers();
```

Understand:
- Fetch API.
- HTTP requests.
- Async and await.
- JSON parsing.
- Error handling.
- Frontend and backend integration.
- CORS configuration.

---

## 5.4 REST API Development Best Practices

Learn and apply the following practices:

1. Use meaningful endpoint names.
2. Follow REST conventions.
3. Use appropriate HTTP methods.
4. Return correct HTTP status codes.
5. Validate incoming data.
6. Handle errors using appropriate responses.
7. Separate API routes, business logic and database operations.
8. Keep sensitive information in environment variables.
9. Implement authentication and authorisation where required.
10. Document API endpoints.
11. Use a database for persistent storage.
12. Test endpoints before deployment.

### Recommended Project Structure

```text
verveai_api/
│
├── app/
│   ├── main.py
│   ├── models.py
│   ├── schemas.py
│   ├── database.py
│   │
│   ├── routes/
│   │   └── customers.py
│   │
│   └── services/
│       └── customer_service.py
│
├── tests/
│   └── test_customers.py
│
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

---

## 5.5 Practical Internship Assignment

### Project: VerveAI Customer Enquiry REST API

**Objective:**

Develop a REST API that receives and manages customer enquiries submitted through the VerveAI website.

### Requirements

Build the following endpoints:

| Method | Endpoint | Function |
|---|---|---|
| POST | `/api/enquiries` | Create an enquiry |
| GET | `/api/enquiries` | Retrieve all enquiries |
| GET | `/api/enquiries/{id}` | Retrieve one enquiry |
| PUT | `/api/enquiries/{id}` | Update an enquiry |
| DELETE | `/api/enquiries/{id}` | Delete an enquiry |

Each enquiry should contain:

- Customer name.
- Email address.
- Company name.
- Service required.
- Message.
- Enquiry status.

### Expected Deliverables

- Functional REST API.
- Python FastAPI backend.
- Validated request data.
- Database integration.
- CRUD operations.
- Proper error handling.
- API documentation.
- Postman test collection.
- GitHub repository.
- README documentation.

---

## 5.6 Recommended Learning Resources

| Subject | Resource |
|---|---|
| HTTP and API fundamentals | https://developer.mozilla.org/en-US/docs/Web/HTTP |
| REST API concepts | https://restfulapi.net/ |
| FastAPI | https://fastapi.tiangolo.com/tutorial/ |
| Pydantic | https://docs.pydantic.dev/ |
| Postman | https://learning.postman.com/ |
| JavaScript Fetch API | https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API |


