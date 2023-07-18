Welcome to the apadProject_haas wiki!


Team Members:
 
1. Angel
2. Bo
3. Chad
4. Jose
5. Mayank

Tools used: 

React js
Node js
Heroku
Github
Jira
MongoDb

Sprint Velocity: 
1 week sprint cycle



Project Plan:

1. Requirement Gathering and creating stories (_we will do it together_)
2. Creating login Page (login and create account option)
3. Creating the Dashboard (create project, search project, show user projects)
4. Resource Management (Checking in and out resources)
5. Creating database (Users, projects and resources)
6. Creating API's to exchange data between client and server
6. Deploying and hosting the project (_we will do it together_)

# Features

### Frontend
1. Allow user to login or create account
2. Allow user to create new project or be added to existing project using projectID
3. Allow user to check out assets
4. Allow user to check in assets
5. Prompt user with error message if they check out too many assets
6. Prompt user with a success message if they checked out appropriate assets
7. Prompt user with success message when they check in assets
8. Allow user to specify the amount of assets they want to check in/out
9. Allow user to navigate between pages with navigation bar
10. Allow the user to log out of account

Jose:
1. Allow users to sign in using their userid and password, granting them access to their accounts and project management capabilities.
2. Allow users to click on "New User" and enter a new userid and password, facilitating the creation of new accounts for managing projects.
3. Allow users to create new projects by providing project name, description, and projectID, enabling effective organization and tracking of 
   projects.
4. Allow users to view a list of existing projects and choose to log in to a specific project, allowing them to resume work on previously 
   created projects.
5. Allow the system to store user information and project details securely in a database, ensuring data integrity and accessibility.
6. Allow the implementation of an API to provide authorized access to user and project information stored in the database, enabling 
   interaction with the data from external systems or applications.
7. Allow the encryption of userids and passwords to enhance security and protect sensitive user information.
8. Allow users to reset their passwords in case they forget them, providing a mechanism to regain access to their accounts.
9. Allow system administrators to manage user accounts, including creating, updating, and deleting user profiles, ensuring system integrity 
   and user management.
10. Allow users to log out from their accounts, ensuring the secure closure of their sessions and preventing unauthorized access to their 
   projects.

### Backend
1. User Authentication: Implement user registration, login, and logout functionality to secure the application and identify users.
2. Database Integration: Connect the backend to a database (MongoDB) to store user data, project details, and resource information.
3. API Endpoints: Create APIs for essential CRUD (Create, Read, Update, Delete) operations for managing users, projects, and resources.
4. Input Validation: Implement basic validation to ensure that data entered by users is correct and prevent common security vulnerabilities.
5. Error Handling: Handle errors and exceptions to provide meaningful error messages and prevent application crashes.
6. Session Management: Maintain user sessions to keep users authenticated and provide a personalized experience.
7. Security Measures: Implement basic security measures like encryption to protect user data.
8. Logging: Set up logging functionality to track important events and troubleshoot issues.
9. Deployment: Deploy the backend application to a hosting platform (e.g., Heroku) to make it accessible over the internet.
10. Documentation: Provide basic documentation for the backend APIs, including descriptions of endpoints, expected parameters, and responses.


### Database
1. The solution should utilize MongoDB as the document database engine, hosted in the cloud environment.
2. The data should be organized into logical collections and individual documents within each collection.
3. It is important to have a clear and up-to-date diagram illustrating the structure of each collection and its properties. This will help understand the data model and facilitate future development and maintenance.
4. Each collection and its properties should have accompanying metadata describing each document's purpose and content. This metadata should be easily accessible and maintained to ensure accurate documentation.
5. Security measures must be implemented to encrypt sensitive data, particularly credentials, stored in the database. This will help protect the data from unauthorized access or exposure.
6. To ensure efficient query performance, proper indexing strategies should be considered based on the analysis of the anticipated queries. Indexes should be created for frequently executed queries and optimized to improve response times.
7. Scalability should be a key consideration, allowing the solution to handle increasing amounts of data and user load over time. 

# UI Sketch
[Project Sketch.pdf](https://github.com/mayankt153/apadProject_haas/files/12065395/Project.Sketch.pdf)

 