# STOP-N-REST Mermaid Diagrams

## Architecture

```mermaid
flowchart TB
    UI[React.js Frontend] --> G[API Gateway]
    G --> A[Authentication / User Service]
    G --> H[Hotel Service]
    G --> B[Booking Service]
    G --> P[Payment Service]
    G --> R[Review Service]
    H --> HD[(Service-owned DB)]
    B --> BD[(MySQL)]
    A --> AD[(MySQL)]
    P --> PD[(MySQL)]
    R --> RD[(MongoDB)]
    P --> PG[Payment Gateway Sandbox]
```

## Hotel Approval

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> APPROVED : Admin approves
    PENDING --> REJECTED : Admin rejects
    REJECTED --> PENDING : Owner resubmits
    APPROVED --> ACTIVE
```

## Booking and Payment Lifecycle

```mermaid
stateDiagram-v2
    [*] --> RoomSelected
    RoomSelected --> AvailabilityChecked
    AvailabilityChecked --> AlternativeRoomsShown : unavailable
    AlternativeRoomsShown --> RoomSelected : choose another
    AvailabilityChecked --> BookingCreated : available
    BookingCreated --> PaymentChoice
    PaymentChoice --> OnlinePayment : Pay Now
    PaymentChoice --> Confirmed : Pay on Arrival
    OnlinePayment --> PaymentPending
    PaymentPending --> Confirmed : verified success
    PaymentPending --> PaymentFailed : failed
    PaymentFailed --> PaymentPending : retry
    PaymentFailed --> Cancelled : abandon
    Confirmed --> CheckedIn : successful check-in
    Confirmed --> Cancelled : customer cancels
    CheckedIn --> Completed : check-out
    Completed --> [*]
    Cancelled --> [*]
```

## Check-in Sequence

```mermaid
sequenceDiagram
    participant C as Customer
    participant S as Hotel Staff
    participant UI as Staff UI
    participant B as Booking Service
    participant P as Payment Service

    C->>S: Show QR
    S->>UI: Scan QR
    UI->>B: Verify booking reference
    B-->>UI: Booking details
    UI->>B: Verify hotel/date/status
    B-->>UI: Valid
    S->>C: Request physical ID
    C-->>S: Presents ID
    S->>UI: Record ID verification
    UI->>B: Check payment
    B->>P: Get payment status
    P-->>B: Payment status
    alt Pay on Arrival and payment pending
        S->>C: Collect cash
        S->>UI: Record payment
        UI->>P: Mark payment successful
    end
    UI->>B: Check in customer
    B-->>UI: Check-in successful
```

## Online Payment Sequence

```mermaid
sequenceDiagram
    participant C as Customer
    participant R as React
    participant B as Booking Service
    participant P as Payment Service
    participant G as Gateway

    C->>R: Select room
    R->>B: Check availability
    B-->>R: Available
    C->>R: Choose Pay Now
    R->>P: Create payment order
    P->>G: Create sandbox order
    G-->>P: Payment order/token
    P-->>R: Checkout information
    R->>G: Complete test payment
    G-->>P: Gateway result
    P->>G: Verify payment
    G-->>P: Verified result
    P->>B: Payment success
    B-->>R: Booking confirmed
    R-->>C: Confirmation + QR
```

## Customer Journey

```mermaid
flowchart TD
    A[Home] --> B[Search Hotels]
    B --> C[Search Results]
    C --> D[Hotel Details]
    D --> E[Select Room]
    E --> F[Check Availability]
    F -->|Unavailable| G[Recommend Same-Hotel Alternatives]
    G --> E
    F -->|Available| H[Calculate Discount + Price]
    H --> I{Payment Choice}
    I -->|Pay Now| J[Sandbox Payment]
    J -->|Success| K[Booking Confirmed]
    I -->|Pay on Arrival| K
    K --> L[Generate QR]
    L --> M[Customer Arrival]
    M --> N[QR Scan]
    N --> O[Physical ID Verification]
    O --> P{Payment Check}
    P -->|Pay on Arrival| Q[Collect Cash]
    P -->|Already Paid| R[Proceed]
    Q --> R
    R --> S[Check-in]
    S --> T[Stay]
    T --> U[Check-out]
    U --> V[Completed]
    V --> W[Review]
```

## ER Diagram

```mermaid
erDiagram
    USERS {
        BIGINT user_id PK
        VARCHAR username UK
        VARCHAR password
        VARCHAR email UK
        VARCHAR phone
        ENUM role
        ENUM status
    }

    CUSTOMERS {
        BIGINT customer_id PK
        BIGINT user_id FK
        VARCHAR full_name
        VARCHAR address
    }

    HOTEL_OWNERS {
        BIGINT owner_id PK
        BIGINT user_id FK
        VARCHAR owner_name
        VARCHAR company_name
        VARCHAR address
    }

    HOTEL_STAFF {
        BIGINT staff_id PK
        BIGINT user_id FK
        BIGINT hotel_id FK
        VARCHAR staff_name
        ENUM status
    }

    ADMINS {
        BIGINT admin_id PK
        BIGINT user_id FK
    }

    HOTELS {
        BIGINT hotel_id PK
        BIGINT owner_id FK
        VARCHAR hotel_name
        TEXT description
        VARCHAR address
        VARCHAR city
        VARCHAR state
        VARCHAR country
        VARCHAR pincode
        DECIMAL rating
        VARCHAR contact_number
        VARCHAR email
        ENUM approval_status
    }

    ROOMS {
        BIGINT room_id PK
        BIGINT hotel_id FK
        VARCHAR room_number
        VARCHAR room_type
        DECIMAL price_per_night
        INT capacity
        ENUM status
    }

    DISCOUNTS {
        BIGINT discount_id PK
        BIGINT hotel_id FK
        VARCHAR room_type
        DECIMAL discount_percentage
        DATE start_date
        DATE end_date
        ENUM status
    }

    BOOKINGS {
        BIGINT booking_id PK
        BIGINT customer_id FK
        BIGINT hotel_id FK
        BIGINT room_id FK
        DATE check_in_date
        DATE check_out_date
        INT number_of_guests
        DECIMAL base_amount
        DECIMAL discount_amount
        DECIMAL final_amount
        ENUM payment_method
        ENUM payment_status
        ENUM booking_status
    }

    PAYMENTS {
        BIGINT payment_id PK
        BIGINT booking_id FK
        BIGINT customer_id FK
        VARCHAR order_id
        VARCHAR gateway_payment_id
        DECIMAL amount
        VARCHAR currency
        VARCHAR payment_method
        ENUM status
    }

    REVIEWS {
        BIGINT review_id PK
        BIGINT customer_id FK
        BIGINT hotel_id FK
        BIGINT booking_id FK
        INT rating
        TEXT review_text
    }

    AUDIT_LOGS {
        BIGINT audit_id PK
        BIGINT user_id FK
        VARCHAR action
        VARCHAR entity_type
        VARCHAR entity_id
        DATETIME timestamp
        VARCHAR result
    }

    USERS ||--o| CUSTOMERS : has
    USERS ||--o| HOTEL_OWNERS : has
    USERS ||--o| HOTEL_STAFF : has
    USERS ||--o| ADMINS : has
    HOTEL_OWNERS ||--o{ HOTELS : owns
    HOTELS ||--o{ ROOMS : contains
    HOTELS ||--o{ DISCOUNTS : has
    HOTELS ||--o{ HOTEL_STAFF : employs
    CUSTOMERS ||--o{ BOOKINGS : makes
    HOTELS ||--o{ BOOKINGS : receives
    ROOMS ||--o{ BOOKINGS : reserved
    BOOKINGS ||--o{ PAYMENTS : has
    CUSTOMERS ||--o{ PAYMENTS : makes
    CUSTOMERS ||--o{ REVIEWS : writes
    HOTELS ||--o{ REVIEWS : receives
    BOOKINGS ||--o| REVIEWS : generates
    USERS ||--o{ AUDIT_LOGS : creates
```
