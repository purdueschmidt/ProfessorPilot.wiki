# Project ProfessorPilot Status Update
## Sprint 1
## Date:  2022-02-15 - 2022-02-28
## Major Project Feature Summary:

| Status | Symbol | 
|:--|:--|
| Completed | ✅ |
| In Progress | 🔶 |
| Pending | ⛔️ |


**Major Project Feature % completed to date**

| Feature | Status | Completion Percentage |
|:--|:--|:-- |
| Authentication with Cognito | 🔶 | 90%  |
| Controller and Dynamo connection |  🔶  | 25% |
| UI and Controller API Gateway connection |  🔶  | 5% |
| View Reviews | ⛔️ | 0% |
| Create Reviews | ⛔️ | 0% |
| UpVote Downvote  | ⛔️ | 0% |
| Flag Review | ⛔️ | 0% |
| Discussion Forum | ⛔️ | 0% |


## Current Project Status Summary:   GREEN / AMBER / RED

Have some prototypes talking with DynamoDB(Controller), Cogito(UI). 

## Team Status Summary:
The team will continue with the development of the API Gateway, making the connection between the UI and the Controller. 

## Team Goals for the upcoming week: 
- UI <-> API gateway integration, API development
- Database/model decision


## Individual Team Member Status:

* **Justin**: Working on setting up the UI, Authentication with Cognito
    
  **Next week:** Connect UI with API Gateway, Setup models in UI backend for review data

* **Leo**: Working on API Gateway and DynamoDB set up

  **Next week:** Create and work on controller side to link with API Gateway

* **Mathieu**: Collaborated with Leo on database schema design and suggested JSON format for aws api. 

  **Next week:**  Make a server controller skeleton

## Past week team activities:

Description of activities in the past week and who was involved

* Working group meeting (ALL) 02/24/2023 02/28/2023

## Team Project Decisions:
* AWS C++ SDK can not be linked to Qt for Webassembly due to epoll in the SDK which is not supported in Webassembly and unable to compile the SDK without it. Therefore, the UI will utilize Django Python. No decision on frontend of UI such as Pyscript or React/JS

## Other Comments:
No other comments