# Sprint 1 
## Sprint Inception

### Intorduction
**Scrum Score**

Score: 21 

Explanation: 
- Risk Analysis: Low risk sprint but first step in developing the main functionality of the application
- Minimal Viable Product: This sprint will provide the graphical interface used to input materials which will later be used to generate project ideas. 

**Tasks Required**
1. Design a user interface for inputting a list of materials and the amount associated with each material (Figma)
2. Implement the user interface (React Native)
3. Create a function associated with the "submit" button for organizing the material list into an object (JavaScript)
4. Research and learn about ChatGPT including ideal prompt wording for outputting project ideas as well as ways to implement ChatGPT's API

### Sprint Requirements
**Use Case:** 

Users will be able to input a list of materials via a user interface.

![Screenshot from 2023-04-05 13-30-59](https://user-images.githubusercontent.com/78004598/230172851-79b95c59-bbf6-4295-b5bf-bd08e2d1b122.png)

**Abuse Case:**

An attacker will launch a SQL injection attack via a material input box and be able access private database information.

![Screenshot from 2023-04-10 13-24-18](https://user-images.githubusercontent.com/78004598/230967185-6ffc2ed1-e182-4386-894b-91c99a306178.png)

**Nonfunctional**|**Associated Use Case**
-----|-----
The User interface will be responsive and easy to use for Frugal Fabrications users.| All associated with the user
The App will be functional across IOS & Android| All associated with user

### Technology Plan

| **Technology**           | **Experience Rating** 
| ------------------------ |-----------------------
| _Mobile App Technologies_ |         
| `iOS`                      | Tutorial              
| `Android`                  | Tutorial           
| _Application and Web Development_ |
| `React Native` | Small Scale
| _Database Development_ |
| `SQL` | Small Scale

### Technology Risks 

**ID**|**Risk**|**Business Goals**
-----|-----|-----
Technical Risk 1| Low experience developing mobile applications | Medium
Technical Risk 4| Required testing for iOS and Android versions of the application | Low

**Technology Tutorial**

This tutorial will help the team secure the materials input UI against SQL injection attacks. The team has low-medium experience with mobile applications and react native so it is important to learn information regarding security with these technologies. The tutorial describes common SQL injection scripts and how to use placeholders and input validation within input boxes in order to protect against these attacks. 

link: [How to Prevent SQL Injection Attacks in Node.js](https://www.youtube.com/watch?v=vYFZDRraMnw) 

### Nominal Object Points Calculation

Screen|Complexity|Object Points|Notes
-----|-----|-----|-----
UI for the material input|Simple|1|How the app will look when user's input a list of materials
Connection to the database|Medium|2|Creating a connection between the app and the database so we can see the materials the users inputted
_Screen Total_||3|
**3 GL Components**
List Components|1 @ 10|10|Local data store components
**Total Object Points**||13|

### Sprint 1 Architecture

![sprint1](https://user-images.githubusercontent.com/78034122/230964146-9dd4c9d5-9b33-464c-9086-06ae64fb8de0.png)

***

## Sprint Elaboration

### Sprint Object Diagram

![Boundary](https://user-images.githubusercontent.com/78049158/231245434-806fb08b-11c8-4b18-b928-ce4104a1f41e.png)


### Sprint Activity Diagrams
**Use Case Activity Diagram**

![Screenshot from 2023-04-11 12-23-07](https://user-images.githubusercontent.com/78004598/231241455-54d52cb8-2a00-4f1a-bf83-d3dd856a3f1b.png)

**Abuse Case Activity Diagram**

<img width="368" alt="Screenshot 2023-04-12 at 12 56 09 PM" src="https://user-images.githubusercontent.com/76448966/231543292-21a1b40b-821c-43a6-9841-0dfd33058571.png">

elaboration architecture

### Sprint Acceptance Plan

**Functionality Tested**

_User can input a list of materials_

After the completion of Sprint 1, the use case for inputting a list of on-hand materials will be implemented when the following elements are shown to be functional:

* for each material a user has on hand they can input the material name and quantity they have
* after the full list of materials is inputted the user can view the list and it is correct
* the materials UI is simple and easy for first time users to understand
* each input box for the materials input UI is protected against SQL injection attacks
* each input box for the materials input UI correctly sends the information to the database server

***

## Sprint Construction

### Sequence Diagram

<img width="761" alt="Screenshot 2023-04-18 at 12 12 53 PM" src="https://user-images.githubusercontent.com/76448966/232853681-8cd65e86-c502-40e4-9ed5-e40f145a36f4.png">

### Design Pattern: Builder

A project object will be built throughout the process of a user completing a project. The Builder design pattern allows the object to be modified/updated after each step until the project object is completed. At completion, the object will be ready to be added to the database and a post can be made using the information from the project object. 

An outline of how a project object will be built:
1. User material list added to object
2. Generate project ideas based on material list
3. User selects project they will complete
4. Generate instructions for the selected project
5. User completes project and uploads a picture to be saved in the object
6. The object is now complete and the user can post their project with the information available in the object

![Screenshot 2023-04-30 190757](https://user-images.githubusercontent.com/78034122/235382912-32cbebaa-e05f-4b34-aec4-043f3a942f1f.png)


### User Interface Design
![Screenshot from 2023-05-05 09-31-46](https://user-images.githubusercontent.com/78004598/236487435-e7591af8-19d6-43c2-aadb-1aebee14759c.png)

### Data Design
![Screenshot from 2023-05-05 09-43-59](https://user-images.githubusercontent.com/78004598/236490526-dcbc2f81-1bf2-4505-a996-adc0a342f435.png)

### Component and Deployment Design (Decomposition)

![Screenshot from 2023-04-30 18-39-55](https://user-images.githubusercontent.com/78004598/235381432-136d288c-669d-42d7-9b0e-492112a92ade.png)

