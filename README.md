# JSONPlaceholder API Testing — Assignment No. 4

**Author:** Muhammad Saad Khan  
**Program:** 10Pearls SHINE Internship — Quality Assurance (Manual + Automation)  
**Tools:** Postman, Apache JMeter  
**Target API:** `https://jsonplaceholder.typicode.com`  
**Repository:** `https://github.com/msaadkhan54/qa-api-testing-assignment-4`

---

## Project Overview

This repository contains the complete **Assignment No. 4 (API Testing)** deliverables for the **10Pearls SHINE QA Internship**. It covers:

1. **Functional API Testing (Postman):** Complete v2.1 collection covering `GET`, `POST`, `PUT`, and `DELETE` endpoints with automated JavaScript assertions (`status code`, `response time`, `JSON schema/structure`, and `field values`).
2. **Environment Configuration (Postman):** Reusable environment variables (`baseUrl`, `postId`).
3. **Basic Performance / Load Testing (Apache JMeter):** Test plan configured with **10 Virtual Users**, **5-second Ramp-Up**, and **5 Loop Count** (**50 total requests**), including **View Results Tree** and **Summary Report** listeners.

---

## Repository Deliverables

| File | Format | Description |
| :--- | :---: | :--- |
| `JSONPlaceholder_API_Tests.postman_collection.json` | JSON | Postman Collection v2.1 with 5 CRUD requests and automated test scripts. |
| `JSONPlaceholder.postman_environment.json` | JSON | Postman Environment defining `baseUrl` and `postId`. |
| `JSONPlaceholder_Load_Test.jmx` | JMX | Apache JMeter Test Plan (`10 threads`, `5s ramp-up`, `5 loops` on `GET /posts/1`). |
| `screenshots/` | PNG | *(Optional)* Screenshots of JMeter **View Results Tree** and **Summary Report** after execution. |
| `README.md` | Markdown | Documentation and step-by-step instructions to execute the tests. |

---

## Postman Collection Requests & Validations

| Request | Method | Endpoint | Automated Assertions |
| :--- | :---: | :--- | :--- |
| **Retrieve All Posts** | `GET` | `{{baseUrl}}/posts` | Status `200`, RT `< 2000ms`, non-empty array (100 items), keys: `userId`, `id`, `title`, `body`. |
| **Retrieve Single Post (ID 1)** | `GET` | `{{baseUrl}}/posts/{{postId}}` | Status `200`, RT `< 2000ms`, object keys & exact `id = 1`, `userId = 1`. |
| **Create New Post** | `POST` | `{{baseUrl}}/posts` | Status `201`, RT `< 2000ms`, echoes payload (`title`, `body`, `userId`) and assigns numeric `id`. |
| **Update Existing Post (ID 1)** | `PUT` | `{{baseUrl}}/posts/{{postId}}` | Status `200`, RT `< 2000ms`, verifies updated `title`, `body`, and `id = 1`. |
| **Remove Post (ID 1)** | `DELETE` | `{{baseUrl}}/posts/{{postId}}` | Status `200`, RT `< 2000ms`, verifies empty JSON object `{}`. |

---

## How to Run the Tests

### 1. Run Functional Tests in Postman
1. Open **Postman**.
2. Click **Import** and select both `JSONPlaceholder_API_Tests.postman_collection.json` and `JSONPlaceholder.postman_environment.json`.
3. Select **JSONPlaceholder Environment** from the top-right environment dropdown.
4. Click the collection name → **Run** → **Run JSONPlaceholder API Testing - Assignment 4**.
5. Verify all assertions pass (`100% Passed`).

### 2. Run Load Tests in Apache JMeter
1. Open **Apache JMeter** (`jmeter.bat` on Windows).
2. Click **File → Open** and select `JSONPlaceholder_Load_Test.jmx`.
3. Review the **Thread Group** settings (`Threads: 10`, `Ramp-Up: 5s`, `Loop Count: 5` = 50 total requests).
4. Click the green **Start (Play)** button in the toolbar.
5. Inspect **Summary Report** (Average Response Time, Throughput, Error %) and **View Results Tree**.