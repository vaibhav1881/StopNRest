# ARYAN - COMMIT RECONSTRUCTION PLAN

## Stop-N-Rest / Final-Stop-N-Rest

Branch:

```bash
feature/aryan-booking-payment
```

The repository already contains the common initial project structure. Aryan's branch is responsible for the booking/payment/review/customer business area.

> This is a technically coherent reconstruction from the existing initial and final project states. It is not a claim that this is the literal historical order in which the original final code was written.

---

# 1. Aryan's Responsibility

## Backend

```text
booking-service/
payment-service/
review-service/
```

Business areas:

```text
Booking
Room availability from booking perspective
Reservation lifecycle
Cancellation
Booking pricing
QR generation
Payment
Razorpay
Payment verification
Kafka payment events
Reviews
Ratings
```

## Frontend

Primary customer-facing functionality:

```text
Home
HotelDetails booking portion
Booking flow
MyBookings
Booking confirmation
Payment UI
QR display
Review UI
Customer dashboard functionality
```

Do NOT own:

```text
auth-service/
api-gateway/
hotel-service/
OwnerDashboard
StaffDashboard
```

Those belong to Vaibhav/Tanmay.

---

# 2. Important Ownership Boundary

There are three related areas:

```text
Hotel
Booking
Payment
```

### Tanmay owns

```text
Hotel
Room
Room inventory
Room availability source data
Owner property management
```

### Aryan owns

```text
Booking
Reservation
Booking lifecycle
Payment
Review
Customer booking flow
```

### Vaibhav owns

```text
Authentication
JWT
Roles
Gateway
```

Do not duplicate another member's business logic.

---

# 3. Starting Point

Before starting:

```bash
git checkout feature/aryan-booking-payment
git pull origin feature/aryan-booking-payment
git status
```

The initial repository contains the booking/payment/review service skeletons.

Do not copy the entire final application into this branch.

---

# 4. Do NOT Copy Generated Files

Do NOT copy:

```text
target/
*.class
*.jar
frontend/node_modules/
frontend/dist/
*.log
```

Do NOT commit:

```text
.env
real API secrets
Razorpay private credentials
```

Use environment variables / `.env.example`.

---

# 5. Commit 1 - Configure Booking Service

## Files

```text
booking-service/pom.xml
booking-service/src/main/resources/application.properties
```

Use the final project configuration as the reference.

Booking service uses PostgreSQL.

## Commands

```bash
git add booking-service/pom.xml
git add booking-service/src/main/resources/application.properties

git commit -m "feat(booking): configure booking service dependencies"

git push origin feature/aryan-booking-payment
```

---

# 6. Commit 2 - Add Booking Domain

## New files

Expected booking domain files include:

```text
booking-service/src/main/java/.../model/Booking.java
booking-service/src/main/java/.../model/BookingStatus.java
```

The final booking model contains information such as:

```text
bookingId
customerId
hotelId
roomId
checkInDate
checkOutDate
status
price
payment information
```

Create the complete base model because these are NEW files.

## Commands

```bash
git add booking-service/src/main/java/
git commit -m "feat(booking): add booking domain model"
git push origin feature/aryan-booking-payment
```

Prefer staging only the actual booking model files if other service files exist.

---

# 7. Commit 3 - Add Booking Repository and DTOs

## Files

Create the booking repository and request/response DTOs.

Typical areas:

```text
repository/
dto/
```

Important DTO responsibilities:

```text
Create booking request
Booking response
Booking status
Booking dates
Room/hotel/customer references
```

## Commands

```bash
git add booking-service/src/main/java/.../repository/
git add booking-service/src/main/java/.../dto/

git commit -m "feat(booking): add booking repository and DTOs"

git push origin feature/aryan-booking-payment
```

---

# 8. Commit 4 - Implement Booking Creation

## Files

Typically:

```text
BookingService.java
BookingServiceImpl.java
BookingController.java
```

Implement:

```text
create booking
validate customer
validate hotel
validate room
validate dates
calculate booking price
save booking
```

The booking should reference:

```text
customerId
hotelId
roomId
```

Do not implement hotel CRUD here.

## Commands

```bash
git add booking-service/src/main/java/.../service/
git add booking-service/src/main/java/.../controller/

git commit -m "feat(booking): implement booking creation"

git push origin feature/aryan-booking-payment
```

---

# 9. Commit 5 - Add Room Availability Validation

Booking must prevent overlapping reservations.

The booking service should check:

```text
requested room
check-in
check-out
existing bookings
```

before confirming a booking.

Example:

```text
Room 101
10 Aug - 12 Aug
```

A second booking:

```text
Room 101
11 Aug - 13 Aug
```

must be rejected.

The hotel service owns the room itself. Booking service owns reservation conflict checking.

## Commands

```bash
git add booking-service/src/main/java/.../service/
git add booking-service/src/main/java/.../repository/

git commit -m "feat(booking): validate room availability"

git push origin feature/aryan-booking-payment
```

If these files already appeared in Commit 4, MODIFY them instead of replacing them.

---

# 10. Commit 6 - Implement Booking Lifecycle

Implement booking state transitions.

Expected flow:

```text
PENDING_PAYMENT
       ↓
CONFIRMED
       ↓
CHECKED_IN
       ↓
COMPLETED
```

Cancellation can branch from the appropriate states.

Important operations:

```text
confirm
cancel
check-in
check-out
```

## Commands

```bash
git add booking-service/src/main/java/.../service/
git add booking-service/src/main/java/.../controller/

git commit -m "feat(booking): implement booking lifecycle"

git push origin feature/aryan-booking-payment
```

---

# 11. Commit 7 - Add Booking Cancellation

If cancellation is not already cleanly separated from Commit 6, make this its own focused commit.

Implement:

```text
cancel booking
validate booking status
prevent invalid cancellation
update status
```

## Command

```bash
git add booking-service/src/main/java/.../

git commit -m "feat(booking): implement booking cancellation"

git push origin feature/aryan-booking-payment
```

---

# 12. Commit 8 - Add Booking Check-in / Check-out

Implement booking operations used by hotel staff.

Important:

```text
Staff authorization is based on the authenticated user's role
and assigned hotel.

Booking service should verify that the staff member's assigned
hotel matches the booking's hotel.
```

Expected operations:

```text
check-in
check-out
```

Do not implement the staff dashboard here. Tanmay owns that frontend.

## Command

```bash
git add booking-service/src/main/java/.../

git commit -m "feat(booking): add check-in and check-out operations"

git push origin feature/aryan-booking-payment
```

---

# 13. Commit 9 - Add QR Generation

Booking confirmation contains a QR representation of the reservation.

Typical information:

```text
bookingId
customerId
hotelId
roomId
```

The final project contains QR-related booking functionality.

Create/update the QR utility/service and booking response as needed.

## Commands

```bash
git add booking-service/src/main/java/.../

git commit -m "feat(booking): add booking QR generation"

git push origin feature/aryan-booking-payment
```

---

# 14. Commit 10 - Configure Payment Service

## Files

```text
payment-service/pom.xml
payment-service/src/main/resources/application.properties
```

Configure:

```text
PostgreSQL
Razorpay dependencies
Kafka
service configuration
```

Do NOT commit actual secret credentials.

Use:

```text
RAZORPAY_KEY_ID
RAZORPAY_KEY_SECRET
```

through environment configuration.

## Commands

```bash
git add payment-service/pom.xml
git add payment-service/src/main/resources/application.properties

git commit -m "feat(payment): configure payment service"

git push origin feature/aryan-booking-payment
```

---

# 15. Commit 11 - Add Payment Domain

Create the payment model and repository.

Typical fields:

```text
paymentId
bookingId
customerId
amount
currency
status
razorpayOrderId
razorpayPaymentId
createdAt
updatedAt
```

## Commands

```bash
git add payment-service/src/main/java/.../model/
git add payment-service/src/main/java/.../repository/

git commit -m "feat(payment): add payment domain and repository"

git push origin feature/aryan-booking-payment
```

---

# 16. Commit 12 - Implement Razorpay Order Creation

The final project uses Razorpay.

Implement:

```text
create Razorpay order
store order reference
return payment/order information
```

The Razorpay secret must come from configuration/environment variables.

Never commit:

```text
real secret
private key
production credential
```

## Commands

```bash
git add payment-service/src/main/java/.../service/
git add payment-service/src/main/java/.../controller/

git commit -m "feat(payment): integrate Razorpay order creation"

git push origin feature/aryan-booking-payment
```

---

# 17. Commit 13 - Implement Payment Verification

Implement verification of:

```text
razorpay_order_id
razorpay_payment_id
razorpay_signature
```

The backend must verify the signature rather than trusting frontend success.

Update:

```text
payment status
booking/payment relationship
```

## Commands

```bash
git add payment-service/src/main/java/.../

git commit -m "feat(payment): verify Razorpay payment signatures"

git push origin feature/aryan-booking-payment
```

---

# 18. Commit 14 - Add Kafka Payment Events

The final project uses Kafka for asynchronous payment/booking communication.

Typical flow:

```text
Payment Service
      ↓
Kafka Event
      ↓
Booking Service
      ↓
Update booking/payment state
```

Implement/update:

```text
Kafka producer
Kafka consumer
payment event
booking update handling
```

## Commands

```bash
git add payment-service/src/main/java/.../
git add booking-service/src/main/java/.../

git commit -m "feat(payment): publish payment events through Kafka"

git push origin feature/aryan-booking-payment
```

Important:

This is one of the places where Aryan legitimately modifies files in BOTH services.

That is fine because the feature crosses service boundaries.

---

# 19. Commit 15 - Add Payment Tests

Test:

```text
payment creation
amount handling
Razorpay order creation
payment verification
invalid signature
payment status
```

Do not test using real money.

Use Razorpay test mode/mocks where appropriate.

## Commands

```bash
git add payment-service/src/test/

git commit -m "test(payment): add payment service tests"

git push origin feature/aryan-booking-payment
```

---

# 20. Commit 16 - Configure Review Service

## Files

```text
review-service/pom.xml
review-service/src/main/resources/application.properties
```

The review service uses MongoDB.

## Commands

```bash
git add review-service/pom.xml
git add review-service/src/main/resources/application.properties

git commit -m "feat(review): configure review service"

git push origin feature/aryan-booking-payment
```

---

# 21. Commit 17 - Add Review Domain

Create:

```text
Review.java
ReviewRepository.java
Review DTOs
```

Important data:

```text
reviewId
hotelId
customerId
rating
comment
createdAt
updatedAt
```

## Commands

```bash
git add review-service/src/main/java/.../model/
git add review-service/src/main/java/.../repository/
git add review-service/src/main/java/.../dto/

git commit -m "feat(review): add review domain and repository"

git push origin feature/aryan-booking-payment
```

---

# 22. Commit 18 - Implement Review APIs

Implement:

```text
create review
get review
get hotel reviews
get customer reviews
calculate hotel rating
```

Expected API areas:

```text
/api/reviews
/api/reviews/{reviewId}
/api/reviews/hotel/{hotelId}
/api/reviews/customer/{customerId}
```

## Commands

```bash
git add review-service/src/main/java/.../service/
git add review-service/src/main/java/.../controller/

git commit -m "feat(review): implement review and rating APIs"

git push origin feature/aryan-booking-payment
```

---

# 23. Commit 19 - Add Booking Tests

Test:

```text
booking creation
invalid dates
room availability
cancellation
check-in
check-out
booking status
```

## Commands

```bash
git add booking-service/src/test/

git commit -m "test(booking): add booking service tests"

git push origin feature/aryan-booking-payment
```

---

# 24. Commit 20 - Add Review Tests

Test:

```text
create review
get reviews
hotel reviews
customer reviews
rating calculation
```

## Commands

```bash
git add review-service/src/test/

git commit -m "test(review): add review service tests"

git push origin feature/aryan-booking-payment
```

---

# 25. Commit 21 - Customer Booking Frontend

Customer booking UI belongs to Aryan.

Potential files:

```text
frontend/src/pages/Home.jsx
frontend/src/pages/HotelDetails.jsx
frontend/src/pages/Dashboard.jsx
frontend/src/components/MyBookings.jsx
```

Be careful with `HotelDetails.jsx`, because Tanmay also works on hotel display/location functionality.

Aryan should modify only the booking-related parts:

```text
select room
select dates
booking request
price display
booking submission
```

Do not overwrite Tanmay's hotel/location changes.

## Commands

```bash
git add frontend/src/pages/HotelDetails.jsx
git add frontend/src/components/MyBookings.jsx

git commit -m "feat(customer): add customer booking flow"

git push origin feature/aryan-booking-payment
```

---

# 26. Commit 22 - Add Customer Payment UI

Implement the frontend payment flow:

```text
booking created
       ↓
payment order
       ↓
Razorpay checkout
       ↓
payment result
       ↓
confirmation
```

Do not put Razorpay secret credentials in React.

Only public/test key information that is safe for browser use should be exposed.

## Commands

```bash
git add frontend/src/

git commit -m "feat(customer): add payment checkout flow"

git push origin feature/aryan-booking-payment
```

Before committing, verify that `git status` does not include unrelated frontend files.

---

# 27. Commit 23 - Add Booking Confirmation and QR UI

Implement customer-facing:

```text
booking confirmation
booking details
QR display
```

Potential final-project component:

```text
frontend/src/components/QRCodeDisplay.jsx
```

## Commands

```bash
git add frontend/src/components/QRCodeDisplay.jsx
git add frontend/src/

git commit -m "feat(customer): add booking confirmation and QR display"

git push origin feature/aryan-booking-payment
```

---

# 28. Commit 24 - Add Customer Review UI

Implement:

```text
submit review
rating
comment
view hotel reviews
```

Potential files:

```text
frontend/src/pages/HotelDetails.jsx
frontend/src/components/
```

Coordinate with Tanmay if modifying `HotelDetails.jsx`.

## Command

```bash
git add frontend/src/

git commit -m "feat(customer): add hotel review and rating UI"

git push origin feature/aryan-booking-payment
```

---

# 29. Commit 25 - Add Customer Booking Tests / Final Fixes

Run:

```bash
cd booking-service
./mvnw test

cd ../payment-service
./mvnw test

cd ../review-service
./mvnw test
```

Fix actual issues.

Only commit actual fixes.

Example:

```bash
git add booking-service/src/
git add payment-service/src/
git add review-service/src/

git commit -m "fix(customer): resolve booking payment integration issues"

git push origin feature/aryan-booking-payment
```

Do not create a fake "final" commit if there is nothing to fix.

---

# 30. Handling Files Modified by Multiple Commits

Example:

```text
BookingServiceImpl.java
```

Commit 4:

```text
create booking
```

Commit 5:

```text
availability
```

Commit 6:

```text
lifecycle
```

Commit 7:

```text
cancellation
```

Commit 8:

```text
check-in/out
```

That is perfectly valid.

The process is:

```text
Commit 4
→ create base BookingServiceImpl.java

Commit 5
→ modify existing BookingServiceImpl.java
→ add availability logic

Commit 6
→ modify existing BookingServiceImpl.java
→ add lifecycle logic

Commit 7
→ modify existing BookingServiceImpl.java
→ add cancellation

Commit 8
→ modify existing BookingServiceImpl.java
→ add check-in/out
```

Never replace the file with the final version for every commit.

---

# 31. Another Example: Payment Service

```text
PaymentService.java

Commit 11
→ create service

Commit 12
→ add Razorpay order creation

Commit 13
→ add signature verification

Commit 14
→ add Kafka event publishing
```

Git history:

```text
PaymentService.java
        │
        ├── created
        ├── Razorpay added
        ├── verification added
        └── Kafka added
```

This is normal.

---

# 32. Frontend Overlap: HotelDetails.jsx

This is likely to be the biggest frontend conflict.

Tanmay may add:

```text
hotel information
amenities
location
room display
map
```

Aryan may add:

```text
room selection
dates
booking
payment
reviews
```

Do NOT copy the final `HotelDetails.jsx` wholesale into both branches.

Instead:

```text
Tanmay branch
→ add hotel/location functionality

Aryan branch
→ start from Tanmay-compatible/develop state when appropriate
→ add booking/payment/review functionality
```

If both branches must independently modify it before merging, resolve the conflict manually during integration.

---

# 33. Frontend Overlap: App.jsx

`App.jsx` is shared infrastructure.

Coordinate with Vaibhav/Tanmay.

Aryan should not rewrite the entire routing file.

If you need to add a route:

```text
/bookings
/payment
```

make the smallest possible change.

Example:

```bash
git diff frontend/src/App.jsx
```

Then commit only that change.

---

# 34. Shared Files

Coordinate before modifying:

```text
frontend/src/App.jsx
frontend/src/pages/HotelDetails.jsx
frontend/src/components/Navbar.jsx
frontend/package.json
docker-compose.yml
docker-compose.services.yml
.env.example
README.md
```

---

# 35. Daily Git Workflow

Start:

```bash
git checkout feature/aryan-booking-payment
git pull origin feature/aryan-booking-payment
git status
```

After a change:

```bash
git diff
```

Then:

```bash
git status
git add <specific-files>
git commit -m "feat(booking): meaningful change"
git push origin feature/aryan-booking-payment
```

---

# 36. Avoid Blind git add .

Prefer:

```bash
git add booking-service/src/main/java/.../BookingServiceImpl.java
```

instead of:

```bash
git add .
```

This prevents accidentally committing:

```text
Tanmay's changes
Vaibhav's changes
.env
target/
node_modules/
temporary files
```

---

# 37. Aryan's Suggested Commit Sequence

A reasonable final sequence is:

```text
1.  Configure Booking Service
2.  Add Booking domain
3.  Add Booking repository and DTOs
4.  Implement Booking creation
5.  Add room availability validation
6.  Implement booking lifecycle
7.  Implement cancellation
8.  Add check-in/check-out
9.  Add booking QR
10. Configure Payment Service
11. Add Payment domain
12. Integrate Razorpay order creation
13. Add payment verification
14. Add Kafka payment events
15. Add Payment tests
16. Configure Review Service
17. Add Review domain
18. Implement Review APIs
19. Add Booking tests
20. Add Review tests
21. Add customer booking frontend
22. Add customer payment frontend
23. Add confirmation and QR UI
24. Add customer review UI
25. Integration fixes/tests
```

Do not force all 25 commits if the actual changes naturally combine. Meaningful history matters more than commit count.

---

# 38. Pull Request

After the branch is complete:

```text
feature/aryan-booking-payment
            ↓
           PR
            ↓
         develop
```

PR title:

```text
Implement Booking, Payment and Review Modules
```

PR description:

```text
Changes:
- Added booking service
- Added booking lifecycle
- Added room availability validation
- Added cancellation
- Added check-in/check-out
- Added booking QR
- Integrated Razorpay
- Added payment verification
- Added Kafka payment events
- Added review service
- Added rating calculation
- Added customer booking flow
- Added customer payment flow
- Added booking confirmation
- Added review UI
- Added service tests
```

---

# 39. Final Testing

## Booking

```text
[ ] Create booking
[ ] Validate dates
[ ] Validate room availability
[ ] Calculate price
[ ] Confirm booking
[ ] Cancel booking
[ ] Check-in
[ ] Check-out
[ ] Generate QR
```

## Payment

```text
[ ] Create payment/order
[ ] Razorpay test checkout
[ ] Verify signature
[ ] Update payment state
[ ] Publish Kafka event
[ ] Booking reacts to payment event
```

## Review

```text
[ ] Create review
[ ] Get hotel reviews
[ ] Get customer reviews
[ ] Calculate average rating
[ ] Display rating
```

## Customer

```text
[ ] Browse hotels
[ ] Open hotel
[ ] Select room
[ ] Select dates
[ ] Book
[ ] Pay
[ ] See confirmation
[ ] See QR
[ ] View booking
[ ] Review hotel
```

---

# 40. Security Checks

Aryan must verify:

```text
[ ] Customer cannot modify another customer's booking
[ ] Customer cannot cancel another customer's booking
[ ] Staff cannot check-in another hotel's booking
[ ] Staff cannot check-out another hotel's booking
[ ] Payment signature is verified server-side
[ ] Razorpay secret is never exposed in frontend
```

The staff-specific authorization should be coordinated with Tanmay and Vaibhav.

---

# 41. Monday Integration

After Aryan's PR is merged:

```bash
git checkout develop
git pull origin develop
```

Run all services.

Test:

```text
Customer
   ↓
Hotel
   ↓
Room
   ↓
Booking
   ↓
Payment
   ↓
Kafka
   ↓
Booking confirmation
   ↓
QR
   ↓
Staff check-in
   ↓
Staff check-out
   ↓
Review
```

This is the most important end-to-end flow.

---

# 42. Final Release

After all three branches are integrated:

```text
feature/vaibhav-auth-gateway
             ↓
feature/tanmay-hotel-staff
             ↓
feature/aryan-booking-payment
             ↓
           develop
             ↓
      integration testing
             ↓
            main
```

Then:

```bash
git checkout main
git pull origin main

git tag v1.0.0-final
git push origin v1.0.0-final
```

---

# 43. Final Aryan Ownership

Aryan should be able to explain:

```text
Customer
   ↓
Booking
   ↓
Room availability
   ↓
Payment
   ↓
Razorpay
   ↓
Kafka
   ↓
Booking confirmation
   ↓
QR
   ↓
Review
```

Aryan should NOT claim ownership of:

```text
JWT generation
API Gateway
Hotel CRUD
Room CRUD
Owner dashboard
Staff registration
Hotel-scoped staff assignment
```

Those belong to Vaibhav/Tanmay.

---

# 44. Final Checklist

```text
[ ] Booking service compiles
[ ] Payment service compiles
[ ] Review service compiles
[ ] PostgreSQL works
[ ] MongoDB review service works
[ ] Kafka works
[ ] Booking creation works
[ ] Availability works
[ ] Cancellation works
[ ] Check-in works
[ ] Check-out works
[ ] QR works
[ ] Razorpay test payment works
[ ] Payment signature verification works
[ ] Kafka payment event works
[ ] Reviews work
[ ] Customer booking UI works
[ ] Customer payment UI works
[ ] Customer QR UI works
[ ] Customer review UI works
[ ] No secrets committed
[ ] No target/ committed
[ ] No node_modules/ committed
[ ] Only Aryan-owned changes are in branch
[ ] PR created to develop
```

---

# Final Principle

A source file can appear in many commits.

For example:

```text
BookingServiceImpl.java

Commit 4
→ created

Commit 5
→ availability added

Commit 6
→ lifecycle added

Commit 7
→ cancellation added

Commit 8
→ check-in/check-out added
```

That is exactly how Git is supposed to work.

For the first commit that creates a file:

```text
copy/create the complete base file
```

For later commits:

```text
modify the existing file
git diff
git add <file>
git commit
```

Do NOT replace the existing file with the final version on every commit.

The goal is a coherent, technically understandable branch where each commit represents a real unit of functionality.
