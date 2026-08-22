# Vaibhav Commit Reconstruction Plan

## Purpose

This plan is for the `feature/vaibhav-auth-gateway` branch of `Final-Stop-N-Rest`.

The branch starts from the existing initial project structure. The completed FYNDNA project is used only as the source/reference for the implementation.

This is a **reconstructed development sequence**, not a claim that these exact commits were historically written in this order. Do not backdate commits or impersonate another contributor.

---

# 1. Branch Setup

```bash
git checkout develop
git pull origin develop
git checkout feature/vaibhav-auth-gateway
git pull origin feature/vaibhav-auth-gateway
```

Before every commit:

```bash
git status
git diff
```

After every commit:

```bash
git log --oneline -5
git push origin feature/vaibhav-auth-gateway
```

---

# 2. Commit Sequence

Recommended sequence:

1. Auth domain and DTOs
2. Registration/login/security service
3. Frontend authentication
4. DTO/entity refactor and Lombok-free implementation
5. API Gateway routing and JWT filter
6. Default/admin initialization
7. Staff identity and assigned-hotel support
8. Auth/gateway tests and final cleanup

Do not copy the complete final project into this branch.

---

# COMMIT 1

## `feat(auth): add user domain and authentication DTOs`

### Files to add from final project

Copy these **complete files** because they are new relative to the initial repository:

```text
auth-service/src/main/java/com/stopNrest/auth_service/entity/User.java
auth-service/src/main/java/com/stopNrest/auth_service/entity/Role.java
auth-service/src/main/java/com/stopNrest/auth_service/entity/UserStatus.java
auth-service/src/main/java/com/stopNrest/auth_service/repository/UserRepository.java

auth-service/src/main/java/com/stopNrest/auth_service/dto/LoginRequest.java
auth-service/src/main/java/com/stopNrest/auth_service/dto/RegisterRequest.java
auth-service/src/main/java/com/stopNrest/auth_service/dto/AuthResponse.java
auth-service/src/main/java/com/stopNrest/auth_service/dto/ApiResponse.java
auth-service/src/main/java/com/stopNrest/auth_service/dto/UserDto.java
```

### Source

Use the corresponding files from:

```text
FYNDNA_Project/auth-service/...
```

### Important line references in the final source

```text
User.java              lines 1-228
Role.java              lines 1-8
UserStatus.java        lines 1-6
UserRepository.java    lines 1-19
LoginRequest.java      lines 1-41
RegisterRequest.java   lines 1-135
AuthResponse.java      lines 1-44
ApiResponse.java       lines 1-50
UserDto.java           lines 1-154
```

For these files, copy the entire file rather than trying to paste individual methods. They are new files in the team repository.

### Commands

```bash
git add auth-service/src/main/java/com/stopNrest/auth_service/entity/
git add auth-service/src/main/java/com/stopNrest/auth_service/repository/UserRepository.java
git add auth-service/src/main/java/com/stopNrest/auth_service/dto/
git commit -m "feat(auth): add user domain and authentication DTOs"
git push origin feature/vaibhav-auth-gateway
```

---

# COMMIT 2

## `feat(auth): implement registration login and JWT security`

### New files

Copy these complete files:

```text
auth-service/src/main/java/com/stopNrest/auth_service/service/AuthService.java
auth-service/src/main/java/com/stopNrest/auth_service/controller/AuthController.java
auth-service/src/main/java/com/stopNrest/auth_service/security/SecurityConfig.java
auth-service/src/main/java/com/stopNrest/auth_service/security/JwtUtils.java
auth-service/src/main/java/com/stopNrest/auth_service/security/CustomUserDetails.java
auth-service/src/main/java/com/stopNrest/auth_service/security/CustomUserDetailsService.java
auth-service/src/main/java/com/stopNrest/auth_service/security/JwtAuthenticationFilter.java
auth-service/src/main/java/com/stopNrest/auth_service/exception/UserAlreadyExistsException.java
auth-service/src/main/java/com/stopNrest/auth_service/exception/ResourceNotFoundException.java
auth-service/src/main/java/com/stopNrest/auth_service/exception/GlobalExceptionHandler.java
auth-service/src/main/java/com/stopNrest/auth_service/config/DataInitializer.java
```

### Final source line references

```text
AuthService.java                 1-156
AuthController.java              1-57
SecurityConfig.java              1-66
JwtUtils.java                    1-91
CustomUserDetails.java           1-58
CustomUserDetailsService.java    1-27
JwtAuthenticationFilter.java     1-63
GlobalExceptionHandler.java      1-53
DataInitializer.java             1-76
```

### What this commit implements

```text
Registration
Login
Password encoding
JWT creation
JWT validation
Spring Security configuration
Authenticated user lookup
Global auth exceptions
```

### Commands

```bash
git add auth-service/src/main/java/com/stopNrest/auth_service/service/
git add auth-service/src/main/java/com/stopNrest/auth_service/controller/
git add auth-service/src/main/java/com/stopNrest/auth_service/security/
git add auth-service/src/main/java/com/stopNrest/auth_service/exception/
git add auth-service/src/main/java/com/stopNrest/auth_service/config/
git commit -m "feat(auth): implement registration login and JWT security"
git push origin feature/vaibhav-auth-gateway
```

---

# COMMIT 3

## `feat(frontend): implement authentication flow`

### New/modified files

Copy these files from the final project:

```text
frontend/src/context/AuthContext.jsx
frontend/src/components/ProtectedRoute.jsx
frontend/src/api/axiosClient.js
frontend/src/pages/Login.jsx
frontend/src/pages/Register.jsx
frontend/src/pages/Dashboard.jsx
frontend/src/App.jsx
frontend/src/main.jsx
```

### Final source line references

```text
AuthContext.jsx       lines 1-85
ProtectedRoute.jsx    lines 1-25
axiosClient.js        lines 1-35
Login.jsx             lines 1-100
Register.jsx          lines 1-155
Dashboard.jsx         lines 1-118
App.jsx               inspect complete final file
main.jsx              inspect complete final file
```

### What this commit implements

```text
Login UI
Registration UI
JWT storage
Authenticated user context
Axios Authorization interceptor
Protected routes
Dashboard routing
```

### Commands

```bash
git add frontend/src/context/AuthContext.jsx
git add frontend/src/components/ProtectedRoute.jsx
git add frontend/src/api/axiosClient.js
git add frontend/src/pages/Login.jsx frontend/src/pages/Register.jsx frontend/src/pages/Dashboard.jsx
git add frontend/src/App.jsx frontend/src/main.jsx
git commit -m "feat(frontend): implement authentication flow"
git push origin feature/vaibhav-auth-gateway
```

---

# COMMIT 4

## `refactor(auth): remove Lombok and stabilize DTO entity methods`

This commit demonstrates a **modified-file commit**. Do NOT replace unrelated work from later commits.

### Files modified

```text
auth-service/pom.xml
auth-service/src/main/java/com/stopNrest/auth_service/dto/ApiResponse.java
auth-service/src/main/java/com/stopNrest/auth_service/dto/AuthResponse.java
auth-service/src/main/java/com/stopNrest/auth_service/dto/LoginRequest.java
auth-service/src/main/java/com/stopNrest/auth_service/dto/RegisterRequest.java
auth-service/src/main/java/com/stopNrest/auth_service/dto/UserDto.java
auth-service/src/main/java/com/stopNrest/auth_service/entity/User.java
```

### Exact important changes

For the DTO files, the relevant final sections are:

```text
ApiResponse.java       constructor/getters/setters/builder: roughly lines 8-50
AuthResponse.java      constructor/getters/setters/builder: roughly lines 8-44
LoginRequest.java      constructor/getters/setters: roughly lines 8-41
RegisterRequest.java   constructor/getters/setters/builder: roughly lines 28-135
UserDto.java           constructors/getters/setters/builder: inspect final file
User.java              getters/setters/builder: lines 75-228
```

The important change is replacing Lombok-generated behavior with explicit Java constructors, getters, setters and builders.

### Do NOT do this

Do not simply overwrite files after Commit 2 without checking the diff.

Use:

```bash
git diff
```

and confirm that the only changes are the Lombok removal/manual-method changes.

### Commands

```bash
git add auth-service/pom.xml
git add auth-service/src/main/java/com/stopNrest/auth_service/dto/
git add auth-service/src/main/java/com/stopNrest/auth_service/entity/User.java
git commit -m "refactor(auth): remove Lombok and stabilize DTO entity methods"
git push origin feature/vaibhav-auth-gateway
```

---

# COMMIT 5

## `feat(gateway): configure routing and JWT authentication filter`

### Modified files

```text
api-gateway/pom.xml
```

Important final changes include:

```text
Java 17 configuration
Eureka client dependency
JJWT dependencies
```

### New files

```text
api-gateway/src/main/java/com/stopNrest/api_gateway/filter/JwtUtil.java
api-gateway/src/main/java/com/stopNrest/api_gateway/filter/RouteValidator.java
api-gateway/src/main/java/com/stopNrest/api_gateway/filter/AuthGlobalFilter.java
api-gateway/src/main/java/com/stopNrest/api_gateway/controller/HealthController.java
api-gateway/src/main/resources/application-dev.yml
api-gateway/src/main/resources/application-test.yml
api-gateway/src/main/resources/application.yml
api-gateway/Dockerfile
```

### Exact final source line references

```text
JwtUtil.java            lines 1-40
RouteValidator.java     lines 1-24
AuthGlobalFilter.java   lines 1-71
HealthController.java   lines 1-22
application-dev.yml     lines 1-66
```

### Gateway responsibilities

```text
Validate Bearer token
Reject missing token
Reject invalid token
Read userId from JWT
Read role from JWT
Forward loggedInUser
Forward loggedInRole
Route requests to microservices
```

### Commands

```bash
git add api-gateway/pom.xml
git add api-gateway/src/main/java/com/stopNrest/api_gateway/filter/
git add api-gateway/src/main/java/com/stopNrest/api_gateway/controller/HealthController.java
git add api-gateway/src/main/resources/
git add api-gateway/Dockerfile
git commit -m "feat(gateway): configure routing and JWT authentication filter"
git push origin feature/vaibhav-auth-gateway
```

---

# COMMIT 6

## `feat(auth): seed default administrator account`

### Modified file

```text
auth-service/src/main/java/com/stopNrest/auth_service/config/DataInitializer.java
```

### Exact change

The final project adds the default SuperAdmin block around **lines 50-63** of the final file:

```java
if (!userRepository.existsByUsername("superadmin")) {
    User superAdmin = User.builder()
            .username("superadmin")
            .email("superadmin@stopnrest.com")
            .passwordHash(passwordEncoder.encode("Admin@123"))
            .phone("9999999999")
            .role(Role.ADMIN)
            .status(UserStatus.ACTIVE)
            .build();
    userRepository.save(superAdmin);
}
```

Do not replace the whole `DataInitializer.java` file. Add this block to the version already present on your branch.

### Commands

```bash
git add auth-service/src/main/java/com/stopNrest/auth_service/config/DataInitializer.java
git commit -m "feat(auth): seed default administrator account"
git push origin feature/vaibhav-auth-gateway
```

> For a real deployment, credentials should come from environment variables. The above values are only part of the reconstructed project reference.

---

# COMMIT 7

## `feat(auth): support hotel staff identity and assigned hotel`

This is the auth-side part of the Staff feature. Tanmay owns the hotel-side ownership validation and Staff/Owner UI. Vaibhav owns the user identity model and auth token information.

### Files

```text
auth-service/src/main/java/com/stopNrest/auth_service/entity/User.java
auth-service/src/main/java/com/stopNrest/auth_service/dto/RegisterRequest.java
auth-service/src/main/java/com/stopNrest/auth_service/dto/UserDto.java
auth-service/src/main/java/com/stopNrest/auth_service/service/AuthService.java
auth-service/src/main/java/com/stopNrest/auth_service/controller/AuthController.java
auth-service/src/main/java/com/stopNrest/auth_service/security/JwtUtils.java
api-gateway/src/main/java/com/stopNrest/api_gateway/filter/AuthGlobalFilter.java
```

### Important final lines

`User.java`:

```text
26-27    assignedHotelId field
116-122  assignedHotelId getter/setter
167      builder field
198-201  builder method
```

`RegisterRequest.java`:

```text
26       assignedHotelId field
31-38    constructor parameter/assignment
81-87    getter/setter
99       builder field
126-129  builder method
131-133  build method
```

`UserDto.java`:

```text
assignedHotelId field and its constructor/getter/setter/builder sections
```

`AuthService.java`:

```text
45-95    privileged-role and hotel assignment validation
97-105   save assignedHotelId on User
144-154  return assignedHotelId in UserDto
```

`JwtUtils.java`:

```text
inspect the final claims-building section and ensure assigned hotel context is included in the token where applicable
```

`AuthGlobalFilter.java`:

```text
around lines 40-55, preserve the downstream user/role context headers
```

### Important ownership boundary

Vaibhav's branch should own the **auth-service representation** of:

```text
HOTEL_STAFF
assignedHotelId
JWT user identity
```

Tanmay's branch should own:

```text
hotel ownership
staff dashboard
staff hotel authorization
hotel-side validation
```

### Commands

```bash
git add auth-service/src/main/java/com/stopNrest/auth_service/entity/User.java
git add auth-service/src/main/java/com/stopNrest/auth_service/dto/RegisterRequest.java
git add auth-service/src/main/java/com/stopNrest/auth_service/dto/UserDto.java
git add auth-service/src/main/java/com/stopNrest/auth_service/service/AuthService.java
git add auth-service/src/main/java/com/stopNrest/auth_service/controller/AuthController.java
git add auth-service/src/main/java/com/stopNrest/auth_service/security/JwtUtils.java
git add api-gateway/src/main/java/com/stopNrest/api_gateway/filter/AuthGlobalFilter.java
git commit -m "feat(auth): support hotel staff identity and assigned hotel"
git push origin feature/vaibhav-auth-gateway
```

---

# COMMIT 8

## `test(auth): add authentication service coverage and final cleanup`

### Files

```text
auth-service/src/test/java/com/stopNrest/auth_service/service/AuthServiceTest.java
auth-service/src/test/java/com/stopNrest/auth_service/AuthServiceApplicationTests.java
api-gateway/src/test/java/com/stopNrest/api_gateway/ApiGatewayApplicationTests.java
```

Use the final project tests as the reference.

### Commands

```bash
git add auth-service/src/test/
git add api-gateway/src/test/
git commit -m "test(auth): add authentication service coverage and final cleanup"
git push origin feature/vaibhav-auth-gateway
```

---

# 3. How to Handle a File Used in Multiple Commits

This is important.

Suppose `AuthService.java` is used in Commit 2 and Commit 7.

Do **not** copy the complete file again in Commit 7.

Instead:

```text
Commit 2
AuthService.java created
        ↓
Commit 7
Modify the existing AuthService.java
        ↓
Only the assignedHotel/staff-related changes are committed
```

Use:

```bash
git diff -- auth-service/src/main/java/com/stopNrest/auth_service/service/AuthService.java
git add auth-service/src/main/java/com/stopNrest/auth_service/service/AuthService.java
git commit -m "feat(auth): support hotel staff identity and assigned hotel"
```

Git automatically records only the difference between the previous commit and the new commit.

---

# 4. Verification After Every Commit

Run:

```bash
git status
git diff HEAD~1 HEAD --stat
git show --stat --oneline HEAD
git log --oneline -8
```

The output should show the intended files for that commit.

If unrelated files appear, stop and fix the commit before pushing.

---

# 5. Final Vaibhav Branch Checklist

```text
[ ] Auth domain created
[ ] User repository created
[ ] Registration implemented
[ ] Login implemented
[ ] Password encryption implemented
[ ] JWT implemented
[ ] Role security implemented
[ ] Auth exceptions implemented
[ ] Frontend authentication implemented
[ ] Protected routes implemented
[ ] API Gateway routes configured
[ ] Gateway JWT validation implemented
[ ] User/role headers forwarded downstream
[ ] Default admin initialization implemented
[ ] Staff identity / assignedHotelId supported
[ ] Auth tests added
[ ] No generated target/ files committed
[ ] No secrets or local .env files committed
[ ] Branch pushed
[ ] PR ready for develop
```

---

# 6. Do Not Commit Generated Files

Never copy these from the final project:

```text
target/
*.class
*.jar
surefire-reports/
maven-status/
local .env files
build logs
```

Only source/configuration/documentation files should be added.

---

# 7. Final Pull Request

## Title

```text
Implement Authentication and API Gateway
```

## Description

```text
## Summary
- Implemented user authentication and registration
- Added JWT-based security
- Added role-based authorization
- Added API Gateway routing and JWT validation
- Added frontend authentication flow
- Added administrator initialization
- Added hotel staff identity and assigned-hotel context

## Testing
- Auth service tests
- Gateway tests
- Registration/login flow
- JWT validation
- Protected route verification
```

Target branch:

```text
develop
```

---

# Important

This plan reconstructs a coherent team-development sequence from the completed implementation. It should be used as a transparent reconstruction/integration workflow, not as evidence that these exact commits happened historically in this exact order.
