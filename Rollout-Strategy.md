# Rollout Strategy

## a. Security

The rollout strategy prioritizes protecting user data, authentication tokens, and environment secrets throughout the deployment lifecycle.

All sensitive credentials (API keys, database URLs, Clerk tokens, etc.) are securely managed through environment files and **GitHub Secrets** within CI/CD workflows.  
The system enforces **HTTPS-only communication** to ensure secure data exchange between frontend and backend services.  
**Clerk authentication** handles secure session management, token validation, and user identity across all platforms.  
**Role-based access control (RBAC)** is enforced through the Role Manager service, allowing only authorized roles (Admin, Coach, Player) to access restricted endpoints.  
The **API Gateway** (Spring Boot) serves as a unified entry point for all frontend requests, handling centralized authentication and authorization while protecting the internal **Go microservices** (e.g., user-service, team-service) from direct exposure.  
Each microservice runs in an **isolated Docker container**, minimizing cross-service vulnerabilities.  
Additionally, **Dependabot** and **CodeQL scanning** are enabled on GitHub to automatically detect dependency vulnerabilities and security risks.

**Main Risk:**  
Unauthorized access or credential exposure during the migration from Keycloak to Clerk.

**Mitigation:**  
This risk was mitigated by refactoring the entire authentication flow early in the project (PR #136).  
Tokens are validated at the API Gateway, and all secrets are injected securely from GitHub.  
Authentication is now fully handled by Clerk’s SDK and backend token verification middleware, preventing misuse or insecure session handling.

---

## b. Performance

The GameOn platform is designed to be efficient and scalable, ensuring optimal performance across all environments.

The system runs all microservices using **Docker Compose**, guaranteeing consistent configurations during local and test deployments.  
**Load testing** is performed using **JMeter** to simulate concurrent users performing real actions, such as team creation or league management.  
**Caching and Gateway routing** help reduce latency and improve overall response time.  
Each Go microservice is optimized for lightweight concurrency and efficient REST handling.  
The **frontend (React Native/Expo)** uses lazy loading, static bundling, and component-level rendering to improve app responsiveness.  
**GitHub Actions** automates all testing, including unit, integration, and end-to-end (E2E) validation.  
**SonarCloud** enforces quality gates, code coverage, and performance metrics before merges.

**Benchmark Target:**  
The system should comfortably support **100 concurrent users** during load testing with stable API response times below **500 ms**.

---

## c. Deployment Plan

Deployment is executed in multiple stages to ensure a controlled, stable rollout and high-quality releases.

### **Release Phases**
1. **Stakeholder Release** – internal release for supervisors and leads to verify stability and correctness.  
2. **Internal Testing** – deployed for the development team to test end-to-end functionality and user experience.  
3. **Alpha Release** – limited release to trusted non-developer testers for early feedback.  
4. **Beta Release** – broader test environment for external validation and usability testing.  
5. **Full Production Release** – final stable rollout after successful testing and approval.

### **Infrastructure Overview**
- **Microservices:** Multiple **Go-based backend services** for user, team, and league management, with a **Spring Boot API Gateway** for centralized routing and authentication.  
- **CI/CD:** Managed entirely through **GitHub Actions**, automating build, linting, testing, and container deployment workflows.  
- **Testing & Validation:** Includes **Jest**, **JUnit**, **Cypress**, and **Go test** frameworks across all services.  
- **Containerization:** Each service builds its own **Docker image**; staging environments are created via Docker Compose for integration testing.  
- **Monitoring:** Logs and service health checks are performed through the API Gateway and container monitoring tools.  
- **Rollback Strategy:** Failed deployments automatically revert to the last stable container image and code state to maintain uptime.