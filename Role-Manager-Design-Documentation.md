## Overview

The Role Manager is an independent microservice responsible for managing user access levels and permissions across the GameOn platform.
It implements a Role-Based Access Control (RBAC) model, defining roles (e.g., Admin, Coach, Player) and associating them with permissions (e.g., CREATE_LEAGUE, EDIT_TEAM, VIEW_STATS).

Instead of storing roles directly in the User entity, all user-role relationships are managed through RoleAssignments, making sure full separation between user data and access control logic.



## System Components

User: Represents a platform member; can hold multiple roles.

Role: A logical grouping of permissions (e.g., Admin, Coach, Player).

Permission: A specific action a role is allowed to perform (e.g., CREATE_LEAGUE, EDIT_SCHEDULE).

League: Represents a sports league owned by a user or organization and composed of teams.

Team: Represents a collection of users participating in a league.

RoleManagerService: Handles role assignment, removal, and permission validation logic.

RoleController: Exposes REST endpoints for managing roles and permissions.

Repositories: Provide CRUD access to User, Role, and Permission entities.

## UML Class Diagram

The following diagram illustrates the key entities and relationships within the Role Manager system:

<img width="1448" height="409" alt="Screenshot 2025-11-05 at 5 58 19 PM" src="https://github.com/user-attachments/assets/469a4084-d24b-41ec-aff1-d2fa3caaee49" />


