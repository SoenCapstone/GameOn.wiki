## Overview

The Role Manager is responsible for managing user access levels and permissions throughout the GameOn platform.
It defines roles (e.g., Admin, Coach, Player) and associates them with specific permissions such as creating leagues, editing teams, or viewing stats.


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

<img width="1272" height="1134" alt="UmlRoleManager drawio" src="https://github.com/user-attachments/assets/eacfbbea-5907-4218-9fe3-d51ee8f29519" />

A
