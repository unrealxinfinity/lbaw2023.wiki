# EBD: Database Specification Component

For Minecraft players seeking to better manage their multiplayer worlds, MineMax is a platform that offers a project management platform catered to the Minecraft community. With the ability to manage their world's activities on multiple scales, be it a measly task or the project it belongs to, players can build healthier and more organized playing spaces for everyone.


## A4: Conceptual Data Model

This section is dedicated to the identification and representation of the classes and relationships that are relevant to the database specification, as well as their constraints and additional business rules.

**1. Additional Business Rules**


<table>
  <tr>
   <td>
<strong>Identifier</strong>
   </td>
   <td>
<strong>Name</strong>
   </td>
   <td>
<strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>BR01
   </td>
   <td>Admin Accounts
   </td>
   <td>A new admin account must be created by an existing admin account.
   </td>
  </tr>
  <tr>
   <td>BR02
   </td>
   <td>Emails
   </td>
   <td>There must be only one account per email.
   </td>
  </tr>
  <tr>
   <td>BR03
   </td>
   <td>Date of Birth
   </td>
   <td>An account’s date of birth must be prior to the current date.
   </td>
  </tr>
  <tr>
   <td>BR04
   </td>
   <td>Project Creation Date
   </td>
   <td>A project creation date must be after or the same date as the World’s creation date to which it belongs.
   </td>
  </tr>
  <tr>
   <td>BR05
   </td>
   <td>Task Creation Date
   </td>
   <td>A project creation date must be after or the same date as the Project’s creation date to which it belongs.
   </td>
  </tr>
  <tr>
   <td>BR06
   </td>
   <td>Project Membership
   </td>
   <td>A user can only join projects of worlds they belong to.
   </td>
  </tr>
  <tr>
   <td>BR07
   </td>
   <td>Task Assignment
   </td>
   <td>A user can only be assigned to tasks of projects they belong to.
   </td>
  </tr>
  <tr>
   <td>BR08
   </td>
   <td>Task Comment
   </td>
   <td>A user may only comment on a task in which they are assigned or from a project they are Project Leader.
   </td>
  </tr>
</table>



### 2. Class diagram
<div align="center">
    <img src="uploads/fb0033d9d1e22847fc312af68a8097cd/MineMax_conceptual_data_model__2_.png">
</div>



## A5: Relational Schema, validation and schema refinement

This section displays the relational schemas derived from the class diagram and necessary domains, together with the functional dependencies of each relational schema and respective keys and normal form.


### 1. Relational Schema


<table>
  <tr>
   <td>R01
   </td>
   <td>user(<span style="text-decoration:underline;">id</span>, created_at <strong>DF </strong>Today <strong>NN CK </strong>created_at &lt;= Today, type <strong>NN</strong> <strong>CK</strong> type <strong>IN</strong> user_type)
   </td>
  </tr>
  <tr>
   <td>R02
   </td>
   <td>user_info(<span style="text-decoration:underline;">id</span>, username <strong>UK NN</strong>, password <strong>NN</strong>, <span style="text-decoration:underline;">user_id</span> → user)
   </td>
  </tr>
  <tr>
   <td>R03
   </td>
   <td>member(<span style="text-decoration:underline;">member_id</span> → user, name <strong>NN</strong>, birthday <strong>CK</strong> birthday &lt;= Today, description, picture <strong>NN</strong>, email <strong>UK</strong>)
   </td>
  </tr>
  <tr>
   <td>R04
   </td>
   <td>friend(<span style="text-decoration:underline;">member_id</span> → member, <span style="text-decoration:underline;">friend_id</span> → member)
   </td>
  </tr>
  <tr>
   <td>R05
   </td>
   <td>world(<span style="text-decoration:underline;">id</span>, name <strong>NN</strong>, description, created_at <strong>DF </strong>Today <strong>NN CK </strong>created_at &lt;= Today, picture <strong>NN, </strong>owner_id → users <strong>NN</strong>)
   </td>
  </tr>
  <tr>
   <td>R06
   </td>
   <td>world_membership(<span style="text-decoration:underline;">member_id </span>→ member, <span style="text-decoration:underline;">world_id</span> → world, joined_at <strong>DF </strong>Today <strong>NN CK </strong>joined_at &lt;= Today, is_admin <strong>NN</strong>)
   </td>
  </tr>
  <tr>
   <td>R07
   </td>
   <td>world_timeline(<span style="text-decoration:underline;">id</span>, date <strong>DF</strong> Today <strong>CK </strong>date &lt;= Today <strong>NN</strong>, description <strong>NN</strong>, <span style="text-decoration:underline;">world_id</span> → world)
   </td>
  </tr>
  <tr>
   <td>R08
   </td>
   <td>favorite_world(<span style="text-decoration:underline;">member_id</span> → member, <span style="text-decoration:underline;">world_id</span> → world)
   </td>
  </tr>
  <tr>
   <td>R09
   </td>
   <td>project(<span style="text-decoration:underline;">id</span>, name <strong>NN</strong>, status <strong>NN CK</strong> status <strong>IN</strong> project_status, description, created_at <strong>DF </strong>Today <strong>NN CK </strong>created_at &lt;= Today, picture <strong>NN,</strong> world_id → world)
   </td>
  </tr>
  <tr>
   <td>R10
   </td>
   <td>project_membership(<span style="text-decoration:underline;">member_id</span> → member, <span style="text-decoration:underline;">project_id</span> → project, joined_at <strong>DF</strong> Today<strong>  NN CK</strong> joined_at &lt;= Today, permission_level <strong>NN CK </strong>permission_level <strong>IN</strong> permission_levels)
   </td>
  </tr>
  <tr>
   <td>R11
   </td>
   <td>favorite_project(<span style="text-decoration:underline;">member_id</span> → member, <span style="text-decoration:underline;">project_id</span> → project)
   </td>
  </tr>
  <tr>
   <td>R12
   </td>
   <td>task(<span style="text-decoration:underline;">id</span>, title <strong>NN</strong>, description, created_at <strong>DF </strong>Today <strong>NN CK </strong>created_at &lt;= Today, due_at <strong>CK</strong> due_at >= created_at, status <strong>NN CK</strong> status <strong>IN</strong> task_status, effort <strong>CK</strong> effort >=0, priority, project_id → project)
   </td>
  </tr>
  <tr>
   <td>R13
   </td>
   <td>assignee(<span style="text-decoration:underline;">member_id</span> → member, <span style="text-decoration:underline;">task_id</span> → task)
   </td>
  </tr>
  <tr>
   <td>R14
   </td>
   <td>tag(<span style="text-decoration:underline;">id</span>, name <strong>NN</strong>)
   </td>
  </tr>
  <tr>
   <td>R15
   </td>
   <td>world_tag(<span style="text-decoration:underline;">tag_id</span> → tag, <span style="text-decoration:underline;">world_id</span>→ world)
   </td>
  </tr>
  <tr>
   <td>R16
   </td>
   <td>project_tag(<span style="text-decoration:underline;">tag_id</span> → tag, <span style="text-decoration:underline;">project_id</span> → project)
   </td>
  </tr>
  <tr>
   <td>R17
   </td>
   <td>member_tag(<span style="text-decoration:underline;">tag_id</span> → tag, <span style="text-decoration:underline;">member_id</span> → member)
   </td>
  </tr>
  <tr>
   <td>R18
   </td>
   <td>task_comment(<span style="text-decoration:underline;">id</span>, content <strong>NN</strong>, date_ <strong>DF </strong>Today <strong>NN CK </strong>date_ &lt;= Today, task_id → task <strong>NN</strong>, member_id → member <strong>NN</strong>) 
   </td>
  </tr>
  <tr>
   <td>R19
   </td>
   <td>world_comment(<span style="text-decoration:underline;">id</span>, content <strong>NN</strong>, date_ <strong>DF </strong>Today <strong>NN CK </strong>date_ &lt;= Today, world_id → world <strong>NN</strong>, member_id → member <strong>NN</strong>) 
   </td>
  </tr>
  <tr>
   <td>R20
   </td>
   <td>faq_item(<span style="text-decoration:underline;">id</span>, question <strong>UK NN</strong>, answer <strong>NN</strong>)
   </td>
  </tr>
  <tr>
   <td>R21
   </td>
   <td>notification(<span style="text-decoration:underline;">id</span>, text <strong>NN</strong>, level <strong>CK </strong>level <strong>IN </strong>notification_levels, date <strong>DF</strong> Today, world_id→world <strong>DF</strong> <strong>NULL</strong>, project_id→project <strong>DF</strong> <strong>NULL</strong>, task_id→task <strong>DF</strong> <strong>NULL</strong>)
   </td>
  </tr>
  <tr>
   <td>R22
   </td>
   <td>user_notification(<span style="text-decoration:underline;">notification_id</span> → notification, <span style="text-decoration:underline;">member_id</span> → member)
   </td>
  </tr>
</table>


Legend:



* UK = UNIQUE KEY
* NN = NOT NULL
* DF = DEFAULT
* CK = CHECK

### 2. Domains


<table>
  <tr>
   <td>
Today
   </td>
   <td>
DATE DEFAULT CURRENT_DATE
   </td>
  </tr>
  <tr>
   <td>
permission_levels
   </td>
   <td>
ENUM ('Member', 'Project Leader', 'World Administrator')
   </td>
  </tr>
  <tr>
   <td>
notification_levels
   </td>
   <td>
ENUM ('Low', 'Medium', 'High')
   </td>
  </tr>
  <tr>
   <td>
project_status
   </td>
   <td>
ENUM ('Active', 'Archived')
   </td>
  </tr>
  <tr>
   <td>
user_type
   </td>
   <td>
ENUM ('Member', 'Administrator', 'Blocked', 'Deleted)
   </td>
  </tr>
  <tr>
   <td>
task_status
   </td>
   <td>
ENUM('BackLog', 'Upcoming', 'In Progress', 'Finalizing', 'Done')
   </td>
  </tr>
</table>



### 3. Schema validation


**Functional Dependencies**


<table>
  <tr>
   <td><strong>R01</strong> user
   </td>
   <td><strong>Keys:</strong> id
   </td>
  </tr>
  <tr>
   <td>FD0101
   </td>
   <td>id → {created_at, type}
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R02</strong> user_info
   </td>
   <td><strong>Keys:</strong> id, username, user_id
   </td>
  </tr>
  <tr>
   <td>FD0201
   </td>
   <td>id → {username, password, user_id}
   </td>
  </tr>
  <tr>
   <td>FD0202
   </td>
   <td>username → {id, password, user_id}
   </td>
  </tr>
  <tr>
   <td>FD0203
   </td>
   <td>user_id → {id, username, password}
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R03</strong> member
   </td>
   <td><strong>Keys:</strong> member_id, email
   </td>
  </tr>
  <tr>
   <td>FD0301
   </td>
   <td>member_id → {name, birthday, description, picture, email}
   </td>
  </tr>
  <tr>
   <td>FD0302
   </td>
   <td>email → {member_id, name, birthday, description, picture}
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R04</strong> friend
   </td>
   <td><strong>Keys:</strong> {member_id, friend_id}
   </td>
  </tr>
  <tr>
   <td colspan="2" >No Functional Dependencies
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R05</strong> world
   </td>
   <td><strong>Keys:</strong> id
   </td>
  </tr>
  <tr>
   <td>FD0501
   </td>
   <td>id → {name, description, created_at, picture, owner_id}
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R06</strong> world_membership
   </td>
   <td><strong>Keys:</strong> {member_id, world_id}
   </td>
  </tr>
  <tr>
   <td>FD0601
   </td>
   <td>member_id,world_id → {joined_at, is_admin}
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R07</strong> world_timeline
   </td>
   <td><strong>Keys:</strong> {id, world_id}
   </td>
  </tr>
  <tr>
   <td>FD0701
   </td>
   <td>id, world_id → {date, description}
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R08 </strong>favorite_world
   </td>
   <td><strong>Keys:</strong> {member_id, world_id}
   </td>
  </tr>
  <tr>
   <td colspan="2" >No Functional Dependencies
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R09</strong> project
   </td>
   <td><strong>Keys:</strong> id
   </td>
  </tr>
  <tr>
   <td>FD0901
   </td>
   <td>id → {name, status, description, created_at, picture, world_id}
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R10</strong> project_membership
   </td>
   <td><strong>Keys:</strong> {member_id, project_id}
   </td>
  </tr>
  <tr>
   <td>FD1001
   </td>
   <td>member_id, project_id → {joined_at, permission_level}
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R11</strong> favorite_project
   </td>
   <td><strong>Keys:</strong> {member_id, project_id}
   </td>
  </tr>
  <tr>
   <td colspan="2" >No Functional Dependencies
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R12</strong> task
   </td>
   <td><strong>Keys:</strong> id
   </td>
  </tr>
  <tr>
   <td>FD1201
   </td>
   <td>id -> {title, description, created_at, due_at, status, effort, priority, project_id}
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R13 </strong>assignee
   </td>
   <td><strong>Keys:</strong> {member_id, task_id}
   </td>
  </tr>
  <tr>
   <td colspan="2" >No Functional Dependencies
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R14 </strong>tag
   </td>
   <td><strong>Keys:</strong> id
   </td>
  </tr>
  <tr>
   <td>FD1401
   </td>
   <td>id -> {name}
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R15 </strong>world_tag
   </td>
   <td><strong>Keys:</strong> {tag_id, world_id}
   </td>
  </tr>
  <tr>
   <td colspan="2" >No Functional Dependencies
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R16 </strong>project_tag
   </td>
   <td><strong>Keys:</strong> {tag_id, project_id}
   </td>
  </tr>
  <tr>
   <td colspan="2" >No Functional Dependencies
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R17 </strong>member_tag
   </td>
   <td><strong>Keys:</strong> {tag_id, member_id}
   </td>
  </tr>
  <tr>
   <td colspan="2" >No Functional Dependencies
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R18 </strong>task_comment
   </td>
   <td><strong>Keys:</strong> id
   </td>
  </tr>
  <tr>
   <td>FD1801
   </td>
   <td>id -> {content, date_, task_id, member_id}
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R19</strong> world_comment
   </td>
   <td><strong>Keys:</strong> id
   </td>
  </tr>
  <tr>
   <td>FD1901
   </td>
   <td>id -> {content, date_, world_id, member_id}
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R20 </strong>faq_item
   </td>
   <td><strong>Keys:</strong> id, question
   </td>
  </tr>
  <tr>
   <td>FD2001
   </td>
   <td>id -> {question, answer}
   </td>
  </tr>
  <tr>
   <td>FD2002
   </td>
   <td>question -> {id, answer}
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R21 </strong>notification
   </td>
   <td><strong>Keys:</strong> id
   </td>
  </tr>
  <tr>
   <td>FD2101
   </td>
   <td>id -> {text, level, date, world_id,project_id,task_id}
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>R22 </strong>user_notification
   </td>
   <td><strong>Keys:</strong> {notification_id, member_id}
   </td>
  </tr>
  <tr>
   <td colspan="2" >No Functional Dependencies
   </td>
  </tr>
</table>


All relations are in the Boyce-Codd Normal Form (BCNF) because all the relation keys are minimal and its closure lead to the superset of attributes;

Since all relations are in BCNF, like previously mentioned, the relational schema will also be in BCNF, so no further normalization will be needed.


## A6: Indexes, triggers, transactions and database population

This section contains the sql code for the database schema and for the populating of the database as well as a description of each indice, trigger and transaction together with the respective code. Additionally a database workload is defined for each relational schema.


### 1. Database Workload


<table>
  <tr>
   <td><strong>Relation</strong>
   </td>
   <td><strong>Relation Name</strong>
   </td>
   <td><strong>Order of Magnitude</strong>
   </td>
   <td><strong>Estimated Growth</strong>
   </td>
  </tr>
  <tr>
   <td>R01
   </td>
   <td>user
   </td>
   <td>10 k (tens of thousand)
   </td>
   <td>10 (tens) / day
   </td>
  </tr>
  <tr>
   <td>R02
   </td>
   <td>user_info
   </td>
   <td>10 k (tens of thousand)
   </td>
   <td>10 (tens) / day
   </td>
  </tr>
  <tr>
   <td>R03
   </td>
   <td>member
   </td>
   <td>10 k (tens of thousand)
   </td>
   <td>10 (tens) / day
   </td>
  </tr>
  <tr>
   <td>R04
   </td>
   <td>friend
   </td>
   <td>100 k (hundreds of thousand)
   </td>
   <td>100 (hundred) / day
   </td>
  </tr>
  <tr>
   <td>R05
   </td>
   <td>world
   </td>
   <td>10 k (tens of thousand)
   </td>
   <td>10 / day
   </td>
  </tr>
  <tr>
   <td>R06
   </td>
   <td>world_membership
   </td>
   <td>1 M (million)
   </td>
   <td>100 (hundred) / day
   </td>
  </tr>
  <tr>
   <td>R07
   </td>
   <td>world_timeline
   </td>
   <td>1 M (million)
   </td>
   <td>1000 (thousand) / day
   </td>
  </tr>
  <tr>
   <td>R08
   </td>
   <td>favorite_world
   </td>
   <td>100 k (hundreds of thousand)
   </td>
   <td>100 (hundred) / day
   </td>
  </tr>
  <tr>
   <td>R09
   </td>
   <td>project
   </td>
   <td>100 k (hundreds of thousand)
   </td>
   <td>100 / day
   </td>
  </tr>
  <tr>
   <td>R10
   </td>
   <td>project_membership
   </td>
   <td>1 M (million)
   </td>
   <td>1000 (thousand) / day
   </td>
  </tr>
  <tr>
   <td>R11
   </td>
   <td>favorite_project
   </td>
   <td>1 M (million)
   </td>
   <td>100 (hundred) / day
   </td>
  </tr>
  <tr>
   <td>R12
   </td>
   <td>task
   </td>
   <td>100 k (hundreds of thousand)
   </td>
   <td>1000 (thousand) / day
   </td>
  </tr>
  <tr>
   <td>R13
   </td>
   <td>assignee
   </td>
   <td>1 M (million)
   </td>
   <td>1000 (thousand) / day
   </td>
  </tr>
  <tr>
   <td>R14
   </td>
   <td>tag
   </td>
   <td>100 (hundreds)
   </td>
   <td>1 (one) / day
   </td>
  </tr>
  <tr>
   <td>R15
   </td>
   <td>world_tag
   </td>
   <td>100 k (hundreds of thousand)
   </td>
   <td>100 (hundred) / day
   </td>
  </tr>
  <tr>
   <td>R16
   </td>
   <td>project_tag
   </td>
   <td>100 k (hundreds of thousand)
   </td>
   <td>100 (hundred) / day
   </td>
  </tr>
  <tr>
   <td>R17
   </td>
   <td>member_tag
   </td>
   <td>100 k (hundreds of thousand)
   </td>
   <td>100 (hundred) / day
   </td>
  </tr>
  <tr>
   <td>R18
   </td>
   <td>task_comment
   </td>
   <td>100 k (hundreds of thousand)
   </td>
   <td>1000 / day
   </td>
  </tr>
  <tr>
   <td>R19
   </td>
   <td>world_comment
   </td>
   <td>1 k (tens of thousand)
   </td>
   <td>10 / day
   </td>
  </tr>
  <tr>
   <td>R20
   </td>
   <td>faq_item
   </td>
   <td>10 (tens)
   </td>
   <td>0 / day
   </td>
  </tr>
  <tr>
   <td>R21
   </td>
   <td>notification
   </td>
   <td>100 k (tens of thousand)
   </td>
   <td>100 (hundred) / day
   </td>
  </tr>
  <tr>
   <td>R22
   </td>
   <td>user_notification
   </td>
   <td>1 M (million)
   </td>
   <td>1000 (thousand) / day
   </td>
  </tr>
</table>



### 2. Proposed Indices



1. 2.1. Performance Indices

<table>
  <tr>
   <td>
<strong>Index</strong>
   </td>
   <td>IDX01
   </td>
  </tr>
  <tr>
   <td><strong>Index Relation</strong>
   </td>
   <td>task
   </td>
  </tr>
  <tr>
   <td><strong>Index Attribute</strong>
   </td>
   <td>project_id
   </td>
  </tr>
  <tr>
   <td><strong>Index Type</strong>
   </td>
   <td>Hash
   </td>
  </tr>
  <tr>
   <td><strong>Cardinality</strong>
   </td>
   <td>Medium
   </td>
  </tr>
  <tr>
   <td><strong>Clustering</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Justification</strong>
   </td>
   <td>A project can have a lot of tasks. We will be querying all tasks belonging to a project with the = operator, so we chose a hash index. Cardinality is medium, but tasks come and go frequently, so we decided against using clustering
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL Code</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
DROP INDEX IF EXISTS task_project CASCADE; 
CREATE INDEX task_project ON task USING hash (project_id);
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Index</strong>
   </td>
   <td>IDX02
   </td>
  </tr>
  <tr>
   <td><strong>Index Relation</strong>
   </td>
   <td>project
   </td>
  </tr>
  <tr>
   <td><strong>Index Attribute</strong>
   </td>
   <td>world_id
   </td>
  </tr>
  <tr>
   <td><strong>Index Type</strong>
   </td>
   <td>Hash
   </td>
  </tr>
  <tr>
   <td><strong>Cardinality</strong>
   </td>
   <td>Medium
   </td>
  </tr>
  <tr>
   <td><strong>Clustering</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Justification</strong>
   </td>
   <td>A world can have a lot of projects. We will be querying all projects related to a world with the = operator, so we chose a hash index. Cardinality is medium, but projects come and go frequently, so we decided against using clustering.
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL Code</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
DROP INDEX IF EXISTS project_world CASCADE; 
CREATE INDEX project_world ON project USING hash (world_id);
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Index</strong>
   </td>
   <td>IDX03
   </td>
  </tr>
  <tr>
   <td><strong>Index Relation</strong>
   </td>
   <td>world_membership
   </td>
  </tr>
  <tr>
   <td><strong>Index Attribute</strong>
   </td>
   <td>member_id
   </td>
  </tr>
  <tr>
   <td><strong>Index Type</strong>
   </td>
   <td>Hash
   </td>
  </tr>
  <tr>
   <td><strong>Cardinality</strong>
   </td>
   <td>Medium
   </td>
  </tr>
  <tr>
   <td><strong>Clustering</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Justification</strong>
   </td>
   <td> A world may have a lot of members. We will be querying all members related to a world with the = operator, so we chose a hash index. Cardinality is medium and members of a world won’t change a lot in the long run, so it would be good to create a cluster. However, hash indices do not support clustering.
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL Code</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
DROP INDEX IF EXISTS member_world CASCADE; 
CREATE INDEX member_world ON world_membership USING hash (member_id);
```

   </td>
  </tr>
</table>



#### 2.2. Full-text Search Indices


<table>
  <tr>
   <td><strong>Index</strong>
   </td>
   <td>IDX4
   </td>
  </tr>
  <tr>
   <td><strong>Index Relation</strong>
   </td>
   <td>world
   </td>
  </tr>
  <tr>
   <td><strong>Index Attributes</strong>
   </td>
   <td>name, description
   </td>
  </tr>
  <tr>
   <td><strong>Index Type</strong>
   </td>
   <td>GIN
   </td>
  </tr>
  <tr>
   <td><strong>Clustering </strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Justification</strong>
   </td>
   <td>This index allows users to accurately look for the worlds they want to find by using words found in their text and in their description.
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL Code</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
ALTER TABLE world ADD COLUMN tsvectors TSVECTOR; 
 
DROP FUNCTION IF EXISTS world_search_update() CASCADE; 
CREATE FUNCTION world_search_update() RETURNS TRIGGER AS 
$BODY$ 
BEGIN 
    IF TG_OP = 'INSERT' THEN 
        NEW.tsvectors = ( 
            setweight(to_tsvector('english', NEW.name), 'A') || 
            setweight(to_tsvector('english', NEW.description), 'B') 
        ); 
    END IF; 
    IF TG_OP = 'UPDATE' THEN 
        IF (NEW.name &lt;> OLD.name OR NEW.obs &lt;> OLD.obs) THEN 
            NEW.tsvectors = ( 
                setweight(to_tsvector('english', NEW.name), 'A') || 
                setweight(to_tsvector('english', NEW.description), 'B') 
            ); 
        END IF; 
    END IF; 
    RETURN NEW; 
END 
$BODY$ 
LANGUAGE plpgsql; 
 
DROP TRIGGER IF EXISTS world_search_update ON world CASCADE; 
CREATE TRIGGER world_search_update 
  BEFORE INSERT OR UPDATE ON world 
  FOR EACH ROW 
  EXECUTE PROCEDURE world_search_update(); 
 
DROP INDEX IF EXISTS world_search_idx CASCADE; 
CREATE INDEX world_search_idx ON world USING GIN (tsvectors);
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Index</strong>
   </td>
   <td>IDX5
   </td>
  </tr>
  <tr>
   <td><strong>Index Relation</strong>
   </td>
   <td>task
   </td>
  </tr>
  <tr>
   <td><strong>Index Attributes</strong>
   </td>
   <td>name, description
   </td>
  </tr>
  <tr>
   <td><strong>Index Type</strong>
   </td>
   <td>GIN
   </td>
  </tr>
  <tr>
   <td><strong>Clustering </strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Justification</strong>
   </td>
   <td>This index allows users to accurately look for the tasks the user wants to find by searching through description and name.
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL Code</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
DROP FUNCTION IF EXISTS task_search_update() CASCADE; 
CREATE FUNCTION task_search_update() RETURNS TRIGGER AS 
$BODY$ 
BEGIN 
    IF TG_OP = 'INSERT' THEN 
        NEW.tsvectors = ( 
            setweight(to_tsvector('english', NEW.title), 'A') || 
            setweight(to_tsvector('english', NEW.description),'B') 
        ); 
    END IF; 
    IF TG_OP = 'UPDATE' THEN 
        IF (NEW.name &lt;> OLD.name OR NEW.obs &lt;> OLD.obs) THEN 
            NEW.tsvectors = ( 
                setweight(to_tsvector('english', NEW.title), 'A') || 
                setweight(to_tsvector('english', NEW.description), 'B') 
            ); 
        END IF; 
    END IF; 
    RETURN NEW; 
END 
$BODY$ 
LANGUAGE plpgsql; 
DROP TRIGGER IF EXISTS task_search_update ON task CASCADE; 
CREATE TRIGGER task_search_update 
  BEFORE INSERT OR UPDATE ON task 
  FOR EACH ROW 
  EXECUTE PROCEDURE task_search_update(); 
 
DROP INDEX IF EXISTS task_search_idx CASCADE; 
CREATE INDEX task_search_idx ON task USING GIN (tsvectors);
```

   </td>
  </tr>
</table>



### 3. Triggers


<table>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td>TRIGGER01
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>A user can only join projects of worlds they belong to.
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL CODE</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
DROP FUNCTION IF EXISTS check_world_membership() CASCADE; 
CREATE FUNCTION check_world_membership() RETURNS TRIGGER AS 
$BODY$ 
BEGIN 
  IF NOT EXISTS (SELECT * FROM world_membership JOIN project USING (world_id) WHERE member_id = NEW.member_id AND id = NEW.project_id) THEN 
  RAISE EXCEPTION '% DOES NOT BELONG TO PROJECT PARENT', NEW.member_id; 
  END IF; 
  RETURN NEW; 
END 
$BODY$ 
LANGUAGE plpgsql; 
 
DROP TRIGGER IF EXISTS check_world_membership ON project_membership CASCADE; 
CREATE TRIGGER check_world_membership 
  BEFORE INSERT ON project_membership 
  FOR EACH ROW 
  EXECUTE PROCEDURE check_world_membership();
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td>TRIGGER02
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>A user can only be assigned to tasks of projects they belong to.
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL CODE</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
DROP FUNCTION IF EXISTS check_project_membership() CASCADE; 
CREATE FUNCTION check_project_membership() RETURNS TRIGGER AS 
$BODY$ 
BEGIN 
  IF NOT EXISTS (SELECT * FROM project_membership JOIN task USING (project_id) WHERE member_id = NEW.member_id AND id = NEW.task_id) THEN 
  RAISE EXCEPTION '% DOES NOT BELONG TO TASK PARENT', NEW.member_id; 
  END IF; 
  RETURN NEW; 
END 
$BODY$ 
LANGUAGE plpgsql; 
 
DROP TRIGGER IF EXISTS check_project_membership ON assignee CASCADE; 
CREATE TRIGGER check_project_membership 
  BEFORE INSERT ON assignee 
  FOR EACH ROW 
  EXECUTE PROCEDURE check_project_membership();
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td>TRIGGER03
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>A user can only comment on tasks they’re assigned to or from a Project in which they are project leaders.
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL CODE</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
DROP FUNCTION IF EXISTS check_task_membership() CASCADE; 
CREATE FUNCTION check_task_membership() RETURNS TRIGGER AS 
$BODY$ 
BEGIN 
  IF NOT EXISTS (SELECT * FROM (assignee a JOIN task t ON t.id = a.task_id) JOIN project_membership m USING (project_id) WHERE a.member_id = NEW.member_id AND a.task_id = NEW.task_id AND (m.member_id = NEW.member_id OR m.permission_level = 'Project Leader')) THEN 
  RAISE EXCEPTION '% DOES NOT BELONG TO TASK', NEW.member_id; 
  END IF; 
  RETURN NEW; 
END 
$BODY$ 
LANGUAGE plpgsql; 
DROP TRIGGER IF EXISTS check_task_membership ON task_comment CASCADE; 
CREATE TRIGGER check_task_membership 
  BEFORE INSERT ON task_comment 
  FOR EACH ROW 
  EXECUTE PROCEDURE check_task_membership();
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td>TRIGGER04
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>There must always be at least one administrator.
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL CODE</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
DROP FUNCTION IF EXISTS check_admin() CASCADE; 
CREATE FUNCTION check_admin() RETURNS TRIGGER AS 
$BODY$ 
BEGIN 
  IF (SELECT COUNT(*) FROM users WHERE type_='Administrator') &lt; 2 THEN 
  RAISE EXCEPTION 'Cannot delete when there is only 1 admin'; 
  END IF; 
  RETURN NEW; 
END 
$BODY$ 
LANGUAGE plpgsql; 
 
DROP TRIGGER IF EXISTS check_admin ON users CASCADE; 
CREATE TRIGGER check_admin 
  BEFORE DELETE ON users 
  FOR EACH ROW 
  EXECUTE PROCEDURE check_admin();
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td>TRIGGER05
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>If all recipients have deleted a notification, the notification can be deleted.
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL CODE</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
DROP FUNCTION IF EXISTS delete_notification() CASCADE; 
CREATE FUNCTION delete_notification() RETURNS TRIGGER AS 
$BODY$ 
BEGIN 
  IF NOT EXISTS (SELECT * FROM user_notification WHERE notification_id = OLD.notification_id) THEN 
  DELETE FROM notifications WHERE id = OLD.notification_id; 
  END IF; 
  RETURN OLD; 
END 
$BODY$ 
LANGUAGE plpgsql; 
 
DROP TRIGGER IF EXISTS delete_notification ON user_notification CASCADE; 
CREATE TRIGGER delete_notification 
  AFTER DELETE ON user_notification 
  FOR EACH ROW 
  EXECUTE PROCEDURE delete_notification();
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td>TRIGGER06
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>When a new project is created, a log entry is created.
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL CODE</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
DROP FUNCTION IF EXISTS new_project_log() CASCADE; 
CREATE FUNCTION new_project_log() RETURNS TRIGGER AS 
$BODY$ 
BEGIN 
  INSERT INTO world_timeline(description, world_id) 
  VALUES ('NEW PROJECT CREATED: ' || NEW.name, NEW.world_id); 
  RETURN NEW; 
END 
$BODY$ 
LANGUAGE plpgsql; 
 
DROP TRIGGER IF EXISTS new_project_log ON project CASCADE; 
CREATE TRIGGER new_project_log 
  AFTER INSERT ON project 
  FOR EACH ROW 
  EXECUTE PROCEDURE new_project_log();
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td>TRIGGER07
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>When a project is archived, a log entry is created.
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL CODE</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
DROP FUNCTION IF EXISTS archived_project_log() CASCADE; 
CREATE FUNCTION archived_project_log() RETURNS TRIGGER AS 
$BODY$ 
BEGIN 
  INSERT INTO world_timeline(description, world_id) 
  VALUES ('PROJECT ARCHIVED: ' || NEW.name, NEW.world_id); 
  RETURN NEW; 
END 
$BODY$ 
LANGUAGE plpgsql; 
 
DROP TRIGGER IF EXISTS archived_project_log ON project CASCADE; 
CREATE TRIGGER archived_project_log 
  AFTER UPDATE ON project 
  FOR EACH ROW 
  WHEN (NEW.status = 'Archived') 
  EXECUTE PROCEDURE archived_project_log();
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td>TRIGGER08
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>When a world gains or loses an admin, a log entry is created.
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL CODE</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
DROP FUNCTION IF EXISTS world_admin_log() CASCADE; 
CREATE FUNCTION world_admin_log() RETURNS TRIGGER AS 
$BODY$ 
BEGIN 
  IF NEW.is_admin = TRUE AND (TG_OP = 'INSERT' OR TG_OP = 'UPDATE' AND old.is_admin = FALSE) THEN 
  INSERT INTO world_timeline(description, world_id) 
  VALUES ('NEW ADMINISTRATOR: ' || (SELECT username FROM world_membership JOIN user_info ON id = member_id WHERE member_id = NEW.member_id AND world_id = NEW.world_id), NEW.world_id); 
  END IF; 
  IF TG_OP = 'UPDATE' AND OLD.is_admin = TRUE AND NEW.is_admin = FALSE THEN 
  INSERT INTO world_timeline(description, world_id) 
  VALUES ('ADMINISTRATOR DEMOTED: ' || (SELECT username FROM world_membership JOIN user_info ON id = member_id WHERE member_id = NEW.member_id AND world_id = NEW.world_id), NEW.world_id); 
  END IF; 
  RETURN NEW; 
END 
$BODY$ 
LANGUAGE plpgsql; 
 
DROP TRIGGER IF EXISTS world_admin_log ON project CASCADE; 
CREATE TRIGGER world_admin_log 
  AFTER UPDATE OR INSERT ON world_membership 
  FOR EACH ROW 
  EXECUTE PROCEDURE world_admin_log();
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td>TRIGGER09
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>When a tag is deleted from world_tag, project_tag and member_tag, it also should be deleted from tag.
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL CODE</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
DROP FUNCTION IF EXISTS delete_tag() CASCADE; 
CREATE FUNCTION delete_tag() RETURNS TRIGGER AS 
$BODY$ 
BEGIN 
  IF (NOT EXISTS (SELECT * FROM world_tag WHERE tag_id = OLD.tag_id) AND 
  NOT EXISTS (SELECT * FROM member_tag WHERE tag_id = OLD.tag_id) AND 
  NOT EXISTS (SELECT * FROM project_tag WHERE tag_id = OLD.tag_id)) THEN 
  DELETE FROM tag WHERE id = OLD.tag_id; 
  END IF; 
  RETURN OLD; 
END 
$BODY$ 
LANGUAGE plpgsql; 
 
DROP TRIGGER IF EXISTS delete_world_tag ON world_tag CASCADE; 
CREATE TRIGGER delete_world_tag 
  AFTER DELETE ON world_tag 
  FOR EACH ROW 
  EXECUTE PROCEDURE delete_tag(); 
 
DROP TRIGGER IF EXISTS delete_project_tag ON project_tag CASCADE; 
CREATE TRIGGER delete_project_tag 
  AFTER DELETE ON project_tag 
  FOR EACH ROW 
  EXECUTE PROCEDURE delete_tag(); 
 
DROP TRIGGER IF EXISTS delete_member_tag ON member_tag CASCADE; 
CREATE TRIGGER delete_member_tag 
  AFTER DELETE ON member_tag 
  FOR EACH ROW 
  EXECUTE PROCEDURE delete_tag();
```

   </td>
  </tr>
</table>



### 4. Transactions


<table>
  <tr>
   <td><strong>Transaction</strong>
   </td>
   <td>TRAN01
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>Read task comments
   </td>
  </tr>
  <tr>
   <td><strong>Justification</strong>
   </td>
   <td>When opening a task and reading its comments, the insertion of a new row can occur, which implies that the information retrieved will not be correspondent, resulting in a phantom read. Since it only uses selects, its isolation level is READ ONLY.
   </td>
  </tr>
  <tr>
   <td><strong>Isolation Level</strong>
   </td>
   <td>SERIALIZABLE READ ONLY
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL Code</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
BEGIN; 
 
DECLARE t_id INT; 
 
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY; 
 
--Get number of task comments 
SELECT COUNT(*) 
FROM task_comment  
WHERE task_id = t_id; 
 
--Get task comments 
SELECT * 
FROM task_comment  
WHERE task_id = t_id; 
 
 
COMMIT;
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Transaction</strong>
   </td>
   <td>TRAN02
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>Read world comments
   </td>
  </tr>
  <tr>
   <td><strong>Justification</strong>
   </td>
   <td>When opening a world and reading its comments, the insertion of a new row can occur, which implies that the information retrieved will not be correspondent, resulting in a phantom read. Since it only uses selects, its isolation level is READ ONLY.
   </td>
  </tr>
  <tr>
   <td><strong>Isolation Level</strong>
   </td>
   <td>SERIALIZABLE READ ONLY
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL Code</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
BEGIN; 
 
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY; 
 
--Get number of world comments 
SELECT COUNT(*) 
FROM world_comment  
WHERE world_id = $world_id; 
 
--Get world comments 
SELECT * 
FROM world_comment  
WHERE world_id = $world_id; 
COMMIT;
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Transaction</strong>
   </td>
   <td>TRAN03
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>Gets the values of notifications belonging to a specific user.
   </td>
  </tr>
  <tr>
   <td><strong>Justification</strong>
   </td>
   <td>It is trivial to read data from notification if anything is inserted or deleted, from the set of ids given by user_notification related to a specific user since notification number is dynamic and increasing, any change should be reflected as fast as possible. Since it only uses selects, its isolation level is READ ONLY. 
   </td>
  </tr>
  <tr>
   <td><strong>Isolation Level</strong>
   </td>
   <td>READ COMMITTED READ ONLY
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL Code</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
BEGIN; 
DECLARE @n_id INT,@d DATE,@t VARCHAR,@l NOTIFICATION_LEVELS; 
 
SET TRANSACTION ISOLATION LEVEL READ COMMITTED READ ONLY; 
 
--Get the notification ids of a user 
SELECT n_id = notification_id 
FROM user_notification 
WHERE user_id = $user_id; 
 
--Get the text, level and date of the notifications of a user 
SELECT d = date_,t = text,l = level  
FROM notifications 
WHERE id IN n_id; 
 
 
COMMIT;
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Transaction</strong>
   </td>
   <td>TRAN04
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>Links the users to their respective notifications that are newly added to the notification table.
   </td>
  </tr>
  <tr>
   <td><strong>Justification</strong>
   </td>
   <td>Since notifications must express every change and modification, there shouldn't be lost updates due to updates to the entries in the tables world, project, task, for that reason it is SERIALIZABLE
   </td>
  </tr>
  <tr>
   <td><strong>Isolation Level</strong>
   </td>
   <td>SERIALIZABLE
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL Code</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
BEGIN; 
DECLARE @n_id INT,@u_id INT,@member_id1 INT, @member_id2 INT,@member_id3 INT; 
 
SET TRANSACTION ISOLATION SERIALIZABLE; 
 
--Inserts a new notification into notifications table and gets the id of newly added row 
INSERT INTO notifications(text,level,date_,world_id,project_id,task_id) 
VALUES ($text,$level,$date,$world_id,$project_id,$task_id) 
RETURNING id INTO @n_id; 
 
--Get the member ids according to to the not null ids of world/project/task 
SELECT @member_id1=member_id 
FROM world_membership 
WHERE $world_id IS NOT NULL AND id = $world_id; 
 
SELECT @member_id2 = member_id 
FROM project_membership 
WHERE $project_id IS NOT NULL AND id = $project_id; 
 
SELECT @member_id3 = member_id 
FROM task 
WHERE $task_id IS NOT NULL AND id = $task_id; 
 
--Inserts into user_notification members related to the notification 
INSERT INTO user_notification(notification_id,member_id) 
SELECT COALESCE(@member_id1,@member_id2,@member_id3), n_id; 
 
 
COMMIT;
```

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Transaction</strong>
   </td>
   <td>TRAN05
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>Delete account
   </td>
  </tr>
  <tr>
   <td><strong>Justification</strong>
   </td>
   <td>Since deleting an account is perhaps the most sensitive operation we have to handle, there absolutely can’t be any lost updates or interference during it.
   </td>
  </tr>
  <tr>
   <td><strong>Isolation Level</strong>
   </td>
   <td>SERIALIZABLE
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>SQL Code</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >

```sql
BEGIN; 
 
SET TRANSACTION ISOLATION SERIALIZABLE; 
 
--Delete user's personal info 
DELETE FROM user_info WHERE id = $id; 
 
--In case the user is a member, delete their member info 
UPDATE member SET name = "deleted", birthday = NULL, description = NULL, email = NULL, picture = "deleted" WHERE user_id = $id; 
 
--Mark user as deleted 
UPDATE user SET type_ = 'Deleted' WHERE id = $id; 
 
COMMIT;
```

   </td>
  </tr>
</table>



## Annex A. SQL Code


### A.1. Database schema


```sql
DROP SCHEMA IF EXISTS lbaw2314;
CREATE SCHEMA lbaw2314;
SET search_path TO lbaw2314;

DROP TYPE IF EXISTS permission_levels CASCADE;
CREATE TYPE permission_levels AS ENUM ('Member', 'Project Leader', 'World Administrator');
DROP TYPE IF EXISTS notification_levels CASCADE;
CREATE TYPE notification_levels AS ENUM ('Low', 'Medium', 'High');
DROP TYPE IF EXISTS project_status CASCADE;
CREATE TYPE project_status AS ENUM ('Active', 'Archived');
DROP TYPE IF EXISTS user_type CASCADE;
CREATE TYPE user_type AS ENUM ('Member', 'Administrator', 'Blocked', 'Deleted');
DROP TYPE IF EXISTS task_status CASCADE;
CREATE TYPE task_status AS ENUM ('BackLog', 'Upcoming', 'In Progress', 'Finalizing', 'Done');


DROP TABLE IF EXISTS users CASCADE;
CREATE TABLE users(
  id SERIAL PRIMARY KEY,
  created_at DATE NOT NULL DEFAULT CURRENT_DATE,
  type_ user_type NOT NULL,
  CONSTRAINT ck_creation_date CHECK(created_at <= CURRENT_DATE)
);


DROP TABLE IF EXISTS user_info CASCADE;
CREATE TABLE user_info(
  id SERIAL PRIMARY KEY,
  username VARCHAR NOT NULL,
  password VARCHAR NOT NULL,
  user_id INT,
  UNIQUE(username),
  FOREIGN KEY(user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE
);


DROP TABLE IF EXISTS member CASCADE;
CREATE TABLE  member(
  user_id SERIAL PRIMARY KEY,
  name VARCHAR NOT NULL,
  birthday DATE CHECK(birthday <= CURRENT_DATE),
  description VARCHAR,
  picture VARCHAR NOT NULL,
  email VARCHAR,
  UNIQUE(email),
  FOREIGN KEY(user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE
);


DROP TABLE IF EXISTS friend CASCADE;
CREATE TABLE friend(
  member_id INT,
  friend_id INT,
  PRIMARY KEY(member_id,friend_id),
  FOREIGN KEY(member_id) REFERENCES member(user_id) ON UPDATE CASCADE ON DELETE CASCADE,
  FOREIGN KEY(friend_id) REFERENCES member(user_id) ON UPDATE CASCADE ON DELETE CASCADE 
);


DROP TABLE IF EXISTS world CASCADE;
CREATE TABLE world(
  id SERIAL PRIMARY KEY,
  name VARCHAR NOT NULL,
  description VARCHAR,
  created_at DATE DEFAULT CURRENT_DATE NOT NULL CHECK(created_at <= CURRENT_DATE),
  picture VARCHAR NOT NULL,
  owner_id INT NOT NULL,
  FOREIGN KEY(owner_id) REFERENCES member(user_id)
);



DROP TABLE IF EXISTS world_membership CASCADE;
CREATE TABLE world_membership(
  member_id INT,
  world_id INT,
  joined_at DATE DEFAULT CURRENT_DATE NOT NULL CHECK(joined_at <= CURRENT_DATE),
  is_admin BOOLEAN NOT NULL,
  PRIMARY KEY(member_id,world_id),
  FOREIGN KEY (member_id) REFERENCES member(user_id) ON UPDATE CASCADE ON DELETE CASCADE,
  FOREIGN KEY (world_id) REFERENCES world(id) ON UPDATE CASCADE ON DELETE CASCADE
);


DROP TABLE IF EXISTS world_timeline CASCADE;
CREATE TABLE world_timeline(
  id SERIAL PRIMARY KEY,
  date_ DATE NOT NULL DEFAULT CURRENT_DATE CHECK(date_ <= CURRENT_DATE),
  description VARCHAR NOT NULL,
  world_id INT,
  FOREIGN KEY(world_id) REFERENCES World(id)
);

DROP TABLE IF EXISTS favorite_world CASCADE;
CREATE TABLE favorite_world(
  member_id INT,
  world_id INT,
  PRIMARY KEY(member_id, world_id),
  FOREIGN KEY(member_id) REFERENCES member(user_id) ON UPDATE CASCADE ON DELETE CASCADE,
  FOREIGN KEY(world_id) REFERENCES world(id) ON UPDATE CASCADE ON DELETE CASCADE
);

DROP TABLE IF EXISTS project CASCADE;
CREATE TABLE project(
  id SERIAL PRIMARY KEY,
  name VARCHAR NOT NULL,
  status project_status NOT NULL,
  description VARCHAR,
  created_at DATE NOT NULL DEFAULT CURRENT_DATE CHECK(created_at <= CURRENT_DATE),
  picture VARCHAR NOT NULL,
  world_id INT,
  FOREIGN KEY(world_id) REFERENCES world(id) ON UPDATE CASCADE ON DELETE CASCADE
);

DROP TABLE IF EXISTS project_membership CASCADE;
CREATE TABLE project_membership(
  member_id INT,
  project_id INT,
  joined_at DATE DEFAULT CURRENT_DATE NOT NULL CHECK(joined_at <= CURRENT_DATE),
  permission_level permission_levels NOT NULL,
  PRIMARY KEY(member_id,project_id),
  FOREIGN KEY(member_id) REFERENCES member(user_id) ON UPDATE CASCADE ON DELETE CASCADE,
  FOREIGN KEY(project_id) REFERENCES project(id) ON UPDATE CASCADE ON DELETE CASCADE
);

DROP TABLE IF EXISTS favorite_project CASCADE;
CREATE TABLE favorite_project(
  member_id INT,
  project_id INT,
  PRIMARY KEY(member_id, project_id),
  FOREIGN KEY(member_id) REFERENCES member(user_id) ON UPDATE CASCADE ON DELETE CASCADE,
  FOREIGN KEY(project_id) REFERENCES project(id) ON UPDATE CASCADE ON DELETE CASCADE
);

DROP TABLE IF EXISTS task CASCADE;
CREATE TABLE task(
  id SERIAL PRIMARY KEY,
  title VARCHAR NOT NULL,
  description VARCHAR,
  created_at DATE NOT NULL DEFAULT CURRENT_DATE CHECK(created_at <= CURRENT_DATE),
  due_at DATE CHECK(due_at >= created_at),
  status task_status NOT NULL,
  effort INT CHECK(effort >= 0),
  priority VARCHAR,
  project_id INT,
  FOREIGN KEY(project_id) REFERENCES project(id) ON UPDATE CASCADE ON DELETE CASCADE
);

DROP TABLE IF EXISTS assignee CASCADE;
CREATE TABLE assignee(
  member_id INT,
  task_id INT,
  PRIMARY KEY(member_id, task_id),
  FOREIGN KEY(member_id) REFERENCES member(user_id) ON UPDATE CASCADE ON DELETE CASCADE,
  FOREIGN KEY(task_id) REFERENCES task(id) ON UPDATE CASCADE ON DELETE CASCADE
);


DROP TABLE IF EXISTS tag CASCADE;
CREATE TABLE tag(
  id SERIAL PRIMARY KEY,
  name VARCHAR NOT NULL
);

DROP TABLE IF EXISTS world_tag CASCADE;
CREATE TABLE world_tag(
  tag_id INT,
  world_id INT,
  PRIMARY KEY(tag_id, world_id),
  FOREIGN KEY(tag_id) REFERENCES tag(id) ON UPDATE CASCADE ON DELETE CASCADE,
  FOREIGN KEY(world_id) REFERENCES world(id) ON UPDATE CASCADE ON DELETE CASCADE
);

DROP TABLE IF EXISTS project_tag CASCADE;
CREATE TABLE project_tag(
  tag_id INT,
  project_id INT,
  PRIMARY KEY(tag_id, project_id),
  FOREIGN KEY(tag_id) REFERENCES tag(id) ON UPDATE CASCADE ON DELETE CASCADE,
  FOREIGN KEY(project_id) REFERENCES project(id) ON UPDATE CASCADE ON DELETE CASCADE
);

DROP TABLE IF EXISTS member_tag CASCADE;
CREATE TABLE member_tag(
  tag_id INT,
  member_id INT,
  PRIMARY KEY(tag_id, member_id),
  FOREIGN KEY(tag_id) REFERENCES tag(id) ON UPDATE CASCADE ON DELETE CASCADE,
  FOREIGN KEY(member_id) REFERENCES member(user_id) ON UPDATE CASCADE ON DELETE CASCADE
);

DROP TABLE IF EXISTS task_comment CASCADE; 
CREATE TABLE task_comment(
  id SERIAL PRIMARY KEY,
  content VARCHAR NOT NULL,
  date_ DATE NOT NULL DEFAULT CURRENT_DATE CHECK(date_ <= CURRENT_DATE),
  task_id INT NOT NULL,
  member_id INT NOT NULL,
  FOREIGN KEY(task_id) REFERENCES task(id) ON UPDATE CASCADE ON DELETE CASCADE,
  FOREIGN KEY(member_id) REFERENCES member(user_id) ON UPDATE CASCADE ON DELETE CASCADE
);

DROP TABLE IF EXISTS world_comment CASCADE;
CREATE TABLE world_comment(
  id SERIAL PRIMARY KEY,
  content VARCHAR NOT NULL,
  date_ DATE NOT NULL DEFAULT CURRENT_DATE CHECK(date_ <= CURRENT_DATE),
  world_id INT NOT NULL,
  member_id INT,
  FOREIGN KEY(world_id) REFERENCES world(id) ON UPDATE CASCADE ON DELETE CASCADE,
  FOREIGN KEY(member_id) REFERENCES member(user_id) ON UPDATE CASCADE ON DELETE CASCADE
);

DROP TABLE IF EXISTS faq_item CASCADE;
CREATE TABLE faq_item(
  id SERIAL PRIMARY KEY,
  question VARCHAR NOT NULL,
  answer VARCHAR NOT NULL,
  UNIQUE(question)
);

DROP TABLE IF EXISTS notifications CASCADE;
CREATE TABLE notifications(
  id SERIAL PRIMARY KEY,
  text VARCHAR NOT NULL,
  level notification_levels,
  date_ DATE DEFAULT CURRENT_DATE,
  world_id INT DEFAULT NULL,
  project_id INT DEFAULT NULL,
  task_id INT DEFAULT NULL,
  FOREIGN KEY(world_id) REFERENCES world(id),
  FOREIGN KEY(project_id) REFERENCES project(id),
  FOREIGN KEY(task_id) REFERENCES task(id)
);

DROP TABLE IF EXISTS user_notification CASCADE;
CREATE TABLE user_notification(
  notification_id INT,
  member_id INT,
  PRIMARY KEY(notification_id, member_id),
  FOREIGN KEY(notification_id) REFERENCES notifications(id),
  FOREIGN KEY(member_id) REFERENCES member(user_id)
);


/**  TRIGGERS  **/
DROP FUNCTION IF EXISTS check_world_membership() CASCADE;
CREATE FUNCTION check_world_membership() RETURNS TRIGGER AS
$BODY$
BEGIN
  IF NOT EXISTS (SELECT * FROM world_membership JOIN project USING (world_id) WHERE member_id = NEW.member_id AND id = NEW.project_id) THEN
  RAISE EXCEPTION '% DOES NOT BELONG TO PROJECT PARENT', NEW.member_id;
  END IF;
  RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS check_world_membership ON project_membership CASCADE;
CREATE TRIGGER check_world_membership
  BEFORE INSERT ON project_membership
  FOR EACH ROW
  EXECUTE PROCEDURE check_world_membership();


DROP FUNCTION IF EXISTS check_project_membership() CASCADE;
CREATE FUNCTION check_project_membership() RETURNS TRIGGER AS
$BODY$
BEGIN
  IF NOT EXISTS (SELECT * FROM project_membership JOIN task USING (project_id) WHERE member_id = NEW.member_id AND id = NEW.task_id) THEN
  RAISE EXCEPTION '% DOES NOT BELONG TO TASK PARENT', NEW.member_id;
  END IF;
  RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS check_project_membership ON assignee CASCADE;
CREATE TRIGGER check_project_membership
  BEFORE INSERT ON assignee
  FOR EACH ROW
  EXECUTE PROCEDURE check_project_membership();


DROP FUNCTION IF EXISTS check_task_membership() CASCADE;
CREATE FUNCTION check_task_membership() RETURNS TRIGGER AS
$BODY$
BEGIN
  IF NOT EXISTS (SELECT * FROM (assignee a JOIN task t ON t.id = a.task_id) JOIN project_membership m USING (project_id) WHERE a.member_id = NEW.member_id AND a.task_id = NEW.task_id AND (m.member_id = NEW.member_id OR m.permission_level = 'Project Leader')) THEN
  RAISE EXCEPTION '% DOES NOT BELONG TO TASK', NEW.member_id;
  END IF;
  RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS check_task_membership ON task_comment CASCADE;
CREATE TRIGGER check_task_membership
  BEFORE INSERT ON task_comment
  FOR EACH ROW
  EXECUTE PROCEDURE check_task_membership();  


DROP FUNCTION IF EXISTS new_project_log() CASCADE;
CREATE FUNCTION new_project_log() RETURNS TRIGGER AS
$BODY$
BEGIN
  INSERT INTO world_timeline(description, world_id)
  VALUES ('NEW PROJECT CREATED: ' || NEW.name, NEW.world_id);
  RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS new_project_log ON project CASCADE;
CREATE TRIGGER new_project_log
  AFTER INSERT ON project
  FOR EACH ROW
  EXECUTE PROCEDURE new_project_log();


DROP FUNCTION IF EXISTS archived_project_log() CASCADE;
CREATE FUNCTION archived_project_log() RETURNS TRIGGER AS
$BODY$
BEGIN
  INSERT INTO world_timeline(description, world_id)
  VALUES ('PROJECT ARCHIVED: ' || NEW.name, NEW.world_id);
  RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS archived_project_log ON project CASCADE;
CREATE TRIGGER archived_project_log
  AFTER UPDATE ON project
  FOR EACH ROW
  WHEN (NEW.status = 'Archived')
  EXECUTE PROCEDURE archived_project_log();


DROP FUNCTION IF EXISTS world_admin_log() CASCADE;
CREATE FUNCTION world_admin_log() RETURNS TRIGGER AS
$BODY$
BEGIN
  IF NEW.is_admin = TRUE AND (TG_OP = 'INSERT' OR TG_OP = 'UPDATE' AND old.is_admin = FALSE) THEN 
  INSERT INTO world_timeline(description, world_id)
  VALUES ('NEW ADMINISTRATOR: ' || (SELECT username FROM world_membership JOIN user_info ON id = member_id WHERE member_id = NEW.member_id AND world_id = NEW.world_id), NEW.world_id);
  END IF;
  IF TG_OP = 'UPDATE' AND OLD.is_admin = TRUE AND NEW.is_admin = FALSE THEN
  INSERT INTO world_timeline(description, world_id)
  VALUES ('ADMINISTRATOR DEMOTED: ' || (SELECT username FROM world_membership JOIN user_info ON id = member_id WHERE member_id = NEW.member_id AND world_id = NEW.world_id), NEW.world_id);
  END IF;
  RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS world_admin_log ON project CASCADE;
CREATE TRIGGER world_admin_log
  AFTER UPDATE OR INSERT ON world_membership
  FOR EACH ROW
  EXECUTE PROCEDURE world_admin_log();


DROP FUNCTION IF EXISTS check_admin() CASCADE;
CREATE FUNCTION check_admin() RETURNS TRIGGER AS 
$BODY$
BEGIN
  IF (SELECT COUNT(*) FROM users WHERE type_='Administrator') < 2 THEN 
  RAISE EXCEPTION 'Cannot delete when there is only 1 admin';
  END IF;
  RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS check_admin ON users CASCADE;
CREATE TRIGGER check_admin
  BEFORE DELETE ON users
  FOR EACH ROW
  EXECUTE PROCEDURE check_admin();


DROP FUNCTION IF EXISTS delete_notification() CASCADE;
CREATE FUNCTION delete_notification() RETURNS TRIGGER AS
$BODY$
BEGIN
  IF NOT EXISTS (SELECT * FROM user_notification WHERE notification_id = OLD.notification_id) THEN
  DELETE FROM notifications WHERE id = OLD.notification_id;
  END IF;
  RETURN OLD;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS delete_notification ON user_notification CASCADE; 
CREATE TRIGGER delete_notification
  AFTER DELETE ON user_notification
  FOR EACH ROW
  EXECUTE PROCEDURE delete_notification();


DROP FUNCTION IF EXISTS delete_tag() CASCADE;
CREATE FUNCTION delete_tag() RETURNS TRIGGER AS
$BODY$
BEGIN
  IF (NOT EXISTS (SELECT * FROM world_tag WHERE tag_id = OLD.tag_id) AND
  NOT EXISTS (SELECT * FROM member_tag WHERE tag_id = OLD.tag_id) AND
  NOT EXISTS (SELECT * FROM project_tag WHERE tag_id = OLD.tag_id)) THEN
  DELETE FROM tag WHERE id = OLD.tag_id;
  END IF;
  RETURN OLD;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS delete_world_tag ON world_tag CASCADE;
CREATE TRIGGER delete_world_tag
  AFTER DELETE ON world_tag
  FOR EACH ROW
  EXECUTE PROCEDURE delete_tag();

DROP TRIGGER IF EXISTS delete_project_tag ON project_tag CASCADE;
CREATE TRIGGER delete_project_tag
  AFTER DELETE ON project_tag
  FOR EACH ROW
  EXECUTE PROCEDURE delete_tag();

DROP TRIGGER IF EXISTS delete_member_tag ON member_tag CASCADE;
CREATE TRIGGER delete_member_tag
  AFTER DELETE ON member_tag
  FOR EACH ROW
  EXECUTE PROCEDURE delete_tag();

DROP INDEX IF EXISTS task_project CASCADE;
CREATE INDEX task_project ON task USING hash (project_id);

DROP INDEX IF EXISTS project_world CASCADE;
CREATE INDEX project_world ON project USING hash (world_id);

DROP INDEX IF EXISTS member_world CASCADE;
CREATE INDEX member_world ON world_membership USING hash (member_id);

ALTER TABLE world ADD COLUMN tsvectors TSVECTOR;

DROP FUNCTION IF EXISTS world_search_update() CASCADE;
CREATE FUNCTION world_search_update() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
            setweight(to_tsvector('english', NEW.name), 'A') ||
            setweight(to_tsvector('english', NEW.description), 'B')
        );
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.name <> OLD.name OR NEW.obs <> OLD.obs) THEN
            NEW.tsvectors = (
                setweight(to_tsvector('english', NEW.name), 'A') ||
                setweight(to_tsvector('english', NEW.description), 'B')
            );
        END IF;
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS world_search_update ON world CASCADE;
CREATE TRIGGER world_search_update
  BEFORE INSERT OR UPDATE ON world
  FOR EACH ROW
  EXECUTE PROCEDURE world_search_update();

DROP INDEX IF EXISTS world_search_idx CASCADE;
CREATE INDEX world_search_idx ON world USING GIN (tsvectors);

ALTER TABLE task ADD COLUMN tsvectors TSVECTOR;

DROP FUNCTION IF EXISTS task_search_update() CASCADE;
CREATE FUNCTION task_search_update() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
            setweight(to_tsvector('english', NEW.title), 'A') ||
            setweight(to_tsvector('english', NEW.description),'B')
        );
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.name <> OLD.name OR NEW.obs <> OLD.obs) THEN
            NEW.tsvectors = (
                setweight(to_tsvector('english', NEW.title), 'A') ||
                setweight(to_tsvector('english', NEW.description), 'B')
            );
        END IF;
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS task_search_update ON task CASCADE;
CREATE TRIGGER task_search_update
  BEFORE INSERT OR UPDATE ON task
  FOR EACH ROW
  EXECUTE PROCEDURE task_search_update();

DROP INDEX IF EXISTS task_search_idx CASCADE;
CREATE INDEX task_search_idx ON task USING GIN (tsvectors);
```



### A.2. Database population


```sql
-- Sample data for the 'users' table
INSERT INTO users (type_) VALUES
    ('Member'),
    ('Administrator'),
    ('Member'),
    ('Member');

-- Sample data for the 'user_info' table
INSERT INTO user_info (username, password, user_id) VALUES
    ('user1', 'password1', 1),
    ('admin1', 'adminpass1', 2),
    ('user2', 'password2', 3),
    ('user3', 'password3', 4);

-- Sample data for the 'member' table
INSERT INTO member (user_id, name, birthday, description, picture, email) VALUES
    (1, 'John Doe', '1990-05-15', 'Member 1 Description', 'image1.jpg', 'user1@example.com'),
    (3, 'Alice Smith', '1985-12-30', 'Member 2 Description', 'image2.jpg', 'user2@example.com'),
    (4, 'Bob Johnson', '1992-08-20', 'Member 3 Description', 'image3.jpg', 'user3@example.com');

-- Sample data for the 'friend' table (assuming members are friends with each other)
INSERT INTO friend (member_id, friend_id) VALUES
    (1, 3),
    (3, 4);

-- Sample data for the 'world' table
INSERT INTO world (name, description, picture, owner_id) VALUES
    ('World 1', 'Description of World 1', 'world_image1.jpg', 1),
    ('World 2', 'Description of World 2', 'world_image2.jpg', 3);

-- Sample data for the 'world_membership' table (assuming members are part of worlds)
INSERT INTO world_membership (member_id, world_id, is_admin) VALUES
    (1, 1, true),
    (3, 1, false),
    (3, 2, true),
    (4, 2, false);

-- Sample data for the 'world_timeline' table
INSERT INTO world_timeline (date_, description, world_id) VALUES
    ('2023-01-01', 'Event in World 1', 1),
    ('2023-02-15', 'Event in World 2', 2);

-- Sample data for the 'favorite_world' table
INSERT INTO favorite_world (member_id, world_id) VALUES
    (1, 2),
    (3, 1);

-- Sample data for the 'project' table
INSERT INTO project (name, status, description, picture, world_id) VALUES
    ('Project 1', 'Active', 'Description of Project 1', 'project_image1.jpg', 1),
    ('Project 2', 'Active', 'Description of Project 2', 'project_image2.jpg', 2);

-- Sample data for the 'project_membership' table (assuming members are part of projects)
INSERT INTO project_membership (member_id, project_id, permission_level) VALUES
    (1, 1, 'Project Leader'),
    (3, 1, 'Member'),
    (3, 2, 'Project Leader'),
    (4, 2, 'Member');

-- Sample data for the 'favorite_project' table
INSERT INTO favorite_project (member_id, project_id) VALUES
    (1, 1),
    (3, 2);

-- Sample data for the 'task' table
INSERT INTO task (title, description, due_at, status, effort, priority, project_id) VALUES
    ('Task 1', 'Description of Task 1', '2024-03-15', 'Upcoming', 5, 'High', 1),
    ('Task 2', 'Description of Task 2', '2024-04-01', 'In Progress', 8, 'Medium', 2);

-- Sample data for the 'assignee' table (assigning tasks to members)
INSERT INTO assignee (member_id, task_id) VALUES
    (1, 1),
    (3, 2);

-- Sample data for the 'tag' table
INSERT INTO tag (name) VALUES
    ('Tag 1'),
    ('Tag 2'),
    ('Tag 3');

-- Sample data for the 'world_tag' table (associating tags with worlds)
INSERT INTO world_tag (tag_id, world_id) VALUES
    (1, 1),
    (2, 1),
    (2, 2);

-- Sample data for the 'project_tag' table (associating tags with projects)
INSERT INTO project_tag (tag_id, project_id) VALUES
    (2, 1),
    (1, 2),
    (3, 2);

-- Sample data for the 'member_tag' table (associating tags with members)
INSERT INTO member_tag (tag_id, member_id) VALUES
    (1, 1),
    (2, 1),
    (2, 3);

-- Sample data for the 'task_comment' table (comments on tasks)
INSERT INTO task_comment (content, date_, task_id, member_id) VALUES
    ('Comment 1 on Task 1', '2023-03-01', 1, 1),
    ('Comment 2 on Task 2', '2023-04-02', 2, 3);

-- Sample data for the 'world_comment' table (comments on worlds)
INSERT INTO world_comment (content, date_, world_id, member_id) VALUES
    ('Comment 1 on World 1', '2023-01-05', 1, 1),
    ('Comment 2 on World 2', '2023-02-20', 2, 3),
    ('Guest comment 1 on World 1', '2023-01-05', 1, NULL);

-- Sample data for the 'faq_item' table
INSERT INTO faq_item (question, answer) VALUES
    ('FAQ 1 Question', 'FAQ 1 Answer'),
    ('FAQ 2 Question', 'FAQ 2 Answer');

-- Sample data for the 'notifications' table
INSERT INTO notifications (text, level, world_id, project_id, task_id) VALUES
    ('Notification 1', 'Low', 1, NULL, NULL),
    ('Notification 2', 'Medium', NULL, 1, NULL);

-- Sample data for the 'user_notification' table (associating notifications with members)
INSERT INTO user_notification (notification_id, member_id) VALUES
    (1, 1),
    (2, 3);
```



## Revision history

**	**

No changes made to the document yet , 22/10/2023

GROUP2314, 05/10/2023



* Afonso Osorio, [up202108700@fe.up.pt](mailto:up202108700@fe.up.pt) 
* HaoChang Fu, [up202108730@fe.up.pt](mailto:up202108730@fe.up.pt) 
* Isabel Moutinho, [up202108767@fe.up.pt](mailto:up202108767@fe.up.pt) (editor)
* Tiago Cruz, [up202108810@fe.up.pt](mailto:up202108810@fe.up.pt)