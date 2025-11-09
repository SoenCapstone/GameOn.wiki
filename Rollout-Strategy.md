## a. Security

The rollout plan focuses on keeping all user data, tokens, and system information safe during deployment.  

All important credentials (like API keys, database URLs, and Clerk tokens) are stored securely using environment files and **GitHub Secrets**.  
The system uses **HTTPS** to make sure all communication between the app and the backend is protected.  
**Clerk** manages user authentication and makes sure only verified users can log in and stay connected securely.  
**Role-based access control (RBAC)** is used to control who can do what in the app (for example, Admin, Coach, Player).  
The **API Gateway** built in Spring Boot handles all requests from the app and checks permissions before allowing access to any of the **Go microservices**.  
Each service runs inside its own **Docker container** to keep things separate and safe.  
We also use **Dependabot** and **CodeQL** in GitHub to automatically find and alert us about security issues or vulnerable dependencies.

**Main Risk:**  
There was a risk of exposing credentials or mismanaging authentication when switching from Keycloak to Clerk.

**Mitigation:**  
We fixed this by moving all tokens and secrets into secure GitHub storage and refactoring the authentication flow early in the project #136  
The API Gateway now verifies every request, and Clerk handles authentication end-to-end, reducing the risk of token leaks or insecure sessions.

---

## b. Performance

The goal is to make sure GameOn runs smoothly and quickly for all users.  

The app uses **Docker Compose** to run all microservices in a stable and consistent way across different setups.  
**JMeter** is used to test how the system performs with many users at once.  
The **API Gateway** helps reduce response time by routing requests efficiently and avoiding repeated calls.  
Each Go service is designed to be fast and lightweight.  
On the frontend, **React Native/Expo** uses lazy loading and optimized builds so the app opens faster and runs better.  
**GitHub Actions** runs automated tests (unit, integration, and end-to-end) every time new code is pushed.  
**SonarCloud** checks performance, code quality, and test coverage before anything is merged.

**Benchmark Target:**  
The platform should handle around **100 users at the same time**, with API response times under **500 ms** during tests.

---

## c. Deployment Plan

Deployment is done step by step to make sure everything works correctly before the public release.

### **Release Phases**
1. **Stakeholder Release** – first version shared with supervisors to review and approve.  
2. **Internal Testing** – tested by the team to fix bugs and check main features.  
3. **Alpha Release** – shared with a small group of trusted testers for feedback.  
4. **Beta Release** – wider release for more users to test before final launch.  
5. **Full Production Release** – the final version released after all tests pass.

### **Infrastructure Overview**
- **Microservices:** Multiple **Go backend services** (like user, team, league) connected through a **Spring Boot API Gateway**.  
- **CI/CD:** Uses **GitHub Actions** to automatically build, test, and deploy the project.  
- **Testing:** Automated testing done with **Jest**, **JUnit**, **Cypress**, and **Go test**.  
- **Containerization:** Each service builds a **Docker image**, and all are tested together in staging before release.  
- **Monitoring:** Logs and health checks are done through the API Gateway and container logs.  
- **Rollback:** If deployment fails, GitHub restores the last working version automatically.