## a. Architecture Layer

### System Block Diagram

![Front-end and Back-end components](https://github.com/SoenCapstone/GameOn/blob/main/Documentation/Design/Architecture/overall_block_diagram.png)

This diagram shows the various components for the front-end and back-end.

## b. UML Class Diagram

# User Domain – Class Diagram

The **User domain** is responsible for user management and authentication within the system.  
It defines the data structures and logic for handling user creation, updates, retrieval, and synchronization with external authentication providers such as **Clerk**.  

---

## Overview
This diagram illustrates the main classes and relationships that define how user data flows through the system 

---

## Diagram
<img width="1500" height="1700" alt="java" src="https://github.com/user-attachments/assets/44b16fbb-df21-4a87-b6bc-1a2a08d3444d" />



---

# Team Domain – Class Diagram

The **Team domain** defines the structure and relationships for teams, players, and their interactions within the system.

---

## Overview
This diagram shows how the team service manages entities like **Team**, **Member**, as well as how they connect to persistence and API layers.

---

## Diagram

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

