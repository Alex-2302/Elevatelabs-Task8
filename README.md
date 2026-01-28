  ## Task 8: SQL Injection Practical Exploitation

---

## Objective
The objective of this task is to identify, exploit, and analyze a SQL Injection vulnerability in a web application using automated tools. The task also focuses on understanding the impact of the vulnerability and suggesting proper mitigation techniques.

---

## Tools Used
- OWASP Juice Shop (Intentionally Vulnerable Web Application)
- SQLMap
- Burp Suite (for capturing HTTP requests)
- Web Browser

---

## Environment Details
- Application: OWASP Juice Shop (running locally)
- Access URL: http://localhost:3000
- Backend Database: SQLite
- Injection Type: UNION-based SQL Injection
- Vulnerable Parameter: JSON `email` parameter (Login endpoint)

---

## Practical Steps Performed

### 1. Application Setup
- OWASP Juice Shop was deployed locally using Docker.
- The application was accessed through the browser.

---

### 2. Identifying Injection Point
- The login page was tested for abnormal behavior.
- Manual SQL Injection payloads were attempted in the login fields.
- Suspicious behavior indicated a possible SQL Injection vulnerability.

---

### 3. Capturing HTTP Request
- Burp Suite was used to intercept the login POST request.
- The intercepted request was sent to Repeater.
- The request was saved as `login.req` for SQLMap testing.

---

### 4. SQLMap Execution
- SQLMap was executed using the captured request file.
- HTTP 401 responses were ignored due to token-based authentication.
- SQLMap successfully parsed JSON data from the request.

---

### 5. Vulnerability Detection
- SQLMap identified the POST JSON `email` parameter as vulnerable.
- UNION-based SQL Injection was confirmed.
- The target query was identified as having **13 columns**.

---

### 6. Analysis and Impact
- Authentication logic was found to be vulnerable.
- An attacker could potentially bypass login controls.
- Full database dumping was limited due to:
  - SQLite backend
  - ORM usage
  - JWT-based authentication
  - Single Page Application architecture

---

### 7. Logs and Evidence
- SQLMap stored findings locally on the tester’s system.
- Results were saved in SQLMap log and session files.
- The actual SQLite database file of the application was not downloaded.

---

### 8. Mitigation Recommendations
- Use prepared statements and parameterized queries.
- Implement strict server-side input validation.
- Apply least privilege principle for database access.
- Hide detailed database error messages.
- Perform regular security testing and code reviews.

---

## Outcome
- Gained hands-on experience in exploiting SQL Injection.
- Learned how SQLMap detects and confirms vulnerabilities.
- Understood real-world limitations of automated exploitation tools.
- Improved web application security assessment skills.

---


