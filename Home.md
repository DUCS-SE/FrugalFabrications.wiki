# Frugal Fabrications

## Project Startup and System Inception

### Application Problem Solution

Frugal Fabrications helps you by taking the materials that you have lying around and turning them into something that you can use or sell. This way, you no longer have to worry about things that you don't want just piling up around you.

### Requirements Model

![use-case-diagram](https://user-images.githubusercontent.com/78004598/220691112-08d24bb5-a676-452e-b069-c16863d58f61.png)

The system requirement descriptions are listed under the user stories section under the projects tab.



### Technology Plan

| **Technology**           | **Experience Rating** 
| ------------------------ |-----------------------
| _Mobile App Technologies_ |         
| `iOS`                      | Tutorial              
| `Android`                  | Tutorial                 
| _Project Searching Tool_ |                       
| `Machine Learning Techniques` | Tutorial
| `Artificial Intelligence Tools`| None
| _Application and Web Development_ |              
| `Java`| Tutorial
| `HTML`| Small Scale
| `Javascript`| Small Scale
| `JQuery Mobile`| None
| `Bootstrap Framework` | Small Scale                      
| _Database Development_   |                       
| `SQL` | Small Scale
| `MongoDB`| Small Scale
| _Web Server Scripting_ |
| `PHP` | Tutorial
| `Microsoft ASP .NET` | None                 

### Business Goals

|Goal|ID|
|----------|----------|
|Create a market for the tool used to provide project ideas.|BG_1|
|Profit on a portion from the transaction of projects being bought and sold between users on the application.|BG_2|
|Provide advertisement opportunities for companies that sell the tools or extra materials needed to make certain projects.|BG_3|
|Expand the user base by providing a motivating, interactive, and user-friendly social media outlet to increase market share.|BG_4|

### Business Risks

Risk|Likelihood|Severity|Impact|ID
--------|-|-|-|----------
Application has to grow enough until the user can find enough users around him ready to interact with him (selling, buying, commenting, posting)|M|H|H|BR_1
The app being oversimplified or not simple enough could miss a large number of potential users|L|L|L|BR_2
Some users will use the platform for nefarious reasons or try to deliberately exploit bugs or defects|L|M|M|BR_3
The payment interface has to seem easy and intuitive so that the user is less likely to change their mind when buying.|L|M|L|BR_4
Lack of verified contractors leads to lack of input on help pages|M|L|L|BR_5
People injuring themselves while following our instructions|M|L|L|BR_6

### Technical Risks

Risk|Likelihood|ID
------|-|-|
Low experience developing mobile applications|H|TR_1
Developing a method for creating an efficient and effective searching tool|VH|TR_2
Limited time for developers due to class schedule|M|TR_3
Required testing for iOS and Android versions of the application|H|TR_4
Maintaining and securing the server|M|TR_5

### Risk Analysis

Business Goal|Business Goal ID|Business Risk|Business Risk ID|Technical Risk|Technical Risk ID
-----|-----|-----|-----|-----|-----
Create a market for the tool used to provide project ideas.|BG_1|<ul><li>If the product doesn't gather enough people, then the product won't be able to expand the number of ideas and it won't know how well its recommendations work.</li><li>Depending on the formatting of the app, the UI being too simple or too complex could drive away users due to its overcomplicated design or its simple design not gaining people's attention.</li></ul>|<ul><li>BR_1</li><li>BR_2</li></ul>|<ul><li>The search tool that is used has to be good enough to bring people in.</li><li>The development time will take a while due to us all being students so updates will be spread over long periods of time</li></ul>|<ul><li>TR_2</li><li>TR_3</li></ul>
Profit on a portion from the transaction of projects being bought and sold between users on the application|BG_2|- If the product fails to gather enough users, then the profits will be too little. The payment interface is not intuitive enough and some customers change their minds through the process. A bad reputation for the safety of users' payment information can also lead to the same outcome. |BR_1 BR_4|Limited time for developers due to class schedule leads the priority to be put on other more important issues on the app. If maintaining and securing the server is not done correctly, some users' payment information could leak and threaten users. |TR_3 TR_5
The third business goal that has been established is providing advertisement opportunities for companies that sell tools or extra materials for projects.|BG_3|The risks associated with this goal is that the application would need to have a large enough audience interacting on an almost daily amount. This could be ranging from buying and selling products to posting about them. If there isn't a large audience then it would be almost impossible for advertisement to be impactful. Also, the application could be too complicated or too simple for users that could lead to a decrease in the user base. This also would make it difficult for advertisement to have a positive impact on the application.|BR_1 BR_2|The technical risks associated to this business goal would be that we as the developers have low experience developing mobile apps. This is straight forward as to why this would be a risk, we would need to develop a better understanding on how to develop mobile apps that way the app reaches the biggest fanbase possible as well as making sure the app is secured. Another technical risk would be limited time for developers due to their class schedule. If the developers have limited time, then it would create situations in which the app would not reach its full potential and mistakes could be made due to the developers rushing to create the app. The final risk associated with business goal three would be maintaining and securing the server. Since advertisement is the goal, the server needs to be secure so that any attacks could not advertise anything false, offensive, etc.|TR_1 TR_3 TR_5
The fourth business goal is to expand the application to include a social media/forum for users to post projects and interact with others for ideas, advice and motivation to create more projects. |BG_4|The risks associated with this goal include the security measures required to protect user information as they create accounts, make posts, and interact with other user's posts. We will also need to have a strong user-base for the social media aspect to have a strong impact on user's ability to find advice and project ideas. |BR_1 BR_3 BR_4 BR_5 BR_6|Technical risks include implementing data protection for user information and making it secure enough for the platform to be trusted. |TR_2 TR_3 TR_4 TR_5

### Security Goals

1. User credentials are secured and completely private. The information will not be shared with any other company or third party.
2. Financial information is secured as well as safe from theft.
3. Camera usage will remain private.
4. User preferences (favorite items, searches, saved crafts) are stored only to improve accuracy.
5. App data will be encrypted while being transferred in any way.

### Effort Estimate

3GL Components:
1. UI for users logging in and signing up.
2. UI for the material list.
3. UI for making a post.
4. UI for browsing other user posts.
5. A function to write to the AI.
6. A function to handle the response from the AI.

PRODuctivity: High = 25

Screen|Complexity|Obj Points|Notes
-----|-|-|-----
Browse Project Ideas|Medium|2| 
Create a Frugal Fabrications Account|Simple|1| Simple area to create an account
Log into Existing Account|Simple|1| Simple area to log in to account
Access Project Instructions|Medium|2| 
Post Completed Projects|Simple|1| Multiples components: one to upload pictures, one to title the project, one to give the instructions, one to post a description, and another one to rate the difficulty.
Browse Other User's Projects|Simple|1| Screen will be composed of projects' thumbnails with a small description and user will be able to scroll vertically
Interact with Other User's Projects|Simple|1| The page will let the user click on three buttons located at the bottom of the thumbnails: one to comment, one to add a like and one to share. 
Communicate with Contractors for Advice/Sourcing|Simple|1| The page will always have an area dedicated to start a chat with a Contractor
Sell Projects|Difficult|3| Built-in module (Paypal)
Edit Profile Page|Simple|1| Simple page to edit a profile, will update it once the user saves it
Buy Projects|Difficult|3| Built-in module (Paypal)
Become a Certified Contractor|Simple|1|
Provide Assistance to Users|Simple|1| Use of a chat built-in
Edit\Delete Completed Projects|Simple|1| Simple option to edit/Delete 
Edit a User's Profile|Simple|1|
Monitor the Interaction with Others|Simple|1|

22 Object Points from the Screens (No Reports)<br>
60 Object Points from the 3GL<br>
82 Overall Object Points<br>

PM = (82*(1-0/100))/25<br>
PM = 3.28<br>


### Initial Project Architecture

![initial-arch-diagram](https://user-images.githubusercontent.com/78004598/229991930-767d9a36-6016-46d2-97f3-112d20ea4185.png)

