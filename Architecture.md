# Overview
This application with be a web hosted application where the server and database will be hosted on an AWS Server. The User Interface will be a web based stack utilizing the Qt Framework and Qt for Webassembly for cross-platform flexibility. APIs will be designed to communicate between the UI and server application. 

Customer types:
Students
Prospective Students
Professors
University Staff

Additional Stakeholder
Developers
Tester
IT Maintainers

# Technology Stack

## Languages
Qt for WebAssembly - The UI will utilize the Qt Framework C++/QML compiling to Webassembly.

C++/Python - The server application will use c++/Python and the Qt Framework. 

## Tools


## Infrastructure
AWS server - This will be the hosting platform for the database and server application
AWS DynamoDB - Managed NoSQL Database
AWS API Gateway - Create, Publish, and monitor our APIs
AWS Cognito - Manages Identities and Access Management

# Solution Design

## High-level Context view
[[images/wiki/ProfessorPilot_Arch_Context.png]]

## Container view
[[images/wiki/ProfessorPilot_Arch_Container.png]]

# Non-functional requirements
### Security
1. Users shall be registered with the system and have access based on their role
2. APIs shall not be transmitted in plain text 
### Privacy
1. Student shall have the ability for anonymity 
### Compatibility 
1. UI Shall be compatible with Safari, Chrome, and Firefox, Android and iOS.
### Capacity
1. The system shall support 10000 users simultaneously
### Usability
1. An average intelligent student shall be able to use the application without using a user guide
### Flexibility
1. The system shall be able to integrate into different universities
2. The system shall have the ability to integrate multiple universities

# Assumptions
* Supporting only Stevens currently
* Supported browsers will be the most current


