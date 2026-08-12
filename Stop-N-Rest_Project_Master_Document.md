# STOP-N-REST
## Complete Project Master Document

> **Project:** STOP-N-REST
> **Purpose:** Online hotel booking and management platform
> **Frontend:** React.js
> **Backend:** Spring Boot 3
> **Architecture:** Microservices
> **Authentication:** JWT + Spring Security
> **Persistence:** MySQL + MongoDB (polyglot persistence)
> **Testing:** JUnit + Mockito + MockMvc + React testing tools
> **API Documentation:** OpenAPI / Swagger
> **Payments:** Sandbox/Test gateway such as Juspay or Stripe
> **Containerization:** Docker + Docker Compose
> **CI/CD:** GitLab CI or Jenkins
> **Cross-cutting:** Validation, global exception handling, AOP audit logging

---

# 1. Project Overview

STOP-N-REST is a full-stack hotel discovery, booking, payment, and hotel-operation platform.

The system has four operational roles:

- **Customer:** searches hotels, selects rooms, books, pays, receives QR confirmation, and manages stays.
- **Hotel Owner:** registers hotels, manages rooms, discounts, bookings, and hotel staff.
- **Hotel Staff:** performs reception operations including QR verification, physical ID checking, cash collection for pay-on-arrival bookings, check-in, and check-out.
- **Administrator:** manages the Stop-N-REST platform and manually approves or rejects hotels.

The original project brief requires a complete web application, microservices architecture, polyglot persistence, responsive UI, Docker/containerization, JWT authentication, unit testing, CI, and microservices patterns. This document extends those requirements with the approved business features for the capstone.

---

# 2. Project Goals

The application should:

1. Make hotel discovery and booking simple.
2. Show room availability for requested dates.
3. Prevent double booking.
4. Recommend alternative rooms in the same hotel when the selected room is unavailable.
5. Respect guest capacity.
6. Apply room-type discounts automatically.
7. Support online payment during booking.
8. Support pay-on-arrival cash payment during check-in.
9. Integrate with a sandbox/test payment gateway.
10. Generate a booking QR code after booking confirmation.
11. Allow staff to scan and verify the QR at reception.
12. Allow physical ID verification without storing government ID documents.
13. Support digital check-in and check-out.
14. Provide role-based security.
15. Provide audit logging using AOP.
16. Provide OpenAPI documentation.
17. Provide unit and controller tests.
18. Run through Docker and CI/CD.

---

# 3. User Roles and Responsibilities

## 3.1 Customer

### Customer can

- Register and log in.
- Search approved hotels.
- Search by location, check-in, check-out, and guests.
- Filter by price, rating, room type, and amenities.
- Sort by price or rating.
- View hotel details.
- View room details.
- Check room availability.
- Receive same-hotel alternative room recommendations.
- Book a room.
- Choose **Pay Now Online** or **Pay on Arrival**.
- View discounts and final booking price.
- View booking confirmation.
- Receive QR code.
- View booking history.
- Cancel eligible bookings.
- View payment status.
- Submit rating/review after a completed stay.

### Customer cannot

- Approve hotels.
- Manage hotel rooms.
- Change hotel prices or discounts.
- Check in another customer.
- Access other customers' bookings.

## 3.2 Hotel Owner

### Hotel Owner can

- Register and log in.
- Add a hotel.
- Edit hotel details.
- View approval status.
- Add and manage rooms.
- Configure room type, price, capacity, and amenities.
- Create room-type discounts.
- Set discount validity dates.
- View bookings for owned hotels.
- Manage hotel staff accounts.
- View owner dashboard.

### Important rule

A newly added hotel is **PENDING** and is not visible to customers until a Stop-N-REST administrator manually approves it.

No government-document verification is in the current scope.

## 3.3 Hotel Staff

Hotel Staff represents the reception/front-desk role for a specific hotel.

### Staff can

- Log in.
- View bookings for the assigned hotel.
- Search bookings.
- Scan booking QR codes.
- Verify booking identity, hotel, date, and status.
- Ask the customer for physical ID.
- Record that ID verification was completed.
- Collect cash for **Pay on Arrival** bookings.
- Record the payment.
- Perform check-in.
- Perform check-out.

### Staff cannot

- Approve hotels.
- Access admin functions.
- Change ownership.
- Change platform-wide settings.

## 3.4 Administrator

### Admin can

- Log in securely.
- View users, owners, and staff.
- View hotels.
- View pending hotels.
- Approve or reject hotels manually.
- View bookings.
- View system statistics and reports.
- View audit information.

### Hotel approval rule

The Admin sees the submitted hotel details in the admin dashboard and decides whether to approve or reject the property. The platform does not currently require upload or verification of government/legal documents.

---

# 4. High-Level Architecture

```text
                         +---------------------+
                         |      React.js       |
                         |      Frontend       |
                         +----------+----------+
                                    |
                                  HTTPS
                                    |
                                    v
                         +---------------------+
                         |     API Gateway     |
                         +----------+----------+
                                    |
       +----------------------------+----------------------------+
       |                            |                            |
       v                            v                            v
+---------------+          +----------------+          +----------------+
| Auth / User   |          | Hotel Service  |          | Booking Service|
| Service       |          |                |          |                |
+-------+-------+          +-------+--------+          +--------+-------+
        |                          |                            |
        |                    +-----+-----+                      |
        |                    |     |     |                      |
        |                  Rooms Discounts Amenities             |
        |                                                     +--+---------+
        |                                                     | Payment    |
        |                                                     | Service    |
        |                                                     +-----+------+
        |                                                           |
        |                                                   +-------v--------+
        |                                                   | Sandbox Gateway|
        |                                                   +----------------+
        |
        +---------------------------------------------------+
                                                            |
                                                            v
                                                    +---------------+
                                                    | Review Service|
                                                    +---------------+
```

The exact service-to-database mapping can be finalized during implementation. The architectural goal is service ownership of its persistence and business logic rather than one shared database accessed by every service.

---

# 5. Microservice Boundaries

The recommended service set is:

1. **Authentication/User Service**
2. **Hotel Service**
3. **Booking Service**
4. **Payment Service**
5. **Review Service**

Hotel rooms, amenities, and discounts stay inside the Hotel Service rather than being split into unnecessary microservices.

---

# 6. Authentication / User Service

## Responsibility

- Registration.
- Login.
- Password verification.
- Password hashing.
- JWT generation.
- User status.
- Role management.
- Customer/owner/staff/admin profile management.

## Example APIs

```text
POST /api/auth/register
POST /api/auth/login
POST /api/auth/refresh
GET  /api/users/{userId}
PUT  /api/users/{userId}
DELETE /api/users/{userId}
GET  /api/users
```

## Login flow

```text
React.js
   |
   | username/email + password
   v
Authentication Service
   |
   v
Validate credentials
   |
   v
Generate JWT
   |
   v
React.js
   |
   v
Attach JWT to protected requests
```

---

# 7. Hotel Service

## Responsibility

- Hotel registration.
- Hotel details.
- Hotel approval status.
- Hotel search.
- Rooms.
- Amenities.
- Room availability data.
- Room types.
- Discounts.
- Owner hotel management.
- Hotel staff assignment.

## Example APIs

```text
POST   /api/hotels
GET    /api/hotels
GET    /api/hotels/{hotelId}
PUT    /api/hotels/{hotelId}
DELETE /api/hotels/{hotelId}
GET    /api/hotels/search

POST   /api/hotels/{hotelId}/approve
POST   /api/hotels/{hotelId}/reject

POST   /api/rooms
GET    /api/rooms/{roomId}
GET    /api/hotels/{hotelId}/rooms
PUT    /api/rooms/{roomId}
DELETE /api/rooms/{roomId}
GET    /api/rooms/{roomId}/availability

POST   /api/discounts
PUT    /api/discounts/{discountId}
DELETE /api/discounts/{discountId}
GET    /api/hotels/{hotelId}/discounts
```

---

# 8. Manual Hotel Approval Workflow

```text
Hotel Owner
     |
     v
Add Hotel
     |
     v
Status = PENDING
     |
     v
Admin Dashboard
     |
     v
Admin views hotel details
     |
     +--------------------+
     |                    |
     v                    v
  APPROVE               REJECT
     |                    |
     v                    v
  ACTIVE               REJECTED
     |
     v
Visible to customers
```

The administrator can inspect:

- Hotel name.
- Owner.
- Address/location.
- Contact details.
- Description.
- Rooms.
- Room types.
- Prices.
- Amenities.
- Images if supported.

No mandatory document-verification workflow is currently included.

---

# 9. Booking Service

## Responsibility

- Booking creation.
- Availability checking.
- Double-booking prevention.
- Booking hold.
- Alternative room recommendation.
- Guest capacity validation.
- Price snapshot.
- Cancellation.
- Booking lifecycle.
- Check-in/check-out state.

## Example APIs

```text
POST /api/bookings
GET  /api/bookings/{bookingId}
GET  /api/bookings/customer/{customerId}
GET  /api/bookings/hotel/{hotelId}
POST /api/bookings/{bookingId}/cancel
POST /api/bookings/{bookingId}/check-in
POST /api/bookings/{bookingId}/check-out
GET  /api/bookings/{bookingId}/alternatives
```

---

# 10. Room Availability Rule

Availability must be based on dates and existing bookings.

Example:

```text
Existing booking:
15 Aug -> 18 Aug

New request:
16 Aug -> 17 Aug

Result:
NOT AVAILABLE
```

A separate request:

```text
Existing booking:
15 Aug -> 18 Aug

New request:
20 Aug -> 23 Aug

Result:
AVAILABLE
```

The backend performs the final check.

The frontend must never be the source of truth for availability.

---

# 11. Double Booking Prevention

The same room must not be confirmed for overlapping stays.

```text
Customer A
    |
    v
Room availability check
    |
    v
Temporary booking hold
    |
    v
Payment / confirmation

Customer B
    |
    v
Same room
    |
    v
Conflict detected
    |
    v
Cannot reserve the room
```

A temporary hold can protect the room during payment. If the payment fails or the hold expires, the room is released.

A final availability check should occur before the booking is confirmed.

---

# 12. Alternative Room Recommendation

If the requested room is unavailable, the system searches for alternative rooms in the **same hotel**.

Criteria:

- Same hotel.
- Requested date range.
- Sufficient guest capacity.
- Bookable status.

Example:

```text
Requested:
Deluxe Room
15 Aug -> 18 Aug

Deluxe Room -> UNAVAILABLE

Recommended:
Double Room -> AVAILABLE
Suite -> AVAILABLE
Premium Room -> AVAILABLE
```

The customer can select one of the recommended rooms and continue the booking process.

---

# 13. Guest Capacity Validation

Example:

```text
Guests: 4
Room capacity: 2
```

The room cannot be booked.

The system can search for another room in the same hotel with capacity >= 4.

---

# 14. Booking Lifecycle

Recommended booking states:

```text
PENDING
CONFIRMED
CHECKED_IN
COMPLETED
CANCELLED
```

A payment failure can be represented using the payment status, with an optional implementation-specific `PAYMENT_FAILED` booking state if required.

Typical lifecycle:

```text
PENDING
   |
   v
CONFIRMED
   |
   v
CHECKED_IN
   |
   v
COMPLETED
```

Cancellation can occur from eligible pre-stay states:

```text
PENDING / CONFIRMED
        |
        v
    CANCELLED
```

---

# 15. Payment Service

## Responsibility

- Create payment order.
- Integrate with sandbox gateway.
- Handle online payment.
- Track Pay-on-Arrival status.
- Verify payment status.
- Verify amount/order association.
- Handle retries.
- Record cash payment.
- Support refund state where applicable.

## Example APIs

```text
POST /api/payments/order
GET  /api/payments/{paymentId}
POST /api/payments/{paymentId}/verify
POST /api/payments/{paymentId}/cash-received
POST /api/payments/{paymentId}/refund
```

---

# 16. Payment Options

STOP-N-REST supports exactly two payment choices in the current scope.

## 16.1 Pay Now Online

Payment happens during booking.

```text
Customer
   |
   v
Select Pay Now
   |
   v
Payment Service
   |
   v
Sandbox Payment Gateway
   |
   +---- SUCCESS
   |
   +---- FAILED
```

The backend verifies the result before treating the booking as paid/confirmed.

## 16.2 Pay on Arrival

The customer chooses cash payment.

Payment happens **during check-in**, before the hotel hands over the room.

There is **no payment at checkout** in the current scope.

---

# 17. Payment Statuses

Recommended statuses:

```text
NOT_REQUIRED
PENDING
SUCCESS
FAILED
REFUNDED
```

---

# 18. Online Payment Flow

```text
Customer
   |
   v
Booking details
   |
   v
Choose Pay Now
   |
   v
Payment Service
   |
   v
Create sandbox order
   |
   v
Gateway checkout
   |
   v
Customer completes test payment
   |
   v
Gateway response
   |
   v
Backend verifies status + amount
   |
   v
Payment SUCCESS
   |
   v
Booking CONFIRMED
   |
   v
QR generated
```

The frontend must not simply mark a booking paid based on a browser-side callback.

---

# 19. Pay-on-Arrival Flow

```text
Customer chooses Pay on Arrival
        |
        v
Booking is created/confirmed according to policy
        |
        v
Payment = PENDING
        |
        v
QR Generated
        |
        v
Customer arrives
        |
        v
Staff verifies QR + booking
        |
        v
Staff physically verifies ID
        |
        v
Staff collects cash
        |
        v
Payment = SUCCESS
        |
        v
Check-in
```

No checkout payment is required.

---

# 20. QR Code Feature

After a booking is confirmed, the system generates a QR code.

The QR should contain only a safe booking reference or secure token, not sensitive customer information.

Example concept:

```text
STOP-N-REST
Booking Ref: BKG-10245
[ QR CODE ]
Hotel: ABC Grand
Check-in: 15 Aug
Check-out: 18 Aug
```

The actual QR payload should ideally be a secure reference/token rather than raw personal data.

---

# 21. QR Reception Workflow

```text
Customer arrives
      |
      v
Customer shows QR
      |
      v
Hotel Staff scans QR
      |
      v
Backend retrieves booking
      |
      v
Verify hotel + booking + date + status
      |
      v
Customer presents physical ID
      |
      v
Staff verifies ID in person
      |
      v
Record ID verification
      |
      v
Check payment state
      |
      +----------------------+
      |                      |
      v                      v
Paid online          Pay on arrival
      |                      |
      |                 Collect cash
      |                      |
      |                 Record payment
      +-----------+----------+
                  |
                  v
               CHECK-IN
```

---

# 22. Physical ID Verification

The application will **not store government ID documents** in the current scope.

Customer workflow:

1. Present booking QR.
2. Staff verifies booking.
3. Customer presents physical ID in person according to hotel/government requirements.
4. Staff verifies identity.
5. Staff records an ID-verification event/status.
6. Check-in proceeds if all other conditions are satisfied.

This deliberately avoids storing sensitive identity documents unnecessarily.

---

# 23. Hotel Staff Check-in Rules

Check-in should be allowed only when:

- Booking exists.
- Booking belongs to the staff's hotel.
- Booking is in a valid pre-check-in state.
- Check-in date is valid according to project policy.
- Customer identity has been checked physically.
- Online payment is successful, OR the Pay-on-Arrival payment is collected successfully.
- Customer is not already checked in.

Then:

```text
Booking -> CHECKED_IN
```

---

# 24. Hotel Staff Check-out Rules

```text
Customer leaves
      |
      v
Staff opens booking
      |
      v
Verify booking
      |
      v
Check-out
      |
      v
Booking = COMPLETED
```

The room becomes available for future eligible reservations.

No final payment is collected at checkout under the current payment policy.

---

# 25. Discount Feature

Hotel owners can define discounts for a particular room type.

Example:

```text
Room Type: Deluxe
Discount: 20%
Start Date: 15 Aug
End Date: 31 Aug
Status: ACTIVE
```

Customer sees:

```text
Original Price: ₹4,000/night
Discount: 20%
Final Price: ₹3,200/night
```

---

# 26. Discount Rules

- Discount percentage must be within a valid range.
- Start date must be <= end date.
- Discount applies only during its active period.
- Discount must belong to the correct hotel.
- Only active discounts are applied.
- Backend calculates the final amount.
- React must not be trusted to supply the final amount.

---

# 27. Price Snapshot

A booking should store the pricing values at booking time.

Recommended fields:

```text
baseAmount
discountAmount
finalAmount
```

Example:

```text
Room price: ₹4,000
Discount: ₹800
Final: ₹3,200
```

If the owner changes the room price later, the existing booking remains ₹3,200.

---

# 28. Review Service

The Review Service manages customer ratings and comments.

## Rules

A customer can review only after a completed stay.

Example:

```text
Booking = COMPLETED
        |
        v
Review allowed
```

Recommended model:

```text
reviewId
customerId
hotelId
bookingId
rating
reviewText
createdAt
updatedAt
```

---

# 29. Hotel Search and Filters

Customers can search by:

- Location.
- Check-in date.
- Check-out date.
- Number of guests.
- Price range.
- Rating.
- Room type.
- Amenities.

Sorting:

- Price low to high.
- Price high to low.
- Highest rated.

Pagination example:

```text
GET /api/hotels?page=0&size=10
```

---

# 30. Security

## JWT flow

```text
Login
  |
  v
Authentication Service
  |
  v
JWT
  |
  v
React.js
  |
  v
Protected request + Authorization header
  |
  v
Spring Security
  |
  v
Validate JWT
  |
  v
Check role
  |
  v
Allow / Reject
```

## Roles

```text
CUSTOMER
HOTEL_OWNER
HOTEL_STAFF
ADMIN
```

Each role must receive only the permissions required for its responsibilities.

Passwords must never be stored in plaintext. Use strong password hashing such as BCrypt.

---

# 31. AOP Audit Logging

AOP should have a meaningful purpose in the project.

Recommended audited operations:

```text
approveHotel()
rejectHotel()
createBooking()
cancelBooking()
createDiscount()
recordPayment()
checkIn()
checkOut()
```

Conceptually:

```text
Controller
   |
   v
Service Method
   |
   +----> Audit Aspect
   |
   v
Business Logic
```

Audit information can include:

- User/staff ID.
- Action.
- Entity type.
- Entity ID.
- Timestamp.
- Result.
- Relevant metadata.

---

# 32. Validation

Use Jakarta Bean Validation and service-level business validation.

Examples:

### Hotel

- Hotel name required.
- Location required.
- Contact required.

### Room

- Room number required.
- Price > 0.
- Capacity > 0.

### Booking

- Check-in < check-out.
- Guests > 0.
- Guests <= room capacity.

### Discount

- Valid percentage.
- Valid date range.

---

# 33. Global Exception Handling

Recommended custom exceptions:

```text
HotelNotFoundException
RoomNotFoundException
BookingNotFoundException
RoomNotAvailableException
InvalidBookingDateException
PaymentFailedException
InvalidCheckInException
InvalidCheckOutException
InvalidDiscountException
UnauthorizedException
ForbiddenException
```

Example response:

```json
{
  "timestamp": "2026-08-12T18:30:00",
  "status": 409,
  "error": "ROOM_NOT_AVAILABLE",
  "message": "The selected room is not available for the requested dates.",
  "path": "/api/bookings"
}
```

---

# 34. HTTP Status Code Strategy

```text
200 OK
201 CREATED
204 NO CONTENT
400 BAD REQUEST
401 UNAUTHORIZED
403 FORBIDDEN
404 NOT FOUND
409 CONFLICT
422 UNPROCESSABLE ENTITY
500 INTERNAL SERVER ERROR
```

---

# 35. OpenAPI / Swagger

Every REST service should have documented APIs.

Documentation should include:

- Endpoint.
- HTTP method.
- Path parameters.
- Query parameters.
- Request body.
- Response body.
- Security requirement.
- Status codes.
- Error examples.

Protected endpoints should use Bearer JWT security documentation.

---

# 36. Testing Strategy

## Backend

- JUnit.
- Mockito.
- MockMvc.

## Test important business logic

### Availability

```text
Available room -> booking succeeds
Unavailable room -> alternatives returned
No alternative -> booking rejected
```

### Capacity

```text
Guests <= capacity -> allowed
Guests > capacity -> rejected
```

### Payment

```text
Online success -> payment SUCCESS
Online failure -> booking not confirmed as paid
Pay on arrival -> payment PENDING until check-in
Cash collected -> payment SUCCESS
```

### QR

```text
Valid QR -> booking retrieved
Invalid QR -> rejected
Wrong hotel -> rejected
Already checked-in -> rejected
```

### Hotel approval

```text
PENDING -> APPROVED
PENDING -> REJECTED
```

### Reviews

```text
Completed booking -> review allowed
Active booking -> review rejected
```

---

# 37. CI/CD

Recommended pipeline:

```text
Developer push
      |
      v
GitLab
      |
      v
CI Pipeline
      |
      +---- Build
      |
      +---- Unit tests
      |
      +---- Controller tests
      |
      +---- Package
      |
      +---- Docker build
      |
      v
Deployment environment
```

Either GitLab CI or Jenkins may be used based on the trainer requirement.

---

# 38. Docker

Potential containers:

```text
react-frontend
api-gateway
auth-service
hotel-service
booking-service
payment-service
review-service
mysql
mongodb
```

Docker Compose should allow the local environment to start the required containers together.

---

# 39. Technology Stack

| Area | Technology |
|---|---|
| Frontend | React.js |
| Backend | Spring Boot 3 |
| Architecture | Microservices |
| Gateway | API Gateway |
| Security | Spring Security + JWT |
| ORM | JPA / Hibernate where applicable |
| SQL | MySQL |
| NoSQL | MongoDB |
| Build | Maven |
| API | REST |
| Documentation | OpenAPI / Swagger |
| Testing | JUnit, Mockito, MockMvc |
| AOP | Spring AOP |
| Payments | Juspay or Stripe Sandbox |
| QR | QR generation/scanning library |
| Containers | Docker / Docker Compose |
| VCS | GitLab |
| CI/CD | GitLab CI / Jenkins |

---

# 40. Suggested Repository Structure

```text
stop-n-rest/
|
├── frontend/
├── api-gateway/
├── auth-service/
├── hotel-service/
├── booking-service/
├── payment-service/
├── review-service/
├── docker-compose.yml
├── .gitlab-ci.yml
└── README.md
```

A monorepo is a practical choice for the training capstone.

---

# 41. Spring Boot Service Layer Pattern

Each Spring service can use:

```text
controller/
service/
repository/
entity/
dto/
mapper/
exception/
config/
security/
aspect/
util/
```

Controllers should remain thin and business logic should be in services.

Entities should not be exposed directly to external clients. Prefer request and response DTOs.

---

# 42. DTO Pattern

```text
HTTP Request
     |
     v
Request DTO
     |
     v
Controller
     |
     v
Service
     |
     v
Entity / Repository
```

Response:

```text
Entity
  |
  v
Service
  |
  v
Response DTO
  |
  v
Controller
  |
  v
Client
```

---

# 43. Service-to-Service Communication

REST is a good initial mechanism.

Example:

```text
Booking Service
      |
      | availability request
      v
Hotel Service
```

Payment:

```text
Booking Service
      |
      v
Payment Service
      |
      v
Payment Gateway Sandbox
```

Asynchronous messaging can be considered later if the training specifically introduces messaging/event-driven patterns.

---

# 44. Database Strategy

The project requires polyglot persistence.

One practical allocation is:

```text
Authentication/User Service -> MySQL
Hotel Service               -> MongoDB
Booking Service             -> MySQL
Payment Service             -> MySQL
Review Service              -> MongoDB
```

This is a proposed allocation, not something fixed by the original assignment. The final distribution should be chosen during implementation based on actual service needs.

---

# 45. Core Models

## USER

```text
userId
username
password
email
phone
role
status
createdAt
updatedAt
```

## CUSTOMER

```text
customerId
userId
fullName
address
createdAt
updatedAt
```

## HOTEL_OWNER

```text
ownerId
userId
ownerName
companyName
address
createdAt
updatedAt
```

## HOTEL_STAFF

```text
staffId
userId
hotelId
staffName
status
createdAt
updatedAt
```

## ADMIN

```text
adminId
userId
createdAt
updatedAt
```

## HOTEL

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
createdAt
updatedAt
```

## ROOM

```text
roomId
hotelId
roomNumber
roomType
description
pricePerNight
capacity
amenities
status
createdAt
updatedAt
```

## DISCOUNT

```text
discountId
hotelId
roomType
discountPercentage
startDate
endDate
status
createdAt
updatedAt
```

## BOOKING

```text
bookingId
customerId
hotelId
roomId
checkInDate
checkOutDate
numberOfGuests
baseAmount
discountAmount
finalAmount
paymentMethod
paymentStatus
bookingStatus
bookingDate
createdAt
updatedAt
```

## PAYMENT

```text
paymentId
bookingId
customerId
orderId
gatewayPaymentId
amount
currency
paymentMethod
status
createdAt
updatedAt
```

## REVIEW

```text
reviewId
customerId
hotelId
bookingId
rating
reviewText
createdAt
updatedAt
```

## AUDIT_LOG

```text
auditId
userId
action
entityType
entityId
timestamp
result
metadata
```

---

# 46. Overall Customer Journey

```text
HOME
  |
  v
SEARCH HOTELS
  |
  v
SEARCH RESULTS
  |
  v
HOTEL DETAILS
  |
  v
ROOM SELECTION
  |
  v
CHECK AVAILABILITY
  |
  +---- unavailable -> ALTERNATIVE ROOMS
  |
  v
SELECT ROOM
  |
  v
APPLY DISCOUNT
  |
  v
CALCULATE PRICE
  |
  v
CHOOSE PAYMENT
  |
  +---- Pay Now -> Sandbox Payment -> Verify
  |
  +---- Pay on Arrival
  |
  v
BOOKING CONFIRMED
  |
  v
QR GENERATED
  |
  v
CUSTOMER ARRIVES
  |
  v
QR SCAN
  |
  v
PHYSICAL ID CHECK
  |
  v
PAYMENT CHECK
  |
  v
CHECK-IN
  |
  v
STAY
  |
  v
CHECK-OUT
  |
  v
COMPLETED
  |
  v
REVIEW
```

---

# 47. Overall Hotel Owner Journey

```text
OWNER LOGIN
    |
    v
DASHBOARD
    |
    +--> ADD HOTEL
    |       |
    |       v
    |     PENDING
    |       |
    |     ADMIN APPROVAL
    |       |
    |       +--> REJECTED
    |       |
    |       +--> APPROVED
    |               |
    |               v
    |             ACTIVE
    |
    +--> ROOMS
    |
    +--> DISCOUNTS
    |
    +--> BOOKINGS
    |
    +--> STAFF
```

---

# 48. Overall Hotel Staff Journey

```text
STAFF LOGIN
    |
    v
STAFF DASHBOARD
    |
    v
QR SCAN / BOOKING SEARCH
    |
    v
BOOKING VALIDATION
    |
    v
PHYSICAL ID CHECK
    |
    v
PAYMENT CHECK
    |
    v
CASH COLLECTION IF NEEDED
    |
    v
CHECK-IN
    |
    v
CUSTOMER STAY
    |
    v
CHECK-OUT
```

---

# 49. Overall Admin Journey

```text
ADMIN LOGIN
    |
    v
ADMIN DASHBOARD
    |
    +--> USERS
    |
    +--> HOTEL OWNERS
    |
    +--> HOTEL STAFF
    |
    +--> HOTELS
    |       |
    |       +--> PENDING
    |       +--> APPROVE
    |       +--> REJECT
    |
    +--> BOOKINGS
    |
    +--> REPORTS
    |
    +--> AUDIT LOG
```

---

# 50. End-to-End Business Flow

```text
                  HOTEL OWNER
                       |
                       v
                  Add Hotel
                       |
                       v
                    PENDING
                       |
                       v
               STOP-N-REST ADMIN
                       |
                +------+------+
                |             |
             REJECT         APPROVE
                              |
                              v
                         HOTEL ACTIVE
                              |
                              v
                           ADD ROOMS
                              |
                              v
                        SET DISCOUNTS
                              |
                              |
CUSTOMER ---------------------+
   |
   v
Search Hotel
   |
   v
Select Dates
   |
   v
Select Room
   |
   v
Check Availability
   |
   +---- unavailable -> recommend same-hotel alternatives
   |
   v
Select Room
   |
   v
Apply Discount
   |
   v
Choose Payment
   |
   +---- Pay Now -> Sandbox Gateway -> Verify
   |
   +---- Pay on Arrival
   |
   v
Booking Confirmed
   |
   v
QR Generated
   |
   v
Customer Arrives
   |
   v
Hotel Staff scans QR
   |
   v
Booking Verified
   |
   v
Physical ID Verified
   |
   v
Payment Verified / Cash Collected
   |
   v
CHECK-IN
   |
   v
STAY
   |
   v
CHECK-OUT
   |
   v
COMPLETED
   |
   v
REVIEW
```

---

# 51. UI Scope

The SRS will contain the following key UI screens:

1. Login.
2. Registration.
3. Home + Hotel Search.
4. Search Results.
5. Hotel Details + Rooms.
6. Booking + Payment Choice.
7. My Bookings.
8. Hotel Owner Dashboard.
9. Hotel/Room Management.
10. Owner Booking Management.
11. Admin Dashboard.
12. Hotel Approval.

Additional implementation screens may exist for QR confirmation, payment, review, discount management, staff management, QR scan, check-in, check-out, reports, and audit log.

---

# 52. Non-Functional Requirements

## Responsive UI

The React application should work consistently across desktop, tablet, and mobile layouts.

## Security

- JWT authentication.
- Role-based authorization.
- Password hashing.
- Validation.
- Secure error responses.
- Sensitive credentials kept out of source control.

## Reliability

- Prevent double booking.
- Verify payment server-side.
- Avoid confirming failed payments.
- Validate check-in rules.
- Use consistent exception handling.

## Performance

- Pagination for large lists.
- Index high-use database fields.
- Avoid unnecessary service calls.

## Maintainability

- Clear microservice boundaries.
- DTOs.
- Unit tests.
- OpenAPI.
- Global exceptions.
- Centralized validation conventions.

---

# 53. Development Phases

## Phase 1: Foundation

- GitLab repository.
- React project.
- Spring Boot services.
- Maven.
- Basic Docker.
- OpenAPI.

## Phase 2: Authentication

- Registration.
- Login.
- Password hashing.
- JWT.
- Roles.

## Phase 3: Hotel Management

- Hotel registration.
- Admin approval.
- Rooms.
- Amenities.
- Discounts.

## Phase 4: Search and Availability

- Hotel search.
- Filters.
- Sorting.
- Pagination.
- Availability.
- Capacity.
- Alternative rooms.

## Phase 5: Booking

- Booking creation.
- Booking hold.
- Price snapshot.
- Cancellation.

## Phase 6: Payment

- Payment service.
- Sandbox gateway.
- Pay Now.
- Pay on Arrival.
- Payment verification.

## Phase 7: Reception Operations

- QR generation.
- QR scanning.
- Hotel staff.
- ID verification record.
- Cash collection.
- Check-in.
- Check-out.

## Phase 8: Review

- Ratings.
- Reviews.
- Eligibility.

## Phase 9: AOP and Audit

- Audit aspect.
- Audit logs.

## Phase 10: Testing

- JUnit.
- Mockito.
- MockMvc.
- Business-rule tests.

## Phase 11: Docker

- Dockerfiles.
- Compose.
- Database containers.
- Service networking.

## Phase 12: CI/CD

- Build.
- Test.
- Package.
- Docker image build.

## Phase 13: Final Integration

- React integration.
- API verification.
- OpenAPI review.
- UI polish.
- SRS updates.

---

# 54. Testing Matrix

| Area | Example Test |
|---|---|
| Auth | Invalid password rejected |
| Auth | Valid credentials generate JWT |
| Authorization | Customer cannot approve hotel |
| Hotel | Owner creates hotel |
| Hotel | Unapproved hotel hidden from search |
| Hotel | Admin approves hotel |
| Room | Owner adds room |
| Availability | Available room returned |
| Availability | Overlapping booking rejected |
| Recommendation | Alternative room suggested |
| Capacity | Oversized guest request rejected |
| Discount | Active discount calculated correctly |
| Booking | Valid booking created |
| Booking | Invalid dates rejected |
| Booking | Cancellation works |
| Payment | Online success confirms payment |
| Payment | Online failure does not confirm paid booking |
| Payment | Pay-on-arrival remains pending until arrival |
| Reception | Valid QR accepted |
| Reception | Wrong-hotel QR rejected |
| Check-in | Valid customer checked in |
| Check-out | Booking completed |
| Review | Completed booking can review |
| AOP | Important actions create audit logs |

---

# 55. Scope Exclusions / Future Enhancements

The following are outside the initial approved scope unless the trainer later requests them:

- Real production payment processing.
- Government ID document upload/storage.
- Automatic legal/license verification.
- SMS integration.
- Email provider integration.
- Maps integration.
- AI hotel recommendations.
- Loyalty points.
- Coupon/promo-code engine.
- Multi-language support.
- Complex refund policy engine.
- Flight or travel package booking.
- Restaurant ordering.
- Real-time chat.

The current project already has sufficient scope for a strong full-stack microservices capstone.

---

# 56. Final Project Rules

The most important approved rules are:

1. React.js is the frontend.
2. Spring Boot 3 is the backend.
3. The system uses microservices.
4. The project uses polyglot persistence.
5. JWT is used for authentication.
6. Hotel approval is manual by the Stop-N-REST Admin.
7. No document/license verification is currently required for hotel approval.
8. Only approved hotels are visible to customers.
9. Room booking is automated after availability validation.
10. Double booking must be prevented.
11. If the requested room is unavailable, other suitable rooms in the same hotel are recommended.
12. Guest capacity must be respected.
13. Discounts can be configured by the Hotel Owner for room types and validity periods.
14. Backend calculates final prices.
15. Booking stores the price snapshot.
16. Pay Now happens during booking.
17. Pay on Arrival means cash payment during check-in.
18. There is no checkout payment in the current scope.
19. Online payment is verified by the backend through the payment gateway flow.
20. QR code is generated for confirmed bookings.
21. QR payload should not expose sensitive personal information.
22. Hotel Staff scans and verifies the booking.
23. Customer physically presents ID at the hotel.
24. The system does not store the government ID document in the current scope.
25. Hotel Staff records that ID verification was completed.
26. Pay-on-arrival cash is collected before room handover.
27. Check-in changes the booking to CHECKED_IN.
28. Check-out changes it to COMPLETED.
29. Reviews are allowed after completed stays.
30. AOP is used for audit logging.
31. OpenAPI documents the backend APIs.
32. JUnit, Mockito and MockMvc cover backend tests.
33. Docker and Docker Compose are required for containerization.
34. GitLab CI or Jenkins handles CI/CD.

---

# 57. Final Project Summary

STOP-N-REST is no longer just a basic hotel CRUD application.

It demonstrates:

```text
Java
  |
  v
Spring Boot 3
  |
  v
REST APIs
  |
  v
Spring Security + JWT
  |
  v
Microservices
  |
  +---- Authentication/User
  |
  +---- Hotel / Room / Discount
  |
  +---- Booking / Availability
  |
  +---- Payment / Sandbox Gateway
  |
  +---- Review
  |
  v
MySQL + MongoDB
  |
  v
Business Logic
  |
  +---- Double-booking prevention
  +---- Alternative room recommendation
  +---- Guest capacity
  +---- Discount calculation
  +---- Payment lifecycle
  +---- QR verification
  +---- Check-in / Check-out
  |
  v
AOP Audit Logging
  |
  v
JUnit + Mockito + MockMvc
  |
  v
OpenAPI / Swagger
  |
  v
React.js
  |
  v
Docker / Docker Compose
  |
  v
GitLab CI / Jenkins
```

This is the current master scope for the Stop-N-Rest capstone. Individual endpoint names, exact database allocation by service, sandbox provider selection, booking-hold duration, cancellation/refund rules, and deployment details can be finalized during implementation while keeping the approved business rules intact.

---

# 58. Reference Basis

The base assignment requirements are taken from the provided Stop-N-Rest project brief, which specifies hotel/property posting and customer room booking, along with milestones for web application/database integration, CI/CD and containerization, security, and unit tests. It also requires microservices architecture, polyglot persistence, responsive UI, Docker/Docker Compose, JWT, CI, and microservices patterns.

The provided sample SRS establishes the expected documentation style: problem statement, features, components, Spring API services, models, UI design, and database diagram. The React.js frontend and the detailed business workflows in this document are part of the approved project design for the FYNDNA training capstone.

---

# End of STOP-N-REST Project Master Document
