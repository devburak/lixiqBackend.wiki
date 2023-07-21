# 1. Project Objective
To create a content management system and provide users with a role and user-based system for mini-bloggers, journalists, social media content producers and others who want to disseminate digital content to a wider audience.

# 2. User Target Audience

 - Mini block writers
 - Journalists
 - Social media content creators
 - People who want to disseminate digital content to a wider audience
 
# 3. Backend Requirements
Ability to exchange data with REST services
To be able to exchange data as needed using socket structures
Receive and process data in JSON type and multipart/formdata type
Ability to save, delete and manipulate files in object storage or server internal system
Use of MongoDB database (non-relational preference)

# 4.Authentication
## 4.1. User Registration and Login
Login options with e-mail/password combination will be offered for users to log into the system with minimum information.
Forms will be created to record users' basic information such as e-mail address, first and last name.

## 4.2. JWT (JSON Web Token) Based Authentication
By using JWT, users will be able to securely manage sessions.
A JWT authentication system will be designed in accordance with Auth 2.0 protocols. This will ensure authorization and API security.
The longevity of tokens will ensure that users do not log in repeatedly.
The usability of tokens on mobile platforms will be considered.

## 4.3. Password Reset and Email Confirmation
The password reset will take place via a special code sent to the e-mail address. The validity period of this code will be determined and additional security measures can be taken.
There will be an e-mail verification feature for new users.

## 4.4. User Roles and Authorization
Users' roles will start with certain basic roles such as "author", "editor", "administrator" and "subscriber". If necessary, roles can be expanded and new roles can be created by system administrators.
The authorizations of the roles will be determined by system administrators. Separate permissions will be set for areas that require special authorization.

## 4.5. Security and Attack Precautions
Passwords will be stored securely and necessary encryption algorithms will be used.
Specific number of attempts and time restrictions will be set for sessions to protect against brute-force attacks.
Measures will be taken to prevent attacks such as Cross-Site Scripting (XSS) and Cross-Site Request Forgery (CSRF).

## 4.6. Session Management
When users log out, their sessions will end. In this way, sessions open on other platforms will automatically end.
Time limits will be set for sessions. A different time limit can be considered for long sessions on the mobile platform.

## 4.7. Social Media Accounts
Login with social media accounts may be added in the future. In this case, it is important to ensure a secure social media login.

## 4.8. Additional Recommendations
Additional security measures such as two-factor authentication can be considered to increase users' account security.
Encryption policies such as the difficulty level of user passwords and the minimum number of characters can be set.
Security monitoring can be provided by adding a mechanism that tracks and reports incorrect login attempts.

# 5. API Architecture
API architecture will be microservice architecture in accordance with RESTful principles. It will be able to communicate over JSON and send and receive files. It will also be able to communicate over sockets when needed.

# 6. Frontend Requirements
Listing, detail display, user interactive pages
Ability for users to enter and customize content
Commenting and interactive features
Using NextJS with SSR (Server Side Rendering) structure

# 7. Project Index Structure
Determine a suitable directory structure for the project. 

Sample file directory structure:


.
├── cmd

------└── main.go

└── internal

 ------ └── auth

 -----------└── jwt.go

------   └── db

-----------└── models.go

-----------└── db.go

------└── service

-----------└── identity.go

------└── config

----------└── app.yaml

------└── docs

------└── test

----------├── integration

----------└── unit

------└── vendor

....


The . (dot) directory is the root directory of the project.

The cmd directory contains the main command file, main.go. This file is responsible for starting the application.

The internal directory contains the internal components of the application. These components are not intended to be accessed by users.

The config directory contains the configuration files for the application. These files specify the application's settings, such as the database connection string.

The docs directory contains the documentation for the application. This documentation includes the application's README file, as well as any other documentation that is relevant to the application.

The test directory contains the test files for the application. These files are used to test the application's functionality.

The vendor directory contains the third-party libraries that are used by the application. These libraries are not included in the application's source code, but they are required for the application to run.