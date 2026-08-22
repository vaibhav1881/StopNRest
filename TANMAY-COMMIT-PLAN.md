# TANMAY - COMMIT RECONSTRUCTION PLAN

## Stop-N-Rest / Final-Stop-N-Rest

This plan is for the branch:

```bash
feature/tanmay-hotel-staff
```

The repository already contains the initial project skeleton. The goal is to build Tanmay's assigned area from that common starting point.

> This is a technically coherent reconstruction of the module development from the existing initial and final project states. It is not a claim that this is the literal historical order in which the original final code was written.

---

# 1. Tanmay's Responsibility

## Backend

Primary ownership:

```text
hotel-service/
```

Main areas:

```text
Hotel
Room
Hotel ownership
Hotel approval
Hotel search
Room availability
Hotel media/location
Owner hotel management
Staff registration support
Staff-to-hotel assignment
Hotel-scoped staff access
```

## Frontend

Primary ownership:

```text
OwnerDashboard.jsx
OwnerHotelManagement.jsx
StaffDashboard.jsx
LocationMapPicker.jsx
LocationMapView.jsx
Hotel-related parts of Home.jsx
HotelDetails.jsx
```

Tanmay should not own:

```text
AuthContext.jsx
ProtectedRoute.jsx
Login.jsx
Register.jsx
booking-service/
payment-service/
review-service/
```

Those belong to the other members.

---

# 2. Critical Ownership Boundary

Staff functionality crosses two services.

### Vaibhav owns

```text
auth-service
```

including:

```text
HOTEL_STAFF role
assignedHotelId in the authenticated identity/JWT
user creation
JWT claims
authentication
```

### Tanmay owns

```text
hotel-service
```

including:

```text
which hotel belongs to which owner
staff assignment to a hotel
hotel-level business validation
hotel/room access
owner dashboard
staff dashboard
```

### Booking authorization

The booking service ultimately checks whether a staff member is operating on their assigned hotel.

Tanmay should provide the hotel-side ownership/assignment data and UI. Do not duplicate the entire authentication implementation in `hotel-service`.

---

# 3. Starting Point

Before starting:

```bash
git checkout feature/tanmay-hotel-staff
git pull origin feature/tanmay-hotel-staff
git status
```

Confirm the branch is clean.

The initial repository contains only the hotel-service skeleton:

```text
hotel-service/
├── pom.xml
├── src/main/java/.../HotelServiceApplication.java
└── src/main/resources/application.properties
```

The final project adds the actual Hotel/Room implementation.

---

# 4. DO NOT COPY GENERATED FILES

Do NOT copy:

```text
target/
*.class
*.jar
frontend/node_modules/
frontend/dist/
*.log
```

Do NOT copy:

```text
.env
```

Copy `.env.example` only when needed.

For the hotel service, the useful source files are under:

```text
hotel-service/src/main/java/
hotel-service/src/main/resources/
hotel-service/src/test/
hotel-service/pom.xml
hotel-service/Dockerfile
```

---

# 5. Commit 1 - Configure Hotel Service Dependencies

## Goal

Turn the initial hotel-service skeleton into a MongoDB-backed Spring service.

## Files

```text
hotel-service/pom.xml
hotel-service/src/main/resources/application.properties
```

The final project also has environment-specific:

```text
hotel-service/src/main/resources/application-dev.yml
hotel-service/src/main/resources/application-test.yml
hotel-service/src/main/resources/application.yml
```

Use the final configuration as the reference, but keep secrets/environment-specific values outside Git.

## Commands

```bash
git checkout feature/tanmay-hotel-staff

git add hotel-service/pom.xml
git add hotel-service/src/main/resources/application.properties

git commit -m "feat(hotel): configure MongoDB and service dependencies"

git push origin feature/tanmay-hotel-staff
```

---

# 6. Commit 2 - Add Hotel Domain Model

## Goal

Create the Hotel model.

## New files

```text
hotel-service/src/main/java/com/stopNrest/hotel_service/model/Hotel.java
hotel-service/src/main/java/com/stopNrest/hotel_service/model/ApprovalStatus.java
```

Reference final:

```text
Hotel.java
lines 1-36
```

The important model fields include:

```text
hotelId
ownerId
hotelName
description
address
city
state
country
pincode
contactNumber
email
rating
approvalStatus
amenities
photoUrl
latitude
longitude
createdAt
updatedAt
```

`Hotel.java` is approximately 344 lines because it contains constructors/getters/setters. You can copy the complete class when creating it because this is a NEW file.

## Commands

```bash
git add hotel-service/src/main/java/com/stopNrest/hotel_service/model/Hotel.java
git add hotel-service/src/main/java/com/stopNrest/hotel_service/model/ApprovalStatus.java

git commit -m "feat(hotel): add hotel domain model"

git push origin feature/tanmay-hotel-staff
```

---

# 7. Commit 3 - Add Hotel DTOs and Repository

## New files

```text
hotel-service/src/main/java/com/stopNrest/hotel_service/dto/CreateHotelRequest.java
hotel-service/src/main/java/com/stopNrest/hotel_service/dto/HotelDto.java
hotel-service/src/main/java/com/stopNrest/hotel_service/dto/ApiResponse.java
hotel-service/src/main/java/com/stopNrest/hotel_service/repository/HotelRepository.java
```

### CreateHotelRequest

Final reference:

```text
CreateHotelRequest.java
lines 7-36
```

Important validation:

```text
ownerId
hotelName
address
city
contactNumber
email
```

### HotelRepository

Final reference:

```text
HotelRepository.java
lines 10-14
```

Important queries:

```java
findByApprovalStatus(...)
findByCityIgnoreCase(...)
```

## Commands

```bash
git add hotel-service/src/main/java/com/stopNrest/hotel_service/dto/
git add hotel-service/src/main/java/com/stopNrest/hotel_service/repository/HotelRepository.java

git commit -m "feat(hotel): add hotel DTOs and repository"

git push origin feature/tanmay-hotel-staff
```

---

# 8. Commit 4 - Implement Hotel CRUD

## New files

```text
hotel-service/src/main/java/com/stopNrest/hotel_service/service/HotelService.java
hotel-service/src/main/java/com/stopNrest/hotel_service/service/HotelServiceImpl.java
hotel-service/src/main/java/com/stopNrest/hotel_service/controller/HotelController.java
```

## HotelServiceImpl

Final reference:

```text
HotelServiceImpl.java
lines 15-94
```

Important operations:

```text
createHotel
getAllHotels
getApprovedHotels
searchHotels
getHotelById
updateHotelState
deleteHotel
```

Creation starts a hotel as:

```text
PENDING
```

## HotelController

Final reference:

```text
HotelController.java
lines 17-66
```

Endpoints:

```text
POST   /api/hotels
GET    /api/hotels
GET    /api/hotels/{hotelId}
GET    /api/hotels/search?city=...
POST   /api/hotels/{hotelId}/approve
POST   /api/hotels/{hotelId}/reject
DELETE /api/hotels/{hotelId}
```

## Commands

```bash
git add hotel-service/src/main/java/com/stopNrest/hotel_service/service/
git add hotel-service/src/main/java/com/stopNrest/hotel_service/controller/HotelController.java

git commit -m "feat(hotel): implement hotel CRUD and approval APIs"

git push origin feature/tanmay-hotel-staff
```

---

# 9. Commit 5 - Add Room Domain

## New files

```text
hotel-service/src/main/java/com/stopNrest/hotel_service/model/Room.java
hotel-service/src/main/java/com/stopNrest/hotel_service/model/RoomStatus.java
hotel-service/src/main/java/com/stopNrest/hotel_service/dto/CreateRoomRequest.java
hotel-service/src/main/java/com/stopNrest/hotel_service/dto/UpdateRoomRequest.java
hotel-service/src/main/java/com/stopNrest/hotel_service/dto/RoomDto.java
hotel-service/src/main/java/com/stopNrest/hotel_service/repository/RoomRepository.java
```

## Room model

Final reference:

```text
Room.java
lines 8-21
```

Important fields:

```text
roomId
hotelId
roomNumber
roomType
description
pricePerNight
discountPercentage
capacity
amenities
status
```

## CreateRoomRequest

Final reference:

```text
CreateRoomRequest.java
lines 8-28
```

Validation includes:

```text
hotelId required
roomNumber required
roomType required
pricePerNight >= 0
capacity >= 1
```

## RoomRepository

Final reference:

```text
RoomRepository.java
lines 10-14
```

Important queries:

```java
findByHotelId(...)
existsByHotelIdAndRoomNumber(...)
```

## Commands

```bash
git add hotel-service/src/main/java/com/stopNrest/hotel_service/model/Room.java
git add hotel-service/src/main/java/com/stopNrest/hotel_service/model/RoomStatus.java
git add hotel-service/src/main/java/com/stopNrest/hotel_service/dto/CreateRoomRequest.java
git add hotel-service/src/main/java/com/stopNrest/hotel_service/dto/UpdateRoomRequest.java
git add hotel-service/src/main/java/com/stopNrest/hotel_service/dto/RoomDto.java
git add hotel-service/src/main/java/com/stopNrest/hotel_service/repository/RoomRepository.java

git commit -m "feat(room): add room domain and repository"

git push origin feature/tanmay-hotel-staff
```

---

# 10. Commit 6 - Implement Room Management

## New files

```text
hotel-service/src/main/java/com/stopNrest/hotel_service/service/RoomService.java
hotel-service/src/main/java/com/stopNrest/hotel_service/service/RoomServiceImpl.java
hotel-service/src/main/java/com/stopNrest/hotel_service/controller/RoomController.java
```

## RoomServiceImpl

Final reference:

```text
RoomServiceImpl.java
lines 16-98
```

Important behavior:

```text
createRoom
getRoomById
getRoomsByHotelId
updateRoom
deleteRoom
checkRoomAvailability
```

The final implementation validates:

```text
hotel exists
room number is unique inside hotel
room status
room availability
```

## RoomController

Final reference:

```text
RoomController.java
lines 16-60
```

Endpoints:

```text
POST /api/rooms
GET /api/rooms/{roomId}
GET /api/rooms/hotels/{hotelId}/rooms
PUT /api/rooms/{roomId}
DELETE /api/rooms/{roomId}
GET /api/rooms/{roomId}/availability
```

## Commands

```bash
git add hotel-service/src/main/java/com/stopNrest/hotel_service/service/RoomService.java
git add hotel-service/src/main/java/com/stopNrest/hotel_service/service/RoomServiceImpl.java
git add hotel-service/src/main/java/com/stopNrest/hotel_service/controller/RoomController.java

git commit -m "feat(room): implement room management and availability"

git push origin feature/tanmay-hotel-staff
```

---

# 11. IMPORTANT: Same File Modified Later

This is where the earlier question about repeated files matters.

Suppose:

```text
HotelController.java
```

was created in Commit 4.

Do NOT copy it again in Commit 7.

For Commit 7:

```bash
# edit the existing HotelController.java

git add hotel-service/src/main/java/com/stopNrest/hotel_service/controller/HotelController.java

git commit -m "feat(hotel): add media upload endpoint"

git push origin feature/tanmay-hotel-staff
```

Git records only the difference.

The same file can legitimately appear in:

```text
Commit 4
Commit 7
Commit 10
Commit 12
```

That is normal.

---

# 12. Commit 7 - Add Hotel Media Upload

The final HotelController contains:

```text
HotelController.java
lines 68-85
```

This adds:

```text
/upload-image
/upload-media
```

and converts uploaded image data to a Base64 data URL.

## Modify existing file

Do NOT replace the entire controller.

Add the media upload implementation to the existing `HotelController.java`.

## Command

```bash
git add hotel-service/src/main/java/com/stopNrest/hotel_service/controller/HotelController.java

git commit -m "feat(hotel): add hotel media upload support"

git push origin feature/tanmay-hotel-staff
```

---

# 13. Commit 8 - Add Hotel Location Support

Location fields already exist in the final Hotel model:

```text
Hotel.java
lines 28-30
```

```text
photoUrl
latitude
longitude
```

These are also mapped by:

```text
HotelServiceImpl.java
lines 96-117
```

The DTO carries the same fields:

```text
CreateHotelRequest.java
lines 33-36
```

If these were not introduced in your previous commits, add them as a focused modification.

## Files

```text
Hotel.java
CreateHotelRequest.java
HotelDto.java
HotelServiceImpl.java
```

## Command

```bash
git add hotel-service/src/main/java/com/stopNrest/hotel_service/model/Hotel.java
git add hotel-service/src/main/java/com/stopNrest/hotel_service/dto/CreateHotelRequest.java
git add hotel-service/src/main/java/com/stopNrest/hotel_service/dto/HotelDto.java
git add hotel-service/src/main/java/com/stopNrest/hotel_service/service/HotelServiceImpl.java

git commit -m "feat(hotel): add location and media metadata"

git push origin feature/tanmay-hotel-staff
```

---

# 14. Commit 9 - Owner Hotel Management Frontend

## Files

```text
frontend/src/pages/OwnerDashboard.jsx
frontend/src/components/OwnerHotelManagement.jsx
```

Use the final project as the reference for the existing owner management UI.

The component should support:

```text
view owned hotels
create hotel
edit/manage hotel
manage rooms
delete hotel where allowed
```

Do not modify authentication code here.

## Commands

```bash
git add frontend/src/pages/OwnerDashboard.jsx
git add frontend/src/components/OwnerHotelManagement.jsx

git commit -m "feat(owner): add hotel management dashboard"

git push origin feature/tanmay-hotel-staff
```

---

# 15. Commit 10 - Add Hotel Map Components

## New/modified files

```text
frontend/src/components/LocationMapPicker.jsx
frontend/src/components/LocationMapView.jsx
```

Use these components from the final project as the implementation reference.

Responsibilities:

```text
LocationMapPicker
→ select/store hotel coordinates

LocationMapView
→ display hotel coordinates
```

## Commands

```bash
git add frontend/src/components/LocationMapPicker.jsx
git add frontend/src/components/LocationMapView.jsx

git commit -m "feat(hotel): add hotel location map components"

git push origin feature/tanmay-hotel-staff
```

---

# 16. Commit 11 - Integrate Hotel Details Location

## File

```text
frontend/src/pages/HotelDetails.jsx
```

This file belongs to the hotel/customer boundary.

Tanmay owns the hotel display portion:

```text
hotel information
rooms
amenities
rating
location
```

Aryan owns booking/payment behavior inside the customer flow.

Therefore:

> Coordinate before modifying HotelDetails.jsx if Aryan is also working on the same file.

If possible, make hotel UI changes first and then let Aryan add booking behavior.

## Command

```bash
git add frontend/src/pages/HotelDetails.jsx

git commit -m "feat(hotel): display hotel location and room information"

git push origin feature/tanmay-hotel-staff
```

---

# 17. Commit 12 - Staff Registration Backend Support

Staff registration is a cross-service feature.

Tanmay's hotel-side responsibility is:

```text
verify selected hotel exists
verify owner owns selected hotel
associate staff with the selected hotel
```

The final project uses the hotel ownership relationship:

```text
Hotel.ownerId
```

and staff assignment:

```text
assignedHotelId
```

Do not recreate JWT generation here.

Vaibhav's auth-service owns the user/JWT side.

---

# 18. Commit 13 - Staff Dashboard

## File

```text
frontend/src/pages/StaffDashboard.jsx
```

The dashboard should expose staff operations for the assigned hotel.

Typical responsibilities:

```text
view assigned hotel
view hotel bookings
verify booking
check-in
check-out
```

The actual booking mutation endpoints belong to Aryan's booking service.

Therefore Tanmay's frontend should consume the existing APIs rather than implementing booking business logic inside hotel-service.

## Command

```bash
git add frontend/src/pages/StaffDashboard.jsx

git commit -m "feat(staff): add hotel-scoped staff dashboard"

git push origin feature/tanmay-hotel-staff
```

---

# 19. Commit 14 - Staff Hotel Access Isolation

This is the most important Tanmay feature.

The final business rule is:

```text
Staff A
assignedHotelId = HOTEL-A

Staff A
    ↓
HOTEL-A      ALLOWED

Staff A
    ↓
HOTEL-B      DENIED
```

The hotel-side implementation must make hotel ownership/assignment available to downstream authorization.

Do not rely only on:

```text
frontend hiding Hotel B
```

The backend must reject unauthorized access.

## Suggested commit

```bash
git add hotel-service/src/main/java/com/stopNrest/hotel_service/
git add frontend/src/pages/StaffDashboard.jsx

git commit -m "feat(staff): enforce hotel-scoped staff access"

git push origin feature/tanmay-hotel-staff
```

Only stage files actually changed.

Do NOT run:

```bash
git add .
```

unless you have first checked that no unrelated files are included.

---

# 20. Commit 15 - Add Hotel Tests

## Files

```text
hotel-service/src/test/java/com/stopNrest/hotel_service/service/HotelServiceTest.java
hotel-service/src/test/java/com/stopNrest/hotel_service/HotelServiceApplicationTests.java
```

Test at least:

```text
create hotel
hotel not found
search approved hotels
approval
rejection
delete
```

## Command

```bash
git add hotel-service/src/test/

git commit -m "test(hotel): add hotel service tests"

git push origin feature/tanmay-hotel-staff
```

---

# 21. Commit 16 - Add Room Tests

Add/extend tests for:

```text
create room
hotel does not exist
duplicate room number
get room
get rooms by hotel
update room
delete room
availability
```

## Command

```bash
git add hotel-service/src/test/

git commit -m "test(room): add room management tests"

git push origin feature/tanmay-hotel-staff
```

---

# 22. What If a File Belongs to Two Commits?

Example:

```text
HotelServiceImpl.java
```

Commit 4:

```text
createHotel()
getAllHotels()
getHotelById()
```

Commit 8:

```text
add latitude/longitude mapping
```

Commit 14:

```text
hotel ownership validation
```

Do this:

```text
Commit 4
→ create the complete base file

Commit 8
→ open the existing file
→ make only the location change
→ git add the same file
→ commit

Commit 14
→ open the existing file
→ make only the ownership change
→ git add the same file
→ commit
```

Never overwrite the whole file with the final version for every commit.

---

# 23. Recommended Commit Order

Use this approximate sequence:

```text
1.  Configure Hotel Service
2.  Add Hotel domain
3.  Add Hotel DTOs/repository
4.  Implement Hotel CRUD
5.  Add Room domain
6.  Implement Room management
7.  Add Hotel media
8.  Add Hotel location support
9.  Add Owner dashboard
10. Add Location map components
11. Integrate Hotel Details
12. Add staff registration support
13. Add Staff Dashboard
14. Enforce hotel-scoped staff access
15. Add Hotel tests
16. Add Room tests
```

Do not force all 16 commits if two logically belong together. The important thing is that each commit is a real, understandable unit.

---

# 24. Daily Working Commands

Before starting work:

```bash
git checkout feature/tanmay-hotel-staff
git pull origin feature/tanmay-hotel-staff
git status
```

After a change:

```bash
git diff
```

Check exactly what changed.

Then:

```bash
git status
git add <specific files>
git commit -m "feat(...): meaningful description"
git push origin feature/tanmay-hotel-staff
```

---

# 25. NEVER Blindly Use git add .

Prefer:

```bash
git add hotel-service/src/main/java/com/stopNrest/hotel_service/model/Hotel.java
```

instead of:

```bash
git add .
```

This prevents accidental commits of:

```text
.env
target/
logs
node_modules
unrelated member changes
temporary files
```

---

# 26. Before Pull Request

Run:

```bash
cd hotel-service
./mvnw test
```

Then return to root:

```bash
cd ..
git status
```

Make sure only intended files are modified.

Then:

```bash
git push origin feature/tanmay-hotel-staff
```

---

# 27. Pull Request

Create:

```text
feature/tanmay-hotel-staff
        ↓
      develop
```

PR title:

```text
Implement Hotel, Room and Staff Management
```

PR summary:

```text
- Added hotel domain and CRUD APIs
- Added hotel approval/rejection
- Added room management and availability
- Added hotel ownership support
- Added hotel media/location support
- Added owner hotel management UI
- Added staff dashboard
- Added hotel-scoped staff access
- Added hotel and room tests
```

---

# 28. Integration Rules

Do NOT merge Tanmay's branch directly to `main`.

Correct:

```text
feature/tanmay-hotel-staff
        ↓
       PR
        ↓
     develop
        ↓
 integration testing
        ↓
       main
```

---

# 29. Shared Files That Need Coordination

Before changing these files, coordinate with Vaibhav/Aryan:

```text
frontend/src/App.jsx
frontend/src/pages/HotelDetails.jsx
frontend/src/components/Navbar.jsx
frontend/src/index.css
docker-compose.yml
docker-compose.services.yml
.env.example
root README.md
```

Especially:

```text
HotelDetails.jsx
App.jsx
```

because these can be touched by more than one member.

---

# 30. Final Tanmay Demo

Tanmay should be able to demonstrate:

## Owner

```text
Login
 ↓
Owner Dashboard
 ↓
Create Hotel
 ↓
Hotel = PENDING
 ↓
Add Room
 ↓
Set room information
 ↓
View property
```

## Admin

```text
Admin
 ↓
Pending Hotels
 ↓
Approve Hotel
 ↓
Hotel = APPROVED
```

## Staff

```text
Owner
 ↓
Register Staff
 ↓
Assign Hotel A
 ↓
Staff Login
 ↓
Staff Dashboard
 ↓
Hotel A data
```

## Security

```text
Staff A
assignedHotelId = Hotel A

Hotel A
   ↓
ALLOWED

Hotel B
   ↓
FORBIDDEN
```

---

# 31. Tanmay's Final Ownership

At the end of the branch, Tanmay should be able to explain:

```text
Hotel Service
     ↓
MongoDB
     ↓
Hotel
     ↓
Rooms
     ↓
Owner
     ↓
Staff assignment
     ↓
Hotel-scoped access
```

And frontend:

```text
Owner Dashboard
     ↓
Hotel Management
     ↓
Room Management
     ↓
Staff Management

Staff Dashboard
     ↓
Assigned Hotel
```

Tanmay should NOT claim ownership of:

```text
JWT generation
API Gateway authentication
Razorpay implementation
Booking database
Review database
```

Those belong to the other team members.

---

# 32. Final Branch Checklist

```text
[ ] Hotel service compiles
[ ] MongoDB connection works
[ ] Hotel CRUD works
[ ] Hotel approval works
[ ] Hotel search works
[ ] Room CRUD works
[ ] Room availability works
[ ] Owner dashboard works
[ ] Hotel location works
[ ] Hotel media works
[ ] Staff registration works with assigned hotel
[ ] Staff dashboard works
[ ] Staff cannot operate on another hotel
[ ] Hotel tests pass
[ ] Room tests pass
[ ] No .env committed
[ ] No target/ committed
[ ] No node_modules committed
[ ] Only Tanmay-owned changes are in branch
[ ] PR created to develop
```

---

# Final Principle

The same source file appearing in multiple commits is **correct Git usage**.

For example:

```text
HotelServiceImpl.java

Commit 4
→ create base service

Commit 7
→ add search behavior

Commit 8
→ add location mapping

Commit 14
→ add ownership validation
```

Git records the incremental changes.

Therefore:

> **Copy a file completely only when creating it for the first time. For later commits, modify the existing file and commit the diff.**

This is the cleanest way to reconstruct Tanmay's development branch from the existing initial project and final implementation.
