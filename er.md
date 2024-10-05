# ER: Requirements Specification Component

>  For Minecraft players seeking to better manage their multiplayer worlds, MineMax is a platform that offers a project management platform catered to the Minecraft community. With the ability to manage their world's activities on multiple scales, be it a measly task or the project it belongs to, players can build healthier and more organised playing spaces for everyone.


## A1: MineMax

>  The MineMax project management website is being developed by a small group of students as a product targeted at groups that wish to better plan and organize their multiplayer Minecraft experience.
>
>  The main goal of the project is the development of a web-based Minecraft project management tool for managing and keeping track of the next projects and tasks to complete and of the players in your world. This is a tool that can be used by a family, a group of friends, or in other settings. After creating an account, you will be able to create a “new world” and set up a group of administrators, which will be responsible for the projects and ensuring that everything runs smoothly, or simply join an existing one.
>
>  This website allows users to better plan their efforts and achievements and understand what is next for them to do by creating projects and attributing tasks, or simply joining them. This way they are avoiding the most common Minecraft problem, which is lack of planning and shortly after, getting bored. This website also allows for an advanced search of new worlds with tags, this feature will help users find a new world that also aims to achieve the same goals as the user so that they can join and make new friends in a world they see fit.
>
>  Users are separated into groups with different permissions. These groups include the administrators, with complete access and modification privileges, and the registered users, with privileges to create and participate in “worlds”. These worlds also have different permissions, a World Administrator, as well as the World Owner, will be able to create new projects and assign members to them, with the owner having a higher control over the administrators. These projects will have Project Leaders who will be tasked with assigning members to the project and ensuring everything runs smoothly. Members participating in projects will be able to create new tasks, assign them as finished, set a due date, among others. Non authenticated users will be able to view public projects that they can participate in after signing up. Only World Owners will be able to delete a world and demote world administrators. Admins will be separated from regular users and won’t participate in normal users activities, but will be able to manage them by creating new accounts, blocking accounts, deleting accounts or worlds, and others.
>
>  The platform will have an adaptive design inspired by Minecraft, allowing users to have a pleasant browsing experience, regardless of the device (desktop, tablet or smartphone) while also having a fun theme. The product will also provide easy navigation and excellent overall user experience and safety.

---

## A2: Actors and User stories

>  The goal of this artefact is to clearly define the groups of actors that will interact with the system, each with their set of permissions and restrictions, as well as what they may want to do with said system through user stories.

### 1\. Actors
<div align="center">
    <img src="uploads/6e7ce44e48d45e3ab9ee8165cecd9c48/image.png">
</div>


| Identifier | Description |
| ---- | ---- |
| User | Generic user that can view public information, such as public worlds and accounts |
| Visitor | Unauthenticated user that can either create an account (sign-up) or sign-in in the system, becoming a member. |
| Member | Authenticated user that can create worlds and projects or join them, complete tasks and comment on them. |
| World Administrator | Authenticated user that can create projects and assign members and leaders to a project. |
| Project Leader | Authenticated user that takes the position of the leader of a project and can create and assign tasks and add members to the project. |
| World Owner | Authenticated user that belongs to the same location as the creator of a world and can create projects and assign members and leaders to a project. |
| Administrator | Authenticated user that is responsible for the management and supervision of users, worlds and projects. |
| OAuth API | OAuth API that can be used as an alternative to register or authenticate into the system. |



### 2\. User Stories

#### 2\.1. User
| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
| US01 | See Home | high | As a User, I want to view the home page, so that I can see the main elements the website has to offer. |
| US02 | See About | medium | As a User, I want to access the about page, so that I can get more insight on the website and its developers. |
| US03 | See Contacts | medium | As a User, I want to access the contacts page, so that I can know how to get in contact with the developers. |
| US04 | Search Worlds | medium | As a User, I want to search and filter the platform, so that I can swiftly find worlds that I am interested in. |
| US05 | Accept Email Invitation | medium | As a User, I want to receive an email invite to a world so that I can join MineMax while also simultaneously joining the world I was invited to. |

#### 2\.2. Visitor
| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
| US06 | Sign-in | high | As a Visitor, I want to authenticate into the system, so that I can further interact with the system. |
| US07 | Sign-up | high | As a Visitor, I want to register myself into the system, so that I can sign-in to my account and have the privileges of a member. |
| US08 | Recover Password | medium | As a Visitor, I want to recover my password so that I can log in even after forgetting my details. |
| US09 | OAuth API Sign-In | low | As a Visitor, I want to authenticate into the system through my Google account, so that I can further interact with the system. |
| US10 | OAuth API Sign-up | low | As a Visitor, I want to register a new account linked to my Google account, so that I do not need to go through the process of creating a new account to use the platform. |



#### 2\.3. Member
| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
| US11 | Logout | high | As a Member, I want to be able to logout of my account so that I can have control over where and when my account is in use. |
| US12 | Create World | high | As a Member, I want to create a world, so that I can better plan and organize my Minecraft multiplayer world. |
| US13 | View My Worlds/Projects | high | As a Member, I want to view the worlds and projects I’m in, so that I can access them with ease. |
| US14 | View Profile | high | As a Member, I want to view my profile, so that I can make sure that it represents me. |
| US15 | Edit Profile | high | As a Member, I want to edit my profile information (picture, bio, …), so that I can keep it updated and relevant. |
| US16 | Create Task | high | As a Member, I want to add a task to a project so that it can be done. |
| US17 | Manage Tasks | high | As a Member, I want to manage a project’s tasks, so that they can be up to date and organized. |
| US18 | View Task Details | high | As a Member, I want to view the details of a task so that I can further understand it and avoid misunderstandings. |
| US19 | Complete an Assigned Task | high | As a Member, I want to mark a task as completed so that the project team knows it has been finished. |
| US20 | Search Tasks | high | As a Member, I want to search for tasks so that I can quickly find those that I am looking for. |
| US21 | Search Projects | high | As a Member, I want to search for projects so that I can quickly find those that I am looking for. |
| US22 | Delete Account | medium | As a Member, I want to delete my account so that I have the option to exit the system if I so choose. |
| US23 | Mark Worlds/Projects as Favorite | medium | As a Member, I want to mark a world or project as favorite, so that I can keep track of the ones I like most. |
| US24 | Assign Tasks | medium | As a Member, I want to assign members to tasks, so that everyone knows who’s doing said task. |
| US25 | Comment on Task | medium | As a Member, I want to comment on a task so that I can express my opinion on it. |
| US26 | Edit Comments | medium | As a Member, I want to edit my comment on a task so I can correct mistakes or delete it. |
| US27 | Leave World/Project | medium | As a Member, I want to leave a world or project so that I am no longer a part of it. |
| US28  | View Project Team | medium | As a Member, I want to view a project’s team so that I know who I’m working with. |
| US29 | View Team Members Profiles | medium | As a Member, I want to view my team members' profiles so that I can get to know their qualities and expertise. |
| US30 | View Notifications | medium | As a Member, I want to be able to see my notifications so that I can keep myself up to date. |
| US31 | Task Assigned Finished Notification | medium | As a Member, I want to be notified whenever a task I’m assigned to gets finished so that if I’m working on various tasks I’ll be up to date easily with all of them. |
| US32 | Task Deadline Notification | medium | As a Member, I want to be notified when the deadline of a task I’m assigned is near, so that I don’t forget what I have to do. |
| US33 | Friend List | low | As a Member, I want to be able to have a friend list and add friends so that I can access their profile easily. |
| US34 | View World Timeline | low | As a Member, I want to view my world timeline so that I can see all the progress we’ve made this far. |
| US35 | Comment on World Forum | low | As a Member, I want to be able to leave a comment on any world forum so that I can discuss with my team our next goals and projects for the world. |
| US36 | Add Tags to my Profile | low | As a Member, I want to add tags to my profile so that others can see what roles I am better suited for when assigning me to projects and tasks. |


#### 2\.4. World Administrator
| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
| US37 | Create Project | high | As a World Administrator, I want to create a new project so that I can better plan and organize an activity in the world. |
| US38 | Delete Project | high | As a World Administrator, I want to delete an existing project so that I can be rid of inappropriate, unused or irrelevant projects. |
| US39 | Assign Project Leader and Members | high | As a World Administrator, I want to assign a leader and members to a project so that they can work on it. |
| US40 | Invite new members | high | As a World Administrator, I want to be able to invite new members so that they can join my world. |
| US41 | Assign new World Administrators | medium | As a World Administrator, I want to assign new world administrators so that they can help me manage the world. |
| US42 | Remove World member | medium | As a World Administrator, I want to remove a member from the world, so that they no longer can participate in it. |
| US43 | New Member Notification | medium | As a World Administrator, I want to be notified whenever a new member accepts an invitation so that I can easily know whenever someone joins my world. |
| US44 | Demote a Project Leader | low | As a World Administrator, I want to demote a project leader from their role so that if they’re doing a bad job or were promoted on accident I can avoid damage to the project. |
| US45 | Add Tags to my World | low | As a World Administrator, I want to add tags to my world so that it can better specify what type of world we’re working on and be easily found on the search bar. |


#### 2\.5. Project Leader
| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
| US46 | Add User to Project | high | As a Project Leader, I want to add a user to the project, so that they can help me develop it. |
| US47 | Assign New Leader | medium | As a Project Leader, I want to assign another leader to the project, so that they can help me manage the project. |
| US48 | Edit Project Details | medium | As a Project Leader, I want to edit a project's details so that I can better specify what is intended to do. |
| US49 | Remove Project Member | medium | As a Project Leader, I want to remove a member from a project so that they can no longer work on it. |
| US50 | Archive Project | medium | As a Project Leader, I want to archive a project so that when it’s done it won’t show up as an active project. |
| US51 | Task Finished Notification | medium | As a Project Leader, I want to be notified whenever a task on the project I’m leading is completed so that I can keep up to date with my project’s status. |
| US52 | Add Tags to Project | low | As a Project Leader, I want to add tags to my project so that participating members know what kind of project this is easily. | 




#### 2\.6. World Owner
| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
| US53 | Pass supreme ownership | medium | As a World Owner, I want to be able to pass my privileges so that I can demit myself from the responsibility and pass it to someone else. |
| US54 | Demote World Administrator | medium | As a World Owner, I want to remove the role of Administrator from a member, so that they no longer have those privileges. |
| US55 | Delete World | low | As a World Owner, I want to be able to delete a world so that unwanted worlds don’t clutter my profile. |




#### 2\.7. Administrator
| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
| US56 | Browse Users | high | As an Administrator, I want to browse users so that I can make sure all of them have an appropriate name and behaviour. |
| US57 | Edit Users | high | As an Administrator, I want to be able to edit user accounts so that I can correct false/inappropriate information. |
| US58 | Create Users | high | As an Administrator, I want to create accounts directly so that I can send ready-made credentials to users. |
| US59 | Browse Worlds | medium | As an Administrator, I want to browse worlds so that I can make sure all of them are appropriate. |
| US60 | View World Details | medium | As an Administrator, I want to view world details so that I can make sure all of them are appropriate. |
| US61 | Block Users | medium | As an Administrator, I want to be able to block users so that members who are being inappropriate or harassing others stop. |
| US62 | Unblock Users | medium | As an Administrator, I want to be able to unblock users so that members who were wrongly blocked or show potential for improvement can come back to the platform. |
| US63 | Delete User Accounts | medium | As an Administrator, I want to be able to delete accounts so that they can no longer be used. |
| US64 | Delete Worlds | medium | As an Administrator, I want to be able to delete worlds so that I can delete inappropriate ones. |


### 3\. Supplementary Requirements


#### 3\.1. Business rules
| Identifier | Name | Description |
| ------ | ------ | ------ |
| BR01 | Ownership | There may only be one World Owner per world. World Owners may transfer ownership anytime. |
| BR02 | Deletion | On the deletion of a User, if he has ownership of a world, he must transfer ownership, otherwise both his account and his owned worlds will be deleted. He will also be deleted from all the worlds, projects and tasks he was once in, and any shared data he had will be kept anonymously. <br> On the deletion of a World, all of its projects and tasks shall also be deleted. On the deletion of a project, all of its tasks must be deleted. |
| BR03 | Interacting with oneself | Project Leaders and World Administrators can comment on their own respective projects and worlds. <br> Members can comment on their own comments. |
| BR04 | Task dates | A task’s deadline must not be prior to the date of its creation. |
| BR05 | Administrator Isolation | Administrator accounts are independent from user accounts, meaning they can’t participate in worlds and their respective projects. |


#### 3\.2. Technical requirements
| Identifier | Name | Description |
| ------ | ------ | ------ |
| TR01 | Availability | This website must be always available, except in cases of technical failure which should be fixed as soon as possible. |
| TR02 | Accessibility | This website should be available for every gamer regardless of their age, browser setup, and physical condition. |
| **<mark>TR03</mark>** | **<mark>Usability</mark>** | **<mark>The website should be simple and easy to use. <br> MineMax is designed to be used by people who like to organise their work in their playing sessions or simply lovers of minecraft, to simplify and enhance their experience with the gameplay. Accessible to all ages.</mark>** |
| TR04 | Performance | The website should have response times shorter than 2s to ensure the user's attention. |
| **<mark>TR05</mark>** | **<mark>Web application</mark>** | **<mark>This website should be implemented as a web application with dynamic and interactive pages using technologies such as HTML5, JavaScript, CSS3 and PHP. <br> It is crucial that the user can access the website anywhere at any time without the need to install anything.</mark>** |
| **<mark>TR06</mark>** | **<mark>Portability</mark>** | **<mark>As Minecraft is a game that is present on multiple platforms, it should be a responsive webpage that is present on multiple platforms as well such as PC, console and any mobile platform (android, ios) that has browsing capabilities so the user can access it on one device while playing.</mark>** |
| TR07 | Database | Newer versions of PostgreSQL database management system must be used to ensure that the application uses technologies up to date. |
| TR08 | Security | The website shall protect information from unauthorised access through the use of an authentication and verification system. |
| TR09 | Robustness | This website must have the ability to respond to runtime errors appropriately as to not halt all execution in case of one such error. |
| TR10 | Scalability | This website must be prepared to deal with any kind of growth regarding the user base and concurrent use of the web app. |
| TR11 | Ethics | This website must respect the ethical principles in its development , respecting privacy and asking for any kind of authorization before proceeding to collect any kind of data without warning. |
| TR12 | User Safety | Since Minecraft has a young playerbase, the website must protect its user base against any kind of discrimination, harassment or hate, moderating World’s names and forum’s messages with proper censorship measures. |


#### 3\.3. Restrictions
| Identifier | Name | Description |
| ------ | ------ | ------ |
| C01 | Deadline | The system should be ready to be used by the deadline. |




---

## A3: Information Architecture

>  The goal of this artefact is to provide aspects of the structural design of the application’s information environments. It identifies the main sources of information present on the application and the pathways that connect them, as well as provide some initial structural perspective of what the application will look like.


### 1\. Sitemap

<div align="center">
    <img src="uploads/2df983474dd3536de4173ffd958be2c5/image.png">
</div>

### 2\. Wireframes

### UI01: Home Page
<div align="center">
    <img src="uploads/7ec1307ed4d843d3776536ad61b066d8/image.png">
</div>

### UI12: World Page
<div align="center">
    <img src="uploads/7f8ed0aa6f18c096413d6eb922aab555/image.png">
</div>

### UI01: Menu and Notification Area
<div align="center">
    <img src="uploads/44c1509342c840de9e54643f998c128e/image.png">
</div>

### UI14: Project Page
<div align="center">
    <img src="uploads/d232b9728f687303950b07cf326cfa70/image.png">
</div>

### UI16: Task Details Page
<div align="center">
    <img src="uploads/1b5a267e95b444e4f35c61fafea99d63/image.png">
</div>

### UI04: Member Profile Page
<div align="center">
    <img src="uploads/dab915fc7d339b28e5ef04b94de2441a/image.png">
</div>

## Revision history

No changes made to the document yet , 1/10/2023

---

GROUP2314, 30/09/2023

* Afonso Osorio, [up202108700@fe.up.pt](mailto:up202108700@fe.up.pt)
* HaoChang Fu, [up202108730@fe.up.pt](mailto:up202108730@fe.up.pt)
* Isabel Moutinho, [up202108767@fe.up.pt](mailto:up202108767@fe.up.pt) (editor)
* Tiago Cruz, [up202108810@fe.up.pt](mailto:up202108810@fe.up.pt)
