# Architecture and Design – Tomer Ben Horin Project

## 📘 System Overview

The **Tomer Ben Horin Project** employs a robust three-tier architecture consisting of:

- **Application Layer**
- **Backend Services Layer**
- **Database Layer**

This separation enables modularity, facilitates debugging, improves system security, and scales with user needs. The architecture follows a classic **client-server model**, using HTTP protocols for communication. Data flows unidirectionally from Application → Backend → Database for storage, and in reverse for retrieval, ensuring that UI never directly accesses the data source. The **Backend layer** is the central unit where all business logic resides.

---

## 🧩 System Components

### 📱 Application Layer

The application interface is a **React Native mobile app**, accessible to general users and admin staff. It includes:

#### ➤ User Interface

- **Class Viewing Module**: Browse available classes by date or instructor.
- **Event Registration Module**: Register for classes or workshops with real-time feedback.
- **Feedback Submission Module**: Send feedback or complaints through a form.
- **Notifications Module**: Receive updates about events or booking statuses.

#### ➤ Admin Interface

- **Session Management**: Create, approve, or cancel class sessions.
- **User Management**: View user data and registration history.
- **Complaint Handling**: View and update the status of submitted complaints.

> **Note**: React Native and Firebase integration allows real-time data updates. State management uses tools like Redux or Context API. Navigation between screens follows stack or tab navigator patterns.

---

### 🧠 Backend Layer

The **backend** is developed in **Node.js** with **Express**, using **JWT** for authentication and **Firebase Admin SDK** for data operations. Key modules include:

#### 🔐 Authentication Module

- Admin login and session creation
- JWT token validation and session handling
- Secure role-based access control

#### 📆 Session Management Module

- Create/update/delete sessions
- Manage instructor schedules
- Handle user session bookings

#### 📥 Registration Module

- Handle event registration requests
- Retrieve and review pending registrations
- Update registration approval status

#### 📰 News & Updates Module

- Post and manage news related to the organization
- Include image uploads and categorization

#### 📢 Feedback & Complaint Module

- Receive complaints or suggestions
- Assign to specific admins
- Track resolution status

---

### 🗃️ Database Layer

Uses **Firestore (NoSQL)** to manage and store documents efficiently in the following structure:

#### 🔹 Users Collection

- `name`: Full name
- `email`: Email address
- `role`: user/admin
- `createdAt`: Timestamp

#### 🔹 Sessions Collection

- `instructor`: Instructor name
- `date`: Session date
- `time`: Time of day
- `status`: confirmed/pending/cancelled
- `createdAt`: Timestamp

#### 🔹 Registrations Collection

- `userId`: Ref to Users
- `sessionId`: Ref to Sessions
- `reason`: Why attending
- `isConfirmed`: Boolean
- `createdAt`: Timestamp

#### 🔹 News Collection

- `title`, `body`, `image`, `publishedAt`

#### 🔹 Complaints Collection

- `userId`, `email`, `description`, `images`, `isResolved`, `createdAt`

> **Note**: Firestore's flexibility supports evolving schemas and real-time updates.

---

## 🔁 Data Flow Diagram

```mermaid
graph TD
  A[User Interface] --> B[API Requests]
  B --> C[Express.js Server]
  C --> D[Firestore Database]
  D --> C
  C --> A
```

---

## 📐 Entity Relationship Diagram (ERD)

```mermaid
erDiagram
  USERS ||--o{ REGISTRATIONS : contains
  SESSIONS ||--o{ REGISTRATIONS : includes
  USERS ||--o{ COMPLAINTS : submits
  USERS ||--o{ NEWS : posts

  USERS {
    string id PK
    string name
    string email
    string role
    timestamp createdAt
  }

  SESSIONS {
    string id PK
    string instructor
    date date
    string time
    string status
    timestamp createdAt
  }

  REGISTRATIONS {
    string id PK
    string userId FK
    string sessionId FK
    string reason
    boolean isConfirmed
    timestamp createdAt
  }

  COMPLAINTS {
    string id PK
    string userId FK
    string email
    string description
    string images
    boolean isResolved
    timestamp createdAt
  }

  NEWS {
    string id PK
    string title
    string body
    string image
    timestamp publishedAt
  }
```

---

## 🕓 Sequence Diagrams

### Admin Adding New Sessions or News

```mermaid
sequenceDiagram
  participant Admin
  participant App
  participant API
  participant DB

  Admin->>App: Fill in form (session/news)
  App->>API: POST /addSession or /addNews
  API->>DB: Store in Firestore
  DB-->>API: Confirm write
  API-->>App: Success message
```

### User Registers for a Session

```mermaid
sequenceDiagram
  participant User
  participant App
  participant API
  participant DB

  User->>App: Select Session and Register
  App->>API: POST /register
  API->>DB: Save registration entry
  DB-->>API: Confirm save
  API-->>App: Show confirmation
```

---

## ✅ Conclusion

This system provides a highly maintainable, scalable, and secure environment tailored for managing sessions, registrations, and feedback for **Tomer Ben Horin's** educational initiatives. With clear separation of responsibilities, use-case-driven architecture, and real-time capabilities via Firebase, the app ensures a responsive and efficient user experience.

---

_Last updated: 2025-04-22