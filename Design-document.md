## Introduction

IE Bank is a web application platform designed for managing bank accounts, built to support user-friendly interactions and efficient data handling. The IT department has been tasked with enhancing the current system by adding new features, improving testing coverage, and optimizing the development workflow. These upgrades will address the current system's limitations and ensure that it can meet future demands for scalability and compliance with regulatory standards.

### The system requires upgrades because the current version:

- Does not provide a home page for the web application.
- Lacks the ability to handle and submit the 'country' field when creating bank accounts.
- Has inadequate unit and functional tests for the backend API.
- Lacks a structured branch-based workflow for code protection and collaboration.
- Does not include monitoring capabilities to track system performance and errors.
- Does not have a dedicated User Acceptance Testing (UAT) environment for pre-production testing.

### Key Features to Implement:

1. **Home Page Creation**:  
   The application will include a home page to serve as an entry point, improving navigation and providing direct access to other parts of the site.

2. **Country Field for Bank Accounts**:  
   The ability to add a 'country' field when creating a bank account will be introduced, allowing users to store and submit this information during account setup.

3. **Unit and Functional Tests**:  
   The system will be updated with thorough unit tests and functional tests to ensure robust backend API operations and validate all HTTP methods, ensuring that new and existing features are properly tested.

4. **GitHub Flow for Branch-Based Workflow**:  
   A GitHub Flow strategy will be implemented to enforce a branch-based workflow, requiring code to be reviewed and tested before merging into the main branch. This will enhance collaboration, minimize errors, and ensure code quality.

5. **Application Monitoring with Azure Application Insights**:  
   Azure Application Insights will be integrated to enable monitoring of application performance and error tracking, allowing for faster issue resolution and system optimization.

6. **User Acceptance Testing (UAT) Environment Deployment**:  
   A dedicated UAT environment will be deployed to allow business analysts to test the application under real-world conditions before it is pushed to production.

These updates will improve both the functionality and reliability of IE Bank’s bank account management system, ensuring that it is capable of meeting current and future needs while providing a better user experience and development workflow.


## Assumptions and Constrains

### Assumptions

- **Stability of Existing Infrastructure**:  
  The project assumes that the current infrastructure of IE Bank Corp., including the existing bank account management system, will remain stable and functional throughout development. Any significant issues with the previous codebase could delay progress and require additional time to resolve.

- **Platform Compatibility**:  
  It is assumed that the hardware and software platforms used for both development and deployment, such as Azure services, GitHub, and the development environment, will be available and compatible with each other. Changes in technology or updates to these platforms could impact the development process and timelines.

- **Availability of Personnel**:  
  The project assumes that the necessary developers, business analysts, and IT staff will be available for the duration of the project. It also assumes that these individuals possess the required technical skills to develop, test, and deploy the system effectively.

- **Access to Required Equipment**:  
  The assumption is made that any specific equipment needed, such as testing environments, development machines, and monitoring tools (e.g., Azure Application Insights), will be available when required. Any delays in acquiring these resources could affect the project’s progress.

- **Financial Resources for Cloud Services**:  
  The project assumes that IE Bank Corp. has the financial resources to maintain the Azure subscription necessary for deploying, testing, and monitoring the web application in multiple environments, including the UAT and production stages.

- **Third-Party Dependencies**:  
  It is assumed that the third-party libraries and packages being used, such as those for the backend API (Flask, SQLAlchemy) and the infrastructure (Azure Bicep), will remain supported and receive regular updates. Any major compatibility issues with these dependencies could affect both development and deployment timelines.

### Constraints

The design and development of the IE Bank account management system are constrained by several factors:

- **Technological Stack**:  
  The system's front-end must continue to be built with Vue.js for consistency, while the back-end will use Flask (Python) as the framework. This limits the flexibility to explore other technologies and requires developers to be proficient in these tools. Additionally, while SQLite is used for local development and testing, PostgreSQL must be used in the production environment.

- **Version Control and Deployment**:  
  GitHub is mandated as the platform for version control, and all code must be stored there. Additionally, GitHub Actions must be used to manage CI/CD pipelines, automating deployments to both the development and UAT environments. This restricts the team to specific workflows and tooling for deployment.

- **Infrastructure and Budget**:  
  The system must be deployed using Azure resources, specifically using the PostgreSQL Flexible server and App Service Plan with constrained hardware specifications (e.g., 1 vCore, 2 GiB memory for the database). Budget limitations mean that the infrastructure must be cost-effective, which could impact performance and scalability, especially in testing environments.

- **Schedule**:  
  The project has a firm deadline of October 14th, 2024. This creates a tight timeline for development, testing, and deployment, leaving limited room for error or delays.

- **Compliance and Security**:  
  The application must adhere to banking industry regulations and data privacy laws like GDPR. Security requirements for handling sensitive customer data are strict, meaning security measures such as encryption and secure authentication must be embedded throughout the system.

- **Risk of Dependency Issues**:  
  The reliancee on third-party libraries and services (e.g., Flask, Azure) introduces potential risks, particularly if updates or compatibility issues arise. This can limit the ability to innovate or adapt quickly without affecting system stability.

## General System Description

### System Context

The IE Bank Account Management System is designed to facilitate efficient management of bank accounts through a streamlined web interface. The system comprises three main components: the frontend (IE Bank Website), the backend (IE Bank API), and the database (IE Bank Database), all of which are deployed on Azure.

- **Frontend (IE Bank Website - Azure App Service)**:  
  The frontend serves as the user interface for customers, providing a seamless experience for managing their bank accounts. Users can access features such as viewing account details, creating new accounts, and submitting updates through an intuitive web application built using Vue.js. The frontend communicates with the backend via RESTful API calls, sending and receiving data as needed.

- **Backend (IE Bank API - Azure App Service)**:  
  The backend acts as the controller, processing requests from the frontend. When a user performs an action (e.g., creating an account or updating details), the backend receives the corresponding HTTP request, processes the data, and interacts with the database through the API. It handles business logic, validation, and data manipulation, ensuring that operations are performed correctly and securely.

- **Database (IE Bank Database - Azure Database for PostgreSQL)**:  
  The database serves as the model, storing all account-related data, including user information, account details, and transaction history. The backend updates the database as users perform actions through the frontend. The database schema is designed to support efficient data retrieval and manipulation, ensuring that users can access their information quickly.

The interaction among these components follows the Model-View-Controller (MVC) architecture pattern. The frontend (view) sends requests to the backend (controller), which processes these requests and moddfies the database (model) accordingly. Once the database is updated, the controller sends responses back to the frontend, updating the view to reflect the latest data. This coordinated interaction ensures a smooth and efficient user experience within the IE Bank Account Management System.

### Infrastructure Architecture design

![architecture](https://github.com/user-attachments/assets/39dd97ef-505d-46b6-a00b-238d6a27ca93)

### Environments design

The proposed system will require multiple environments to support various stages of development and testing, including a local development environment, a cloud development environment, and a user acceptance testing (UAT) environment.

The local development environment is where developers build and test features before integrating them into the shared codebase. This environment includes essential tools like Git for version control, Node.js for the frontend, and Python with Flask for the backend. Developers run instances of both the frontend and backend applications locally, utilizing SQLite for fast and straightforward database access. This setup enables rapid feature development and testing in isolation, ensuring individual changes do not affect the overall application until they are ready for deployment.

In contrast, the cloud development environment facilitates continuous integration and testing of code changes. The application is deployed to Azure App Services for both the frontend and backend, with a PostgreSQL database hosted on Azure. This environment is automatically updated with every code push to any branch, allowing for real-time testing and validation of features. It ensures that all components function seamlessly together before reaching the UAT stage.

The UAT environment serves as the final stage before production, providing a space where end users can validate that the application meets their requirements. The deployment in this environment mirrors the production setup, featuring the same Azure App Services for both the frontend and backend, along with the Azure PostgreSQL database. Deployments to UAT occur only after a pull request is merged into the main branch, ensuring that comprehensive tests are run and that the code is stable and ready for release. User acceptance testing in this environment is vital for gathering stakeholder feedback and confirming that the final product aligns with business needs.

Both the cloud development and UAT environments support the deployment of the application, which is automated through GitHub Actions. This automation streamlines the process by executing workflows that encompass building the application and running tests to verify functionality at each stage. By utilizing dedicated runners to carry out these workflows, the development team maintains high levels of efficiency and quality control throughout the software development lifecycle.

### Release strategy

The release strategy for the project involves deploying first to the cloud development environment and subsequently to the UAT environment. The cloud development environment is automatically updated each time code is pushed to any branch, allowing for continuous integration and immediate testing of new features. Once the code has been validated in the development environment, it will be deployed to the UAT environment when a pull request is made to merge into the main branch. This staged deployment approach ensures that the application is thoroughly tested and meets all requirements through user acceptance testing before being released to production.

## Functional requirements

1. **Home Page**  
   The system shall provide a home page that contains links to all other pages within the application.

2. **Create Account**  
   Users shall be able to create a new bank account by clicking the "Create Account" button. The system must require the user to enter their name, currency, and country. All fields must be validated for correctness (e.g., name cannot be empty, currency must be a valid type).

3. **Retrieve All Accounts**  
   The frontend shall retrieve and display a list of all bank accounts, including details such as account number, status, and country. This will be achieved through a GET request to the `/accounts` endpoint.

4. **Retrieve Account by ID**  
   Users shall be able to retrieve the details of a specific account by its unique account number via a GET request to `/accounts/<id>`. The system must return the account details or an error message if the account is not found.

5. **Check Currency Support**  
   The application shall provide users with a view that lists the supported currencies for each account type. This information should be retrieved from the database when the accounts are queried.

6. **Account Balance Inquiry**  
   Users shall be able to check the current balance of their accounts through a dedicated interface. This will involve fetching the balance attribute from the account record in the database.

7. **Check Account Status**  
   Users shall be able to view the current status of their accounts (active/inactive) displayed prominently on the webpage.

8. **Change Account Name**  
   Users shall be able to update the name of an existing account using a PUT request to `/accounts/<id>`, ensuring that the new name is validated (not empty).

9. **Delete Account**  
   Users shall be able to delete an existing account by its unique ID via a DELETE request to `/accounts/<id>`. The system must confirm the deletion and return the deleted account details.

10. **Outputs for Frontend**  
    Newly created or updated accounts shall immediately appear on the webpage, ensuring real-time feedback for users.

11. **Outputs for Backend**  
    When a GET request is made to the API, it should respond with a JSON object containing a list of all accounts and their details, ensuring that the output structure follows a defined format.

12. **Outputs for Database**  
    The database must store account details accurately, with all CRUD operations (Create, Read, Update, Delete) reflected in the data.

13. **Unit Testing on Backend**  
    The backend functionality shall be independently tested using pytest to ensure that each function performs as expected.

14. **Functional Testing on Backend**  
    API routes must be tested to ensure that they work correctly and return the expected results when interacted with via the frontend or API testing tools.

15. **Automated Building and Testing for Backend**  
    The backend must be automatically tested every time it is built. If any tests fail, the deployment to any environment should be halted to maintain quality assurance.

16. **Automated Building for Frontend**  
    The frontend must be built and tested to ensure there are no errors before deploying to any environment, following a similar automated process as the backend.

17. **Automated Provisioning of Resources in Azure**  
    All necessary resources in Azure must be provisioned automatically using Infrastructure as Code (IaC) configurations when the project is deployed.

18. **Automatic Deployment to Development Environment**  
    The cloud development environment shall be deployed automatically whenever code is pushed to any branch, facilitating continuous integration.

19. **Automatic Deployment to UAT Environment**  
    The UAT environment shall be deployed automatically when a pull request is made to merge into the main branch, ensuring that all changes are properly validated before production.

20. **Branch Protection**  
    The main branch shall implement branch protection rules, requiring that all merges into this branch occur through pull requests, thus enforcing code review and quality standards.

## Non-functional requirements

### Security

1. **HTTPS Enforcement**  
   All communication between the frontend and backend must be secured using HTTPS. Azure App Service shall be configured to enforce HTTPS connections and utilize SSL certificates, ensuring that all data transmitted over the network is encrypted and safeguarding against eavesdropping and man-in-the-middle attacks.

2. **IP Address Whitelisting**  
   Access to the Azure Database for PostgreSQL must be restricted through firewall rules that allow only specified IP addresses to connect to the database. This will prevent unauthorized access and reduce the attack surface by ensuring that only known and trusted sources can interact with the database.

3. **User Authentication and Authorization**  
   The application shall integrate with Azure Active Directory (Azure AD) to manage user authentication and authorization. This will ensure that only authenticated and authorized users can access the application and the database, implementing role-based access control (RBAC) to further limit permissions based on user roles.

4. **Secure Storage of Sensitive Information**  
   Sensitive information, including database connection strings, API keys, and other credentials, must be securely stored using Azure Environment Variables. This approach will protect sensitive data from being hardcoded into the application code, reducing the risk of exposure in source code repositories or logs.

5. **Application Security Features**  
   The Azure App Service must have built-in security features enabled, including the Web Application Firewall (WAF) to protect against common web vulnerabilities, such as SQL injection and cross-site scripting (XSS). Additionally, Azure AD authentication must be configured to provide a secure access mechanism, ensuring that only legitimate users can access the application’s resources.

### Availability and reliability

1. **Uptime Commitment**  
   The application must ensure a minimum uptime of 99.9% over any given month, as per the Service Level Agreement (SLA) for Azure App Service and Azure Database for PostgreSQL. This commitment to high availability will ensure that users can reliably access the application and its services at all times.

2. **Scheduled Maintenance Windows**  
   Scheduled maintenance for the application must occur during off-peak hours, specifically between 12 AM and 4 AM (local time), to minimize user disruption. Notifications regarding planned maintenance should be communicated to users at least 48 hours in advance to allow for appropriate planning.

3. **Automatic Failover Mechanism**  
   The system should implement an automatic failover mechanism to ensure that, in the event of a failure in the primary database, a secondary instance can take over with minimal interruption. This redundancy will enhance reliability by minimizing downtime and ensuring continuous service availability.

4. **Regular Backups and Data Recovery**  
   Daily backups of the application data must be performed to ensure data integrity and reliability. These backups should be stored securely and be easily accessible for recovery purposes, allowing for swift restoration of service in the event of data loss or corruption.

5. **Monitoring and Incident Response**  
   The application must include a comprehensive monitoring system that tracks performance and availability metrics in real time. An incident response plan should be established to address and resolve any downtime or service disruptions promptly. The goal is to detect failures quickly, analyze their causes, and restore service within predefined recovery time objectives (RTOs) and recovery point objectives (RPOs).

### Recoverability

1. **Disaster Recovery Plan**  
   A comprehensive disaster recovery plan must be developed and documented to outline the steps necessary to restore the application and its services after a catastrophic event. This plan should include designated roles and responsibilities, recovery procedures, and communication protocols to ensure that all team members understand their tasks during a recovery situation.

2. **Regular Backup Schedule**  
   The application must implement a regular backup schedule, performing full backups of the database daily and incremental backups every hour. These backups should be securely stored in multiple locations, including both on-premises and cloud storage, to ensure data availability in the event of a disaster.

3. **Testing of Recovery Procedures**  
   The recovery procedures outlined in the disaster recovery plan should be tested at least twice a year through simulated disaster recovery exercises. These tests will help ensure that all team members are familiar with their responsibilities and that the recovery processes are effective and can be executed smoothly under pressure.

4. **Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO)**  
   The system must define and document clear Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO) for all critical components. The RTO should not exceed 4 hours, ensuring that the system can be restored to an operational level quickly after a failure, while the RPO should be set at 1 hour, minimizing data loss during an incident.

5. **Automated Recovery Processes**  
   The system should incorporate automated recovery processes that can quickly restore services and data following a failure. This includes automated scripts for restoring database backups and redeploying application instances on Azure, ensuring that recovery can occur with minimal manual intervention and reducing downtime.

### Business Continuity

1. **Business Impact Analysis (BIA)**  
   A comprehensive Business Impact Analysis (BIA) must be conducted to identify critical business functions and processes, assess the potential impact of disruptions, and prioritize recovery strategies. This analysis should be reviewed and updated annually to reflect any changes in the business environment or operations.

2. **Continuity Training and Awareness Programs**  
   All employees must undergo regular training and awareness programs focused on business continuity procedures, roles, and responsibilities. This training should be conducted at least annually and include simulations of disaster scenarios to ensure that staff are prepared to respond effectively in real situations.

3. **Alternative Communication Channels**  
   The organization must establish and maintain alternative communication channels to facilitate internal and external communication during a disaster. These channels should include backup phone systems, email lists, and messaging platforms to ensure that essential information can be shared with employees, stakeholders, and clients without interruption.

4. **Emergency Response Plan**  
   An emergency response plan must be developed, detailing the steps to be taken during various types of disasters, such as natural disasters, cyber incidents, or infrastructure failures. This plan should include evacuation procedures, emergency contact information, and protocols for the continuity of critical services to minimize disruption during an incident.

5. **Regular Review and Testing of Business Continuity Plans**  
   The organization must conduct regular reviews and testing of its business continuity plans at least twice a year. These tests should include tabletop exercises, scenario simulations, and full-scale drills to evaluate the effectiveness of the plans and make necessary adjustments based on the outcomes. Feedback from these exercises should be incorporated to continuously improve the organization’s resilience to disruptions.

### Cost management

1. **Budget Planning and Forecasting**  
   The organization must establish a comprehensive budget planning and forecasting process for cloud resources used in the project. This process should involve analyzing historical spending patterns, estimating future costs based on project scope, and aligning the budget with business objectives. The budget should be reviewed quarterly to make necessary adjustments based on actual usage and changing project requirements.

2. **Cost Monitoring and Reporting**  
   Continuous cost monitoring and reporting mechanisms must be implemented to track spending against the budget in real-time. The organization should utilize Azure Cost Management tools to generate reports on resource consumption and costs. This reporting should be done monthly, allowing for timely identification of any budget overruns or areas of inefficiency.

3. **Resource Optimization**  
   The organization must adopt practices for resource optimization to minimize costs associated with unused or underutilized resources. This includes setting up alerts for resource usage, conducting regular reviews of resource allocations, and implementing automated scaling solutions in Azure to ensure resources are only provisioned when needed.

4. **Cost Allocation and Chargeback Model**  
   A clear cost allocation and chargeback model should be established to attribute cloud costs to specific projects, departments, or teams. This model should provide transparency on who is responsible for incurred costs, encouraging accountability and promoting more prudent resource usage across the organization.

5. **Cloud Cost Management Policies**  
   The organization must develop and enforce cloud cost management policies that outline guidelines for resource provisioning, usage, and termination. These policies should include protocols for approving resource requests, monitoring compliance, and regularly reviewing cloud expenditures to ensure that they align with overall business objectives and cost management strategies.

### System maintenance and support

1. **Automated Monitoring and Alerts**  
   The system must implement automated monitoring tools, such as Azure Monitor and Application Insights, to continuously track application performance and availability. Alerts should be configured to notify the support team of any anomalies or critical issues in real time, enabling proactive response and minimizing downtime.

2. **Comprehensive Logging and Analytics**  
   The system must utilize Azure Log Analytics to collect and analyze logs from various components, including the frontend, backend, and database. This comprehensive logging will provide insights into system behavior, helping the maintenance team quickly identify root causes of issues and improve overall system reliability.

3. **User Support and Issue Resolution**  
   A dedicated user support process must be established, providing multiple channels for end users to report issues or request assistance. The support team should be trained to use Azure DevOps or a similar platform for tracking and managing support tickets, ensuring timely responses and resolution of user-reported issues.

4. **Regular System Updates and Maintenance Windows**  
   The organization must define a schedule for regular system updates and maintenance windows to ensure the application remains secure and up-to-date with the latest features and fixes. These maintenance windows should be communicated in advance to users to minimize disruption, and best practices should be followed to ensure a smooth update process.

5. **Documentation and Knowledge Base**  
   The maintenance and support team must maintain up-to-date documentation and a knowledge base that includes troubleshooting guides, common issues, and resolutions. This documentation should be easily accessible to both the support team and end users, enabling quick self-service resolution of known problems and enhancing overall system maintainability.

## Software modelling

### Use Case and Sequential model

#### Use Case 1: Create Account

**Description**: This use case allows a user to create a new bank account by providing essential information such as their name, country, and preferred currency. After the user submits the details, the system validates the information and generates a new account with the following attributes: Account Name, Account Number, Account Balance, Account Currency, Account Country, and Account Status. Upon successful creation, the user receives a confirmation with the account details.

![create](https://github.com/user-attachments/assets/fdfdaf4b-beca-4255-b528-ba7108cdfe22)

#### Use Case 2: Edit Account

**Description**: In this use case, a user can modify the details of an existing bank account. The user initiates the process by pressing the "Edit" button associated with the specific account. The system presents editable fields for the Account Name and Country. After making the desired changes, the user confirms the updates, and the system processes the modifications, saving the new information in the database and reflecting the changes in the user's account details.

![update](https://github.com/user-attachments/assets/2a17e460-b9ae-4912-a8a9-e54ffad0a6c1)

#### Use Case 3: Delete Account

**Description**: This use case enables a user to permanently delete a bank account. The user initiates the deletion by pressing the "Delete Account" button. The system prompts the user to confirm their action, and upon confirmation, the account is immediately erased from the database. This action results in the loss of all associated data related to the account, and the user is notified that the account has been successfully deleted.

![delete](https://github.com/user-attachments/assets/de27f9b6-0566-43d7-98fa-4f14e1530775)

### Entity relationship diagram

![er_diagram](https://github.com/user-attachments/assets/81ecc63a-2f96-4959-80e0-b1ea19e617df)

### Data flow diagram

![dataflow](https://github.com/user-attachments/assets/9f5dd820-4a60-4aa9-bfbc-5fbea83730f6)

## Software Quality Assurance (SQA) requirements

### Test plan

#### Testing Approach
Our testing approach for the IE Bank Account Management System consists of multiple layers designed to ensure thorough validation of the application’s functionality, performance, and integrity. 

- **Unit Testing:** Individual components of the system, particularly the `Account` model, are tested in isolation using **pytest**. This approach ensures that each part of the codebase functions as expected before they are integrated.
  
- **Functional Testing:** Automated tests are implemented to verify the correct operation of API endpoints. These tests cover core functionalities such as creating, updating, retrieving, and deleting accounts.
  
- **Integration Testing:** This phase focuses on the interactions between different system components, such as the connection between the API and the underlying database, ensuring that they work seamlessly together.
  
- **User Acceptance Testing (UAT):** Real users will test the application in a simulated production environment to validate usability and functionality, ensuring that the system meets their needs and expectations.

**Major Testing Activities:**
- Developing and maintaining comprehensive automated test suites.
- Continuous integration testing triggered with each code push.
- Conducting regular manual testing sessions to capture edge cases.
- Performing periodic security and performance tests to ensure robustness.

**Testing Tools:**
- **pytest** for unit and functional testing.
- **GitHub Actions** for continuous integration and automation of test execution.
- **Bruno** for API testing and documentation.

#### Tests to be Performed
Our test suite encompasses several categories of tests:

##### Functional Tests
1. **test_get_accounts:** 
   - **Description:** Verifies that the `/accounts` endpoint responds correctly when accessed via a GET request. It checks for a status code of 200, confirming that the endpoint is functioning as expected.

2. **test_create_account:** 
   - **Description:** Ensures that a new account can be successfully created via the POST request to the `/accounts` endpoint. It checks that the correct account details (name, currency, country) are returned in the response.

3. **test_dummy_wrong_path:** 
   - **Description:** Tests the application’s error handling by making a GET request to a non-existent endpoint (`/wrong_path`). It verifies that the response returns a 404 status code, indicating the correct error handling behavior.

4. **test_update_account:** 
   - **Description:** Validates that an account can be updated via the PUT request to the `/accounts/<id>` endpoint. It checks that the specified fields (name and country) are updated correctly in the response.

5. **test_delete_account:** 
   - **Description:** Ensures that an account can be deleted using the DELETE request to the `/accounts/<id>` endpoint. It verifies that the account is removed and checks that the returned ID matches the one of the deleted account.

##### Unit Tests
1. **test_create_account:**
   - **Description:** Verifies that a new `Account` instance is created with the expected attributes (name, currency, country) and that the account number is generated. It checks the default values for balance and status.

2. **test_create_account_with_country:** 
   - **Description:** Similar to the previous test, this one checks that an account created with specified country attributes has those attributes defined correctly, ensuring complete initialization.

3. **test_account_number_generation:** 
   - **Description:** Ensures that when a new `Account` is created, the generated account number is a string consisting of 20 digits, confirming the correct format for account identifiers.

4. **test_default_balance_and_status:** 
   - **Description:** Tests that a new account has a balance initialized to zero and a status set to "Active" by default, ensuring consistency in account creation.

5. **test_account_without_country:** 
   - **Description:** Validates that an error is raised when attempting to create an account without specifying a country, ensuring that required fields are enforced by the model.

6. **test_account_initialization_with_balance:** 
   - **Description:** Checks that when an account is created and its balance is manually set, the balance reflects the intended value. This test confirms the model’s flexibility in handling balance updates.

### Conclusion
By implementing this structured testing approach, we aim to achieve high-quality assurance for the IE Bank Account Management System, ensuring that all features work correctly and meet user requirements. Continuous integration and automated testing help maintain code integrity and prevent future issues during development.

![Screenshot 2024-10-14 195810](https://github.com/user-attachments/assets/4e9a37ec-7680-4591-a407-c8ef352e9e1b)