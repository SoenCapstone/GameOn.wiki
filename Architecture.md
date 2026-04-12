## a. Architecture Layer

<img width="979" height="946" alt="image" src="https://github.com/user-attachments/assets/9a026dc3-7e62-4aa3-b1b2-79f2d866a451" />

This is a digram of the architecture

### System Block Diagram

![Front-end and Back-end components](https://github.com/SoenCapstone/GameOn/blob/main/Documentation/Design/Architecture/overall_block_diagram.png)

This diagram shows the various components for the front-end and back-end.

## b. UML Class Diagram

### General Domain Model

This is a general domain model of the application

<img width="3469" height="2427" alt="image" src="https://github.com/user-attachments/assets/f3e5b43b-7b1c-4495-96a7-46726c3d0f26" />

### User Domain – Class Diagram

The **User domain** is responsible for user management and authentication within the system.  
It defines the data structures and logic for handling user creation, updates, retrieval, and synchronization with external authentication providers such as **Clerk**.  

### Overview
This diagram illustrates the main classes and relationships that define how user data flows through the system 

### Diagram
<img width="1500" height="1700" alt="java" src="https://github.com/user-attachments/assets/44b16fbb-df21-4a87-b6bc-1a2a08d3444d" />

---

### Team Domain – Class Diagram

The **Team domain** defines the structure and relationships for teams, players, and their interactions within the system.

### Overview
This diagram shows how the team service manages entities like **Team**, **Member**, as well as how they connect to persistence and API layers.

### Diagram

<img width="1500" height="2500" alt="team_class_diagram" src="https://github.com/user-attachments/assets/880e7691-9f1a-41ff-85a0-109e93e28d48" />


---

## c. Interaction/Sequence Diagrams

### General User Interaction Sequence

![Generic interaction flow](https://github.com/SoenCapstone/GameOn/blob/main/Documentation/Design/Architecture/overall_interaction.png)

This diagram shows the general sequence for a user's interaction with our app and how the request pipeline goes from the front-end to the back-end.

### Sign Up Sequence Diagram 
<img width="1238" height="900" alt="image" src="https://github.com/user-attachments/assets/ceae1b54-21c4-4fbe-aae5-4c971fa85b61" />

### Sign In Sequence Diagram
<img width="990" height="523" alt="image" src="https://github.com/user-attachments/assets/20f29da1-f55f-427b-9897-d3384f4c0864" />

### Team Creation System Sequence Diagram
<img width="1060" height="839" alt="image" src="https://github.com/user-attachments/assets/c6fa37e9-1872-423c-aec5-dd86b1268f1f" />

### Team Search Sequence Diagram
<img width="1096" height="429" alt="Image" src="https://github.com/user-attachments/assets/f37361dc-0432-49fb-a6b7-36e98fcc4fb8" />

### Messaging - Direct Message Sequence Diagram

This diagram shows how two users exchange direct messages in real time using WebSockets, and how messages are persisted so they can be reloaded after refresh/reconnect.

<img width="1536" height="1069" alt="Direct Message Sequence Diagram" src="https://github.com/user-attachments/assets/41671e56-51eb-4d10-9aae-bed07ceb2840" />

### Messaging - Team/Event Group Chat Sequence Diagram

This diagram shows how a team owner creates a group chat, how team members subscribe and exchange messages in real time, and how the `isEvent=true` rule locks membership from new additions.

<img width="1598" height="1571" alt="Messaging - Team:Event Group Chat Sequence Diagram" src="https://github.com/user-attachments/assets/a12fdc97-61a6-4ae4-b258-9f337b6a344e" />

### Payment
<img width="2238" height="1879" alt="payment diagram" src="https://github.com/user-attachments/assets/78cd7d9d-7f0b-4809-812f-36ba88f84025" />

### Team Match
<img width="1864" height="3726" alt="team_match" src="https://github.com/user-attachments/assets/36d491d6-ed76-4757-afdb-6aaf245be78e" />

### League Match
<img width="1555" height="2518" alt="league match" src="https://github.com/user-attachments/assets/34db2ce9-4f8b-449b-8294-9674f8bfdcf0" />



---
## d. Use Case Diagrams

### Messaging - Use Case Diagram

This diagram summarizes the messaging features supported: direct chat, team group chat, event chat constraints, and message history retrieval.

<img width="812" height="1012" alt="Messaging - Use Case Diagram" src="https://github.com/user-attachments/assets/6c2ed762-1a57-4430-a8b3-39f0c92490b9" />

---
## e. ER Diagram

### This is the current design for entity-relationship diagram describing the futre plans for the systems.

<img width="1250" height="426" alt="image" src="https://github.com/user-attachments/assets/e02898e6-5a1c-4612-b692-77dcc8480c3d" />

### This is the current ERD related to the Matches entity:
<img width="1250" height="426" alt="SOEN490_GameOn_Matches" src="https://github.com/user-attachments/assets/e9bcec6f-f4b3-4692-9a3b-05c3a31a887c" />

### This is the current ERD relating to Space Posting:
<img width="772" height="326" alt="image" src="https://github.com/user-attachments/assets/37f721ae-1ca7-4708-bef8-02a832d7d910" />

### This is the current ERD relating to the play maker
<img width="1767" height="263" alt="image" src="https://github.com/user-attachments/assets/48e1eec6-1b4b-42d8-9f97-7f8020f27460" />


