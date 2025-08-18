## 📘 Feature Specification: BV Expense Monitoring

### 🧾 Overview

The **BV Expense Monitoring** application is designed to help users track and manage their expenses efficiently. It allows users to record, categorize, and visualize their spending patterns over time.

---

### 🎯 User Stories

1. **User Authentication**
   * *As a registered user, I should be able to log in to my account so that I can manage my expenses.*

2. **Expense Monitoring**

   * *As an employee and reviewer, I should be able to create expense draft with details like amount, category, and date so that I can keep track of my spending.*
   * *As an employee and reviewer, I should be able to categorize my expenses (e.g., Food, Transport, Entertainment) so that I can analyze my spending habits.*
   * *As an employee and reviewer, I should be able to submit saved draft of expenses so that the reviewer can approve or reject it.*
   * *As an employee and reviewer, I should be able to edit or delete my expense entries so that I can correct any mistakes or remove unnecessary records.*
   * *As an reviewer, I should be able to see all submitted expense entries and my drafted entries.*
   * *As an reviewer, I should be approve or reject submitted expense entries.*

3. **User Profile Management**
   * *As an employee and a reviewer, I should be able to view and update my profile information (e.g., email, password) so that my account details are current.*
   * *As a reviewer, I should be able to see all accounts.*
   * *As a reviewer, I should be able to create employess account (e.g., email, password) so that my they may create their reimbursements.*

---

### ✅ Acceptance Criteria

* **User Authentication**
  * Users can log in using their credentials.

* **Expense Management**

  * Users can create draft expenses with fields for amount, category, and date.
  * Expenses are saved under the user's account and displayed in the expense list.
  * Expenses categories are predefined and can be selected from a dropdown list.
  * Users can edit and delete drafted expenses but not submitted ones.
  * Users can submit drafted expenses.
  * Only Users with Reviewer access can submit approve or reject expenses.

* **User Profile Management**

  * Users can update their first name, last name, email and password.
  * Reviewers can update first name, last name, email and password of employees.
  * Changes are saved and reflected immediately.

---

### 🔧 Technical Requirements

* **Frontend**
  * Developed using NextJs/ReactJS for dynamic user interfaces.
  * Designed using Tailwind CCS for responsive design.

* **Backend**
  * Built with Ruby on Rails, providing RESTful APIs for data handling.

* **Database**
  * PostgreSQL for storing user data and expense records.

* **Authentication**
  * Devise gem using JWT is ised for user authentication and session management.
  * Static API tokens are used to secure data exchanges between frontend and backend

* **Deployment**
  * Hosted on Heroku for easy deployment and scalability.

### Database Schema
1️⃣ Users Table
| Column                    | Type      | Notes                                                |
| ------------------------- | --------- | ---------------------------------------------------- |
| id                        | uuid (PK) | Auto-generated with `gen_random_uuid()`              |
| role                      | integer   | Default 0; likely enum for roles (e.g., admin, user) |
| email                     | string    | Unique, required                                     |
| first\_name               | string    | Default empty string                                 |
| last\_name                | string    | Default empty string                                 |
| password\_digest          | string    | Required (for authentication)                        |
| reset\_password\_token    | string    | Unique, nullable (for password reset flow)           |
| reset\_password\_sent\_at | datetime  | Nullable                                             |
| sign\_in\_count           | integer   | Default 0; tracks login attempts                     |
| provider                  | string    | Default "email"; for OAuth provider                  |
| created\_at               | datetime  | Not null                                             |
| updated\_at               | datetime  | Not null                                             |


Indexes:
email → unique
reset_password_token → unique
role


2️⃣ Expenses Table
| Column      | Type      | Notes                                                    |
| ----------- | --------- | -------------------------------------------------------- |
| id          | uuid (PK) | Auto-generated with `gen_random_uuid()`                  |
| title       | string    | Expense title/description                                |
| amount      | decimal   | Expense amount                                           |
| date        | date      | Date of the expense                                      |
| category    | string    | Expense category (e.g., Food, Transport)                 |
| status      | string    | Default "drafted"; could be `drafted`, `submitted`, etc. |
| user\_id    | bigint    | Foreign key → `users.id`                                 |
| created\_at | datetime  | Not null                                                 |
| updated\_at | datetime  | Not null                                                 |


Indexes:
user_id

Relationships:
belongs_to :user