# QA/Testing Portfolio Project: Node.js CMS Web Application

Welcome to my Software Quality Assurance portfolio project! This repository demonstrates my comprehensive manual testing process, bug reporting, and test case management across multiple builds of a Node.js-based Content Management System (CMS).

## 🎯 Objective
The purpose of this project is to showcase my QA skills by demonstrating how I approach testing a full-stack web application from the initial build through subsequent releases. It highlights my ability to write structural test cases, document bugs accurately, and perform regression testing.

## 🛠️ Application Under Test (AUT)
The AUT is a web application with the following core functionalities:
- User Authentication (Register/Login)
- Article/Post Management (View, Read Details)
- Commenting System
- User Profiles 

**Tech Stack of AUT:** Node.js, Express, PostgreSQL, HTML5, Bootstrap 3, JavaScript (Handlebars templating). 

**Live Environment:** You can view the live deployment of the **Build 1** website here: [https://nodejs1.ttbhanh.com/](https://nodejs1.ttbhanh.com/)

## 📂 Testing Artifacts & Documentation
All testing documentation is stored in the [`Bug Reports and Test Cases/`](./Bug%20Reports%20and%20Test%20Cases/) directory. Here is a breakdown:

*   **[Build 1 Test Cases & Bug Reports](./Bug%20Reports%20and%20Test%20Cases/23880042-23880010-23880048-23880059-Test%20cases-Build1%20.csv)**: Initial functional testing suite covering the baseline requirements, boundary values, and negative test scenarios. Includes logged defects.
*   **[Build 1 Fixed Validation](./Bug%20Reports%20and%20Test%20Cases/23880042-23880010-23880048-23880059-Test%20cases-Build1-Fixed%20.csv)**: Re-testing results for the defects identified in the initial build to verify successful patches.
*   **[Build 2 Test Cases](./Bug%20Reports%20and%20Test%20Cases/23880042-23880010-23880048-23880059-Test%20cases-Build2.csv)**: Regression testing to ensure that existing features remain intact alongside new feature validation.

## 🔍 QA Methodologies & Activities Performed
- **Test Planning & Design:** Crafted detailed, trackable test configurations spanning positive/negative flows, system boundaries, and UI checks.
- **Defect Tracking:** Logged comprehensive bug reports with clear reproduction steps, expected/actual results, and severity mapping.
- **Regression Testing:** Validated core functionality in **Build 2** after updates were introduced.
- **Environment Setup:** Independently orchestrated the local and containerized (Docker) backend environments to execute testing. 

---

## 💻 How to Run the Environment (For Reviewers)

To run the application and execute the test cases against it, you can deploy the environment locally or via Docker. 

### Method 1: Deploy with Docker (Recommended)
1. Ensure [Docker](https://www.docker.com/) is installed.
2. Clone the repository:
   ```bash
   git clone https://github.com/ttbhanh/kcpm-nodejs2.git
   cd kcpm-nodejs2
   ```
3. Start the application:
   ```bash
   docker-compose up
   ```
4. Access the site at `http://localhost:3000` to begin testing.

### Method 2: Deploy Locally
1. Install [Node.js](https://nodejs.org/en) & [PostgreSQL](https://www.postgresql.org).
2. Clone this repository and navigate to the project directory.
3. Install dependencies:
   ```bash
   npm i
   ```
4. Set up the PostgreSQL database and update credentials in `config/config.json`.
5. Start the server:
   ```bash
   npm start
   ```
6. Access the site at `http://localhost:3000`. Stop with `Ctrl + C`.

---
*Thank you for reviewing my QA portfolio! Feel free to explore the CSV test logs above to see my test design and defect reporting capabilities.*

Replace **`<container_id>`** with the actual container ID obtained from **`docker ps`**

## NodeJS Website Description

The NodeJS website has the following main functions:

1. Display information about all articles (Home page): Information for each article includes a cover image, title, and a brief description. A maximum of 3 articles is displayed in one row.

2. Display detailed information about an article (Details page): Clicking on an article from the home page will show detailed information about the article, including the cover image, detailed description, and a list of comments.

3. Paginate the list of comments on the article details page: Each page displays a maximum of 3 comments. Information for each comment includes the comment content and the posting time.

4. Add Comment: Only logged-in accounts are allowed to add comments.

5. Delete Comment: Only logged-in accounts as administration are allowed to delete comments.

6. Log In (Login page): Allows saving passwords for subsequent logins.

7. Log Out: Allows logged-in users to return to the logged-out state.

8. Register Account (Register page): Usernames must not be empty, passwords must contain at least one lowercase letter, one uppercase letter, and one digit, with a minimum length of 8 characters.

By default, an administration user account is created in the database:

- Username: admin
- Password: Admin@123
