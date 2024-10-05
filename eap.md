# **EAP:  Architecture Specification and Prototype**

> For Minecraft players seeking to better manage their multiplayer worlds, MineMax is a platform that offers a project management platform catered to the Minecraft community. With the ability to manage their world's activities on multiple scales, be it a measly task or the project it belongs to, players can build healthier and more organized playing spaces for everyone.

## A7: Web Resources Specification

> This artifact goes over the web application’s architecture, presenting an identification and description of each resource and conditions of access on them.

### 1. Overview

> This section identifies the modules for the application and the features they encompass.


|                                                                 |                                                                                                                                                                                                                                                                                                   |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **M01: Authentication, Individual Profile and user management** | Web resources related to user authentication and their profile management. Features include: Login/logout, register, account recovery, view/edit profile and viewing users.                                                                                                                       |
| **M02: Worlds**                                                 | Web resources related to world management. Includes features such as: Create/delete/view/edit world and its timeline, and management of members of a world.                                                                                                                                       |
| **M03: Projects**                                               | Web resources related to management of projects. Main features: Creation/deletion/view/edit project, management of members related to project, creat                                                                                                                                              |
| **M04: Tasks**                                                  | Web resources related to a Task. Includes features such as: Creation, deletion, viewing and editing of a task, assignment of a task to a member on a task, change of priority, status and effort.                                                                                                 |
| **M05: Administration and Static Pages**                        | Web resources related to Administration such as creation, deletion and editing of a user, view and search users, block and unblock users. Browse and view world details, deletion of a world. Web resources with static content that are associated with this module are faq, about and contacts. |
| **M06: Search**                                                 | Web resources associated to the search component                                                                                                                                                                                                                                                  |**


### 2. Permissions

> This section defines permissions allowed for each type of user on various modules.
  
|          |                    |                                                                                  |
| -------- | ------------------ | -------------------------------------------------------------------------------- |
| **VIS**  | **Visitor**        | Read only users.                                                                 |
| **MBR**  | **Member**         | Authenticated users with the most basic permissions.                             |
| **WMBR** | **World Member**   | Member of a world and has the most basic permissions inside a world.             |
| **WOWN** | **World Owner**    | Owner of a world and has most permission related to the management of a world.   |
| **WADM** | **World Admin**    | Similar to World Owner, but can’t delete the world.                              |
| **PLDR** | **Project Leader** | Leader of a world’s project that has all permissions related to a project.       |
| **PMBR** | **Project Member** | Member of a world’s project and has the most basic permissions inside a project. |
| **ASS**  | **Assignee**       | Member assigned to a task.                                                       |
| **ADM**  | **Admin**          | Manager of the application who has the most permissions on any module            |
| **BLK**  | **Blocked**        | Member without any permission.                                                   |**


### 3. OpenAPI Specification

> This section includes specifications for the API using OpenApi. It is presented in YAML.The source code for these specifications can also be found in the.
> [project’s repository](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2314/-/blob/main/api/a7_openapi.yaml).


```yaml
openapi: 3.0.0
info:
  version: '1.0'
  title: 'LBAW MineMax Web API'
  description: 'Web Resources Specification (A7) for MineMax'


servers:
  - url: http://lbaw.fe.up.pt
    description: Production server


externalDocs:
  description: Find more info here.
  url: https://git.fe.up.pt/lbaw/lbaw2324/lbaw2314


tags:
  - name: 'M01: Authentication, Individual Profile and User Management'
  - name: 'M02: Worlds'
  - name: 'M03: Projects'
  - name: 'M04: Tasks'
  - name: 'M05: Administration and Static Pages'
  - name: 'M06: Search'


paths:
  /login:
    post:
      operationId: R101
      summary: 'R101: Login Action'
      description: 'Handles the login form submission information. Access: VIS'
      tags:
        - 'M01: Authentication, Individual Profile and User Management'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                username:
                  type: string
                email:
                  type: string
                password:
                  type: string
              required:
                - username
                - password
      responses:
        '302':
          description: 'Redirect after handling login.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful login. Redirect to the home page.'
                  value: '/'
                302Failure:
                  description: 'Failed login. Stay inside the login form.'
                  value: '/login'


    get:
      operationId: R102
      summary: 'R102: User login form'
      description: 'Shows the login form. Access: VIS'
      tags:
        - 'M01: Authentication, Individual Profile and User Management'
      responses:
        '200':
          description: 'Authentication Form'
          content:
            text/html:
              schema:
                type: string
                format: html


  /logout:
    post:
      operationId: R103
      summary: 'R103: Logout Action'
      description: 'Logout the current authenticated user. Access: MBR, ADM, BLK'
      tags:
        - 'M01: Authentication, Individual Profile and User Management'
      responses:
        '302':
          description: 'Redirect after handling logout.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful logout. Redirect to the home page.'
                  value: '/home'


  /register:
    get:
      operationId: R104
      summary: 'R104: Get Register Form'
      description: 'Shows the registration form. Access: VIS,ADM'
      tags:
        - 'M01: Authentication, Individual Profile and User Management'
      responses:
        '200':
          description: 'Registration Form'
          content:
            text/html:
              schema:
                type: string


    post:
      operationId: R105
      summary: 'R105: Register Action'
      description: 'Sign-up the current user as a member. Access: VIS,ADM'
      tags:
        - 'M01: Authentication, Individual Profile and User Management'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                username:
                  type: string
                email:
                  type: string
                password:
                  type: string
                login:
                  type: boolean
                member:
                  type: boolean
                name:
                  type: string
              required:
                - username
                - email
                - password
      responses:
        '302':
          description: 'Redirect after signing-up'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful sign-up. Redirect to main page.'
                  value: '/home'
                302Failure:
                  description: 'Failed. Redirect to sign-up form.'
                  value: '/sign-up'
  /members/{username}:
    get:
      operationId: R106
      summary: 'R106: Get User Profile'
      description: 'Shows the profile of the user with the given id. Access: VIS'
      tags:
        - 'M01: Authentication, Individual Profile and User Management'
      parameters:
        - name: username
          in: path
          description: 'Username'
          required: true
          schema:
            type: string
      responses:
        '200':
          description: 'User profile page'
          content:
            text/html:
              schema:
                type: string
                format: html
        '404':
          description: 'User not found'
          content:
            text/html:
              schema:
                type: string
                format: html


  /api/members/{id}:
    put:
      operationId: R107
      summary: 'R107: Update Member Profile Action'
      description: 'Updates a member''s profile information. Access: MBR,ADM'
      tags:
        - 'M01: Authentication, Individual Profile and User Management'
      parameters:
        - name: id
          in: path
          description: 'User ID'
          required: true
          schema:
            type: integer
            minimum: 1
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                old_password:
                  type: string
                username:
                  type: string
                password:
                  type: string
                birthday:
                  type: string
                name:
                  type: string
                description:
                  type: string
                email:
                  type: string
                  format: email
              required:
                - old_password
                - username
                - birthday
                - name
                - description
                - email
      responses:
        '302':
          description: 'Redirect after editing profile.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Profile edited successfully.'
                  value: '/members/{username}'
                302Failure:
                  description: 'Old password does not match records.'
                  value: '/members/{username}'


  /members/{id}:
    delete:
      operationId: R109
      summary: 'R109: Delete Member Profile Action'
      description: 'Deletes a member profile. Access: MBR, ADM'
      tags:
        - 'M01: Authentication, Individual Profile and User Management'
      parameters:
        - name: id
          in: path
          required: true
          description: 'User ID'
          schema:
            type: integer
            minimum: 1
      responses:
        '302':
          description: 'Redirect after deletion attempt.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Profile deleted successfully.'
                  value: '/'
        '403':
          description: 'Action not authorized.'
          content:
            text/html:
              schema:
                type: string
                format: html


  /myworlds:
    get:
      operationId: R201
      summary: 'R201: List Member Worlds'
      description: 'List current member''s worlds. Access: MBR'
      tags:
        - 'M02: Worlds'
      responses:
        '200':
          description: 'Page with member''s worlds.'
          content:
            text/html:
              schema:
                type: string
                format: html
        '403':
          description: 'Action not authorized.'
          content:
            text/html:
              schema:
                type: string
                format: html


  /worlds/{id}:
    get:
      operationId: R202
      summary: 'R202: View World'
      description: 'View a world. Access: VIS'
      tags:
        - 'M02: Worlds'
      parameters:
        - name: id
          in: path
          description: 'World ID'
          schema:
            type: integer
            minimum: 1
          required: true
      responses:
        '200':
          description: 'World page'
          content:
            text/html:
              schema:
                type: string
                format: html
        '404':
          description: 'Page not found'
          content:
            text/html:
              schema:
                type: string
                format: html
  /worlds:
    post:
      operationId: R203
      summary: 'R203: Create World Action'
      description: 'Creates a world. Access: MBR'
      tags:
        - 'M02: Worlds'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                description:
                  type: string
                picture:
                  type: string
              required:
                - name
                - description
      responses:
        '302':
          description: 'Redirect after world creation'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'World created'
                  value: '/worlds/{id}'
                302Failure:
                  description: 'World creation failed. Back to user''s worlds'
                  value: '/myworlds'


  /api/worlds/{id}/{username}:
    post:
      operationId: R204
      summary: 'R204: Add member to world action'
      description: 'Adds a member to a given world. Access: WADM'
      tags:
        - 'M02: Worlds'
      parameters:
        - name: id
          in: path
          description: 'World ID'
          schema:
            type: integer
            minimum: 1
          required: true
        - name: username
          in: path
          description: 'Username of member to be added'
          schema:
            type: string
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                type:
                  type: boolean
              required:
                - type
      responses:
        '200':
          description: 'Data of added member'
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: integer
                    minimum: 1
                  username:
                    type: string
                  email:
                    type: string
                    format: email
                  is_admin:
                    type: boolean
                  description:
                    type: string
  /worlds/{id}/comment:
    post:
      operationId: R205
      summary: 'R205: Post a comment on a world action'
      description: 'Post a comment on a world. Access: WMBR'
      tags:
        - 'M02: Worlds'
      parameters:
        - name: id
          in: path
          description: 'World ID'
          schema:
            type: integer
            minimum: 1
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                text:
                  type: string
                member_id:
                  type: integer
                  minimum: 1
              required:
                - text
                - member_id
      responses:
        '302':
          description: 'Redirect after comment creation.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Comment posted.'
                  value: 'worlds/{id}#comments'
                302Failure:
                  description: 'Error in comment creation.'
                  value: 'worlds/{id}#comments'


  /projects/{id}:
    get:
      operationId: R301
      summary: 'R301: View a project.'
      description: 'View a project. Access: VIS'
      tags:
        - 'M03: Projects'
      parameters:
        - name: id
          in: path
          description: 'Project ID'
          schema:
            type: integer
            minimum: 1
          required: true
      responses:
        '200':
          description: 'Project page'
          content:
            text/html:
              schema:
                type: string
                format: html
        '404':
          description: 'Page not found'
          content:
            text/html:
              schema:
                type: string
                format: html


    delete:
      operationId: R302
      summary: 'R302: Delete a project action'
      description: 'Delete a project. Access: WADM'
      tags:
        - 'M03: Projects'
      parameters:
        - name: id
          in: path
          description: 'Project ID'
          schema:
            type: integer
            minimum: 1
          required: true
      responses:
        '302':
          description: 'Redirect after project deletion.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Project deleted'
                  value: '/worlds/{world_id}'
                302Failure:
                  description: 'Error in project deletion'
                  value: '/projects/{id}'
        '403':
          description: 'Action not authorized'
          content:
            text/html:
              schema:
                type: string
                format: html


  /projects:
    post:
      operationId: R303
      summary: 'R303: Create Project Action'
      description: 'Creates a project. Access: WADM'
      tags:
        - 'M03: Projects'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                description:
                  type: string
                world_id:
                  type: integer
                  minimum: 1
                picture:
                  type: string
              required:
                - name
                - description
                - world_id
      responses:
        '302':
          description: 'Redirect after project creation.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Project created'
                  value: '/projects/{id}'
                302Failure:
                  description: 'Failure in project creation. Back to form'
                  value: '/worlds/{id}/create-project'
        '403':
          description: 'Action not authorized'
          content:
            text/html:
              schema:
                type: string
                format: html


  /api/projects/{id}/{username}:
    post:
      operationId: R304
      summary: 'R304: Add member to project action'
      description: 'Adds a member to a given project. Access: WADM, PLDR'
      tags:
        - 'M03: Projects'
      parameters:
        - name: id
          in: path
          description: 'Project ID'
          schema:
            type: integer
            minimum: 1
          required: true
        - name: username
          in: path
          description: 'Username of member to be added'
          schema:
            type: string
            enum: ['Member', 'Project Leader']
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                type:
                  type: boolean
              required:
                - type
      responses:
        '200':
          description: 'Data of added member'
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: boolean
                  id:
                    type: integer
                    minimum: 1
                  username:
                    type: string
                  email:
                    type: string
                  description:
                    type: string
  /tasks/{id}:
    get:
      operationId: R401
      summary: 'R401: Task Page'
      description: 'View a task page. Access: MBR, ADM'
      tags:
        - 'M04: Tasks'
      parameters:
        - name: id
          in: path
          description: 'Task ID'
          schema:
            type: string
          required: true
      responses:
        '200':
          description: 'Task page'
          content:
            text/html:
              schema:
                type: string
                format: html
        '403':
          description: 'Action not authorized'
          content:
            text/html:
              schema:
                type: string
                format: html
        '404':
          description: 'Page not found'
          content:
            text/html:
              schema:
                type: string
                format: html


    post:
      operationId: R402
      summary: 'R402: Edit Task Action'
      description: 'Edits a given task details. Access: PMBR'
      tags:
        - 'M04: Tasks'
      parameters:
        - name: id
          in: path
          description: 'Task ID'
          schema:
            type: string
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                title:
                  type: string
                description:
                  type: string
                status:
                  type: string
                  enum: ['BackLog', 'Upcoming', 'In Progress', 'Finalizing', 'Done']
                due_at:
                  type: string
                effort:
                  type: integer
                priority:
                  type: string
      responses:
        '302':
          description: 'Redirect after task creation'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Task edited'
                  value: '/tasks/{id}'
                302Failure:
                  description: 'Failure in task editing'
                  value: '/tasks/{id}'
        '403':
          description: 'Action not authorized'
          content:
            text/html:
              schema:
                type: string
                format: html


  /tasks/create:
    post:
      operationId: R403
      summary: 'R403 Create Task Action'
      description: 'Task creation. Access: PMBR'
      tags:
        - 'M04: Tasks'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                title:
                  type: string
                description:
                  type: string
                status:
                  type: string
                  enum: ['BackLog', 'Upcoming', 'In Progress', 'Finalizing', 'Done']
                due_at:
                  type: string
                effort:
                  type: integer
                priority:
                  type: string
                project_id:
                  type: integer
                  minimum: 1
      responses:
        '302':
          description: 'Redirect after task creation'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Task created'
                  value: '/tasks/{id}'
                302Failure:
                  description: 'Error in task creation'
                  value: '/projects/{project-id}'
        '403':
          description: 'Action not authorized'
          content:
            text/html:
              schema:
                type: string
                format: html
  /myprojects:
    get:
      operationId: R305
      summary: 'R305: List Projects'
      description: 'List all projects of a member. Access: MBR'
      tags:
        - 'M03: Projects'
      responses:
        '200':
          description: 'Page with member projects'
          content:
            text/html:
              schema:
                type: string
                format: html
        '404':
          description: 'Projects not found'
          content:
            text/html:
              schema:
                type: string
                format: html


  /api/tasks/{id}/{username}:
    post:
      operationId: R404
      summary: 'R404: Assign Task Action'
      description: 'Assigns a task to a member of a project. Access: PLDR,ASS,WADM'
      tags:
        - 'M04: Tasks'
      parameters:
        - name: id
          in: path
          description: 'Task id'
          required: true
          schema:
            type: integer
            minimum: 1
        - name: username
          in: path
          description: 'Username'
          required: true
          schema:
            type: string
      responses:
        '200':
          description: 'Task page'
          content:
            text/html:
              schema:
                type: string
                format: html
        '404':
          description: 'Task not found'
          content:
            text/html:
              schema:
                type: string
                format: html
  /api/project/{id}/tasks:
    get:
      operationId: R306
      summary: 'R306: Search project tasks'
      description: 'Search tasks that belong to a project. Access: MBR,VIS'
      tags:
        - 'M03: Projects'
      parameters:
        - in: query
          name: search
          description: Text to search the tasks by fts
          schema:
            type: string
          required: false
        - in: path
          name: id
          description: Task ID
          required: true
          schema:
            type: integer
            minimum: 1
      responses:
        '200':
          description: 'List of Tasks'
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    title:
                      type: string
                    description:
                      type: string
                    due_at:
                      type: string
                    status:
                      type: string
                    effort:
                      type: integer
                    priority:
                      type: string
                  example:
                    - id: 1
                      title: Feed pigs
                      description: Dar comida aos porcos
                      due_at: 15/12/2019
                      status: Done
                      effort: 2
                      priority: minimal
                    - id: 2
                      title: Xmas tree
                      description: Construir uma árvore de natal
                      due_at: 22/12/2019
                      status: Done
                      effort: 5
                      priority: maximal
        '204':
          description: 'No content'
          content:
            text/html:
              schema:
                type: string
                format: html


  /api/worlds/{id}/projects:
    get:
      operationId: R206
      summary: 'R206: Search World Projects'
      description: 'Search projects that belong to a world. Access: MBR,VIS'
      tags:
        - 'M02: Worlds'
      parameters:
        - in: query
          name: search
          description: Text to search the projects by fts
          schema:
            type: string
          required: false
        - in: path
          name: id
          description: World ID
          required: true
          schema:
            type: integer
            minimum: 1
      responses:
        '200':
          description: 'List of Projects'
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    title:
                      type: string
                    description:
                      type: string
                    due_at:
                      type: string
                    status:
                      type: string
                    effort:
                      type: integer
                    priority:
                      type: string
                  example:
                    - id: 1
                      title: Feed pigs
                      description: Dar comida aos porcos
                      due_at: 15/12/2019
                      status: Done
                      effort: 2
                      priority: minimal
                    - id: 2
                      title: Xmas tree
                      description: Construir uma árvore de natal
                      due_at: 22/12/2019
                      status: Done
                      effort: 5
                      priority: maximal
        '204':
          description: 'No content'
          content:
            text/html:
              schema:
                type: string
                format: html              
  /mytasks:
    get:
      operationId: R405
      summary: 'R405: Current User Tasks'
      description: 'Show tasks of a user. Access: MBR,WOWN,WADM,WMBR'
      tags:
        - 'M04: Tasks'
      responses:
        '200':
          description: 'List of Tasks'
          content:
            text/html:
              schema:
                type: string
                format: html
        '204':
          description: 'No content'
          content:
            text/html:
              schema:
                type: string
                format: html


  /search:
    get:
      operationId: R601
      summary: 'R601: Search Page'
      description: 'Searches for all worlds and users and the user own projects and tasks. Access: MBR'
      tags:
        - 'M09: Search'
      parameters:
        - in: query
          name: anything
          description: Text to search anything by fts
          schema:
            type: string
          required: false
      responses:
        '200':
          description: 'Page with search results'
          content:
            text/html:
              schema:
                type: string
                format: html
        '204':
          description: 'No content'
          content:
            text/html:
              schema:
                type: string
                format: html


  /create-world:
    get:
      operationId: R207
      summary: 'R207: World Creation Form'
      description: 'Get the forms for the creation of a new world. Access: MBR'
      tags:
        - 'M02: Worlds'
      parameters:
        - in: query
          name: name
          description: Name to give to the world
          schema:
            type: string
          required: true
        - in: query
          name: description
          description: Description of a world
          schema:
            type: string
          required: false
      responses:
        '302':
          description: 'Redirect after world creation.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'World created'
                  value: '/worlds/{world_id}'
                302Failure:
                  description: 'Error in world creation'
                  value: '/create-world'
  /worlds/{id}/create-project:
    get:
      operationId: R208
      summary: 'R208: Create Project Form'
      description: 'Get the forms to create a new project inside a world. Access: WOWN,WADM'
      tags:
        - 'M02: Worlds'
      parameters:
        - in: path
          name: id
          description: World ID
          schema:
            type: integer
          required: true
      responses:
        '200':
          description: 'Page with project creation form'
          content:
            text/html:
              schema:
                type: string
                format: html


  /admin:
    get:
      operationId: R501
      summary: 'R501: List Members'
      description: 'Lists the members in a page for admin operations. Access: ADM'
      tags:
        - 'M05: Administration and Static Pages'
      parameters:
        - in: query
          name: search
          description: name or email of the member admin wants to edit
          schema:
            type: string
          required: true
      responses:
        '200':
          description: 'Page with the search results'
          content:
            text/html:
              schema:
                type: string
                format: html


  /members/{username}/edit:
    get:
      operationId: R108
      summary: 'R108: Profile Edit Page Form'
      description: 'Shows the edit profile page of a member. Access: MBR'
      tags:
        - 'M01: Authentication, Individual Profile and user management'
      parameters:
        - in: path
          name: username
          description: username of the authenticated user
          schema:
            type: string
          required: true
      responses:
        '200':
          description: 'Page with the Edit profile form'
          content:
            text/html:
              schema:
                type: string
                format: html
        '404':
          description: 'Abort case admin'
  /api/projects/{id}/tags/create:
    post:
      operationId: R307
      summary: 'R307: Create Project Tag Action'
      description: 'Creates a new tag for a project. Access: PLDR, PMBR'
      tags:
        - 'M03: Projects'
      parameters:
        - in: path
          name: id
          description: Project ID
          schema:
            type: string
          required: true
        - in: query
          name: tagName
          description: tagName given
          schema:
            type: string
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                project_id:
                  type: string
                tagName:
                  type: string
              required:
                - tagName
      responses:
        '200':
          description: 'Created Tag Name'
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: boolean
                  tagName:
                    type: string
                required:
                  - error
                  - tagName
              example:
                error: false
                tagName: gold


  /tasks/{id}/comment:
    post:
      operationId: R406
      summary: 'R406: Create Task Comment Action'
      description: 'Creates a comment inside a given task. Access: PLDR, ASS, ADM'
      tags:
        - 'M04: Tasks'
      parameters:
        - in: path
          name: id
          description: Task ID
          schema:
            type: string
          required: true
        - in: query
          name: text
          description: Comment text
          schema:
            type: string
          required: true
        - in: query
          name: member
          description: memberID
          schema:
            type: string
          required: true
      responses:
        '302':
          description: 'Redirect to task page after posting comment.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Comment added'
                  value: '/tasks/{id}'
                302Failure:
                  description: 'Error in posting comment'
                  value: '/task/{id}'
                        
```

---


## A8: Vertical prototype

> This artifact lists the features and web resources implemented in the vertical prototype.

### 1. Implemented Features

#### 1.1. Implemented User Stories


|                |                                   |              |                                                                                                                                                      |
| :------------: | :-------------------------------: | :----------: | :--------------------------------------------------------------------------------------------------------------------------------------------------: |
| **Identifier** |              **Name**             | **Priority** |                                                                    **Description**                                                                   |
|    **US01**    |              See Home             |     high     |                       As a _User_, I want to view the home page, so that I can see the main elements the website has to offer.                       |
|    **US04**    |            SearchWorlds           |    medium    |                   As a _User_, I want to search and filter the platform, so that I can swiftly find worlds that I am interested in.                  |
|    **US06**    |              Sign-in              |     high     |                        As a _Visitor_, I want to authenticate into the system, so that I can further interact with the system.                       |
|    **US07**    |              Sign-up              |     high     |          As a _Visitor_, I want to register myself into the system, so that I can sign-in to my account and have the privileges of a member.         |
|    **US11**    |               Logout              |     high     |             As a _Member_, I want to be able to logout of my account so that I can have control over where and when my account is in use.            |
|    **US12**    |            Create World           |     high     |                    As a _Member_, I want to create a world, so that I can better plan and organize my Minecraft multiplayer world.                   |
|    **US13**    |      View My Worlds/Projects      |     high     |                          As a _Member_, I want to view the worlds and projects I’m in, so that I can access them with ease.                          |
|    **US14**    |            View Profile           |     high     |                               As a _Member_, I want to view my profile, so that I can make sure that it represents me.                               |
|    **US15**    |            Edit Profile           |     high     |                  As a _Member_, I want to edit my profile information (picture, bio, …), so that I can keep it updated and relevant.                 |
|    **US16**    |            Create Task            |     high     |                                       As a _Member_, I want to add a task to a project so that it can be done.                                       |
|    **US17**    |            Manage Tasks           |     high     |                           As a _Member_, I want to manage a project’s tasks, so that they can be up to date and organized.                           |
|    **US18**    |         View Task Details         |     high     |                 As a _Member_, I want to view the details of a task so that I can further understand it and avoid misunderstandings.                 |
|    **US19**    |     Complete an Assigned Task     |     high     |                        As a _Member_, I want to mark a task as completed so that the project team knows it has been finished.                        |
|    **US20**    |            Search Tasks           |     high     |                           As a _Member_, I want to search for tasks so that I can quickly find those that I am looking for.                          |
|    **US21**    |          Search Projects          |     high     |                         As a _Member_, I want to search for projects so that I can quickly find those that I am looking for.                         |
|    **US24**    |            Assign Tasks           |    medium    |                            As a _Member_, I want to assign members to tasks, so that everyone knows who’s doing said task.                           |
|    **US25**    |          Comment on Task          |    medium    |                                  As a _Member_, I want to comment on a task so that I can express my opinion on it.                                  |
|    **US28**    |         View Project Team         |    medium    |                                  As a _Member_, I want to view a project’s team so that I know who I’m working with.                                 |
|    **US29**    |     View Team Members Profiles    |    medium    |                   As a _Member_, I want to view my team members' profiles so that I can get to know their qualities and expertise.                   |
|    **US35**    |       Comment on World Forum      |      low     | As a _Member_, I want to be able to leave a comment on any world forum so that I can discuss with my team our next goals and projects for the world. |
|    **US37**    |           Create Project          |     high     |              As a _World Administrator_, I want to create a new project so that I can better plan and organize an activity in the world.             |
|    **US38**    |           Delete Project          |     high     |        As a _World Administrator_, I want to delete an existing project so that I can be rid of inappropriate, unused or irrelevant projects.        |
|    **US39**    | Assign Project Leader and Members |     high     |                      As a _World Administrator_, I want to assign a leader and members to a project so that they can work on it.                     |
|    **US40**    |         Invite new members        |     high     |                          As a _World Administrator_, I want to be able to invite new members so that they can join my world.                         |
|    **US46**    |        Add User to Project        |     high     |                           As a _Project Leader_, I want to add a user to the project, so that they can help me develop it.                           |
|    **US52**    |        Add Tags to Project        |      low     |           As a _Project Leader_, I want to add tags to my project so that participating members know what kind of project this is easily.            |
|    **US56**    |            Browse Users           |     high     |               As an _Administrator_, I want to browse users so that I can make sure all of them have an appropriate name and behavior.               |
|    **US57**    |             Edit Users            |     high     |                 As an _Administrator_, I want to be able to edit user accounts so that I can correct false/inappropriate information.                |
|    **US58**    |            Create Users           |     high     |                     As an _Administrator_, I want to create accounts directly so that I can send ready-made credentials to users.                    |**



#### 1.2. Implemented Web Resources

> M01: Authentication, Individual Profile and user management  

|                              |                                                                                        |
| ---------------------------- | -------------------------------------------------------------------------------------- |
| **Web Resource Reference**   | **URL**                                                                                |
| R101: Login Action           | POST /login                                                                            |
| R102: Login Form             | GET [/login](https://lbaw2314.lbaw.fe.up.pt/login)                                     |
| R103: Logout Action          | POST /logout                                                                           |
| R104: Register Form          | GET [/register](https://lbaw2314.lbaw.fe.up.pt/register)                               |
| R105: Register Action        | POST /register                                                                         |
| R106: User Profile           | GET [/members/{username}](https://lbaw2314.lbaw.fe.up.pt/members/mcfan_2004)           |
| R107: Member Update Action   | PUT /api/members/{id}                                                                  |
| R109: Member Deletion Action | DELETE /members/{id}                                                                   |
| R108: Profile Edit Page Form | GET [/members/{username}/edit](https://lbaw2314.lbaw.fe.up.pt/members/mcfan_2004/edit) |


>M02: Worlds

|                              |                                                                                           |
| ---------------------------- | ----------------------------------------------------------------------------------------- |
| **Web Resource Reference**   | **URL**                                                                                   |
| R201: Current User’s Worlds  | GET [/myworlds](https://lbaw2314.lbaw.fe.up.pt/myworlds)                                  |
| R202: World Page             | GET [/worlds/{id}](https://lbaw2314.lbaw.fe.up.pt/worlds/1)                               |
| R203: World Creation Action  | POST /worlds                                                                              |
| R204: Member Addition Action | POST /api/worlds/{id}/{username}                                                          |
| R205: World Comment Action   | POST /worlds/{id}/comment                                                                 |
| R206: Search World Projects  | GET /api/worlds/{id}/projects                                                             |
| R207: World Creation Form    | GET [/create-world](https://lbaw2314.lbaw.fe.up.pt/create-world)                          |
| R208: Project Creation Form  | GET [/worlds/{id}/create-project](https://lbaw2314.lbaw.fe.up.pt/worlds/1/create-project) |


>M03: Projects

|                                      |                                                                 |
| ------------------------------------ | --------------------------------------------------------------- |
| **Web Resource Reference**           | **URL**                                                         |
| R301: Project Page                   | GET [/projects/{id}](https://lbaw2314.lbaw.fe.up.pt/projects/1) |
| R302: Project Deletion Action        | DELETE /projects/{id}                                           |
| R303: Project Creation Action        | POST /projects                                                  |
| R304: Project Member Addition Action | POST /api/projects/{id}/{username}                              |
| R305: Current User’s Projects        | GET [/myprojects](https://lbaw2314.lbaw.fe.up.pt/myprojects)    |
| R306: Search Project tasks           | GET /api/project/{id}/tasks                                     |
| R307: Create Project Tag Action      | POST /api/projects/{id}/tags/create                             |


>M04: Tasks

|                                  |                                                           |
| -------------------------------- | --------------------------------------------------------- |
| **Web Resource Reference**       | **URL**                                                   |
| R401: Task Page                  | GET[ /tasks/{id}](https://lbaw2314.lbaw.fe.up.pt/tasks/1) |
| R402: Edit Task Action           | POST /tasks/{id}                                          |
| R403: Create Task Action         | POST /tasks/create                                        |
| R404: Assign Task Action         | POST /api/tasks/{id}/{username}                           |
| R405: Current User Tasks         | GET [/mytasks](https://lbaw2314.lbaw.fe.up.pt/mytasks)    |
| R406: Create Task Comment Action | POST /tasks/{id}/comment                                  |


>M05: Administration and Static Pages

|                            |                                                    |
| -------------------------- | -------------------------------------------------- |
| **Web Resource Reference** | **URL**                                            |
| R501: List Members         | GET [/admin](https://lbaw2314.lbaw.fe.up.pt/admin) |


>M06: Search

|                            |                                                                                                                                      |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **Web Resource Reference** | **URL**                                                                                                                              |
| R601: Search Page          | GET [/search](https://lbaw2314.lbaw.fe.up.pt/search?_token=7TZvTj6YoPMWGw2Bo2gZkybrDmIJ6SgO8kD6OOIy\&anything=Redstone\&member_id=1) |




### 2. Prototype

> The prototype is available at <https://lbaw2314.lbaw.fe.up.pt/>. 

Credentials:  
Admin user: MineMaxAdmin/admin  
Regular user: mcfan\_2004/password 

> The code is available at <https://git.fe.up.pt/lbaw/lbaw2324/lbaw2314>. 


---


## Revision history

No changes made to the document yet , 20/11/2023.

***
GROUP2314, 30/10/2023
- Afonso Osorio, <up202108700@fe.up.pt> 
- HaoChang Fu, <up202108730@fe.up.pt> 
- Isabel Moutinho, <up202108767@fe.up.pt> (editor) 
- Tiago Cruz, <up202108810@fe.up.pt> 