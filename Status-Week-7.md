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
| Implementation of CI/CD pipeline Backend | ✅ | 100% |
| Sign Up / Sign In | ✅ | 100% |
| Edit/delete a item or set as used | ✅ | 100% |
| notify the user when an item is about to expire | ✅ | 100% |
| Scan barcode  | ✅ | 100% |
| Add expired item to a list | ✅ | 100% |
| Estimate the expiration date based on the product category type | ✅ | 100% |
| ... | ✅ | 100% |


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

* **Leo**: 

  **Next week:** 

* **Mathieu**: 

  **Next week:**  

## Past week team activities:

Description of activities in the past week and who was involved

* Working group meeting (ALL) 02/24/2023 02/28/2023

## Team Project Decisions:
* AWS C++ SDK can not be linked to Qt for Webassembly due to epoll in the SDK which is not supported in Webassembly and unable to compile the SDK without it. Therefore, the UI will utilize Django Python. No decision on frontend of UI such as Pyscript or React/JS

## Other Comments:
No other comments