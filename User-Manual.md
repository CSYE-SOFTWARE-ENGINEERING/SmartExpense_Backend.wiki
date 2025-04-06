Backend (Spring Boot)
# 1. Clone the Repository

`git@github.com:CSYE-SOFTWARE-ENGINEERING/SmartExpense_Backend.git`

`cd SmartExpense_Backend`

# 2. Configure Database
Update your application.properties  file with your local or cloud database credentials.

# 3. Build & Run

`./mvnw spring-boot:run`

# Prerequisites
Java 21+

Maven 3.8+

MySQL or PostgreSQL

AWS CLI (if deploying)

Postman (for testing APIs)

# Configuration
Environment Variables & Properties
All necessary configuration variables are stored under the resources folder:
`src/main/resources/application.properties`

Authentication Flow (JWT-based)
Step 1: Register a User
Use Postman or Swagger to call:

POST /api/auth/register
Body:
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "securePassword123",
  "firstName": "John",
  "lastName": "Doe"
}
Step 2: Login and Get JWT Token
`POST /api/auth/login`

Body:
{
  "username": "john_doe",
  "password": "securePassword123"
}
Response:
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    ...
  }
}
Copy the token and use it in the Authorization header 
This will authorize all further requests.

All API endpoints are documented in Swagger/OpenAPI format:
[swagger documentation](https://csye-software-engineering.github.io/SmartExpense_Backend/)

Running Tests
Unit and Mockito-based tests are included for all major controllers:

./mvnw test
Key Test Files
AuthControllerTest.java

WalletControllerTest.java

TransactionControllerTest.java

CategoryControllerTest.java

BudgetControllerTest.java

# Package Structure
com.smartexpense
├── controller         # API endpoints
├── dto                # Data transfer objects
├── exception          # Global error handling
├── model              # JPA entity classes
├── repository         # Spring Data JPA repositories
├── security           # JWT filters, config
├── service            # Business logic
└── config             # App config and Swagger setup

# Deployment (AWS)

Deployment to AWS is handled via GitHub Actions with:

Pre-merge checks (tests)

Post-merge builds using Packer

EC2 or Elastic Beanstalk deployment

please refer to the .github/workflows directory for full CI/CD steps.

# Error Handling
Handled via GlobalExceptionHandler.java. Some common errors:

401 Unauthorized: Invalid or missing JWT token

404 Not Found: Invalid ID or resource

400 Bad Request: Validation issues

API Docs Controller: ApiDocController.java serves the OpenAPI YAML

JWT Utility: Found in JwtUtil.java, integrated via JwtRequestFilter.java

Roles & Permissions: Role-based access control via UserRole.java

# Entity Overview
User

id (PK)

username

email

password

firstName

lastName

role

Wallet

id (PK)

name

balance

type

user_id (FK → User)

Category

id (PK)

name

type

icon

color

user_id (FK → User)

Transaction

id (PK)

amount

description

date

type

wallet_id (FK → Wallet)

category_id (FK → Category)

Budget

id (PK)

amount

startDate

endDate

category_id (FK → Category)

user_id (FK → User)

![image](https://github.com/user-attachments/assets/5c26cbb9-0cf6-4dbf-96cf-740208f5cbe4)
