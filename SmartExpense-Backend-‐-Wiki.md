Welcome to the SmartExpense wiki!

<html>
<body>
<!--StartFragment--><h3 data-start="190" data-end="205" class=""></h3>

Team 4:

Chakradhar Abhinay Mocherla (002825781)

Chunhu Yu (002839165)

Chiemela Onyeoziri (002988840)

Gautham Venkata Krishna Prasad (002249901)

Duozhong Chen (002840597)

Mohith Yalavarthi (002897509)

<html>
<body>
<!--StartFragment--><h3 data-start="190" data-end="205" class="">📌 Overview</h3>
<p data-start="207" data-end="391" class="">SmartExpense is a full-stack expense tracking application. This backend repository handles the core business logic, authentication, data persistence, and API exposure for SmartExpense.</p>
<hr data-start="393" data-end="396" class="">
<h3 data-start="398" data-end="416" class="">🏗️ Tech Stack</h3>
<div class="overflow-x-auto contain-inline-size">
Layer | Technology
-- | --
Language | Java 17
Framework | Spring Boot 3.1.x
API | RESTful (Spring Web)
Security | Spring Security + JWT
Database | MySQL (via Spring Data JPA)
Testing | JUnit 5, Mockito
DevOps | GitHub Actions, Packer

</div>
<hr data-start="842" data-end="845" class="">
<h3 data-start="847" data-end="871" class="">📁 Project Structure</h3><!--EndFragment-->
</body>
</html>

SmartExpense_Backend/
├── smartexpense/              # Main application code
│   ├── controllers/           # Handles HTTP API requests
│   ├── models/                # Domain models (entities)
│   ├── repositories/          # Database access (JPA Repos)
│   ├── services/              # Business logic
│   └── SmartExpenseApplication.java  # Main entry point
├── docs/                      # Project documentation
├── .github/workflows/         # CI configuration
├── java-app.pkr.hcl           # Packer config for deployment
└── README.md                  # Project readme


🔐 Authentication
JWT-based security

Role-based access (REGULAR_USER, ADMIN)

Endpoints:

POST /api/auth/login

POST /api/auth/register

<html>
<body>
<!--StartFragment--><h3 data-start="1624" data-end="1644" class="">💰 Core Features</h3>
<div class="overflow-x-auto contain-inline-size">
Module | Description
-- | --
Wallets | CRUD for cash/bank/credit wallets
Transactions | Track income/expenses/transfers
Budgets | Define limits, monitor usage
Categories | System + user-defined categories
Notifications | Budget threshold alerting
Reports | Date/category-based summaries

</div>
<hr data-start="2031" data-end="2034" class="">
<h3 data-start="2036" data-end="2059" class="">🧪 Testing Strategy</h3>
<ul data-start="2061" data-end="2175">
<li data-start="2061" data-end="2091" class="">
<p data-start="2063" data-end="2091" class="">Unit tests (JUnit + Mockito)</p>
</li>
<li data-start="2092" data-end="2133" class="">
<p data-start="2094" data-end="2133" class="">Controller tests for each main endpoint</p>
</li>
<li data-start="2134" data-end="2175" class="">
<p data-start="2136" data-end="2175" class="">In-memory H2 DB for integration testing</p>
</li>
</ul>
<hr data-start="2177" data-end="2180" class="">
📄 API Docs
Auto-generated using SpringDoc / Swagger

Local access (when app is running):

http://localhost:8080/swagger-ui.html

✨ Future Enhancements
Multi-currency support

External API integration (e.g., Plaid)

Advanced analytics and visualization

Real-time notifications (email/SMS)