# 🖼️ Architecture and Design – Tomer Ben Horin Artist Management System
## 📘 System Overview

The **Tomer Ben Horin Project** employs a robust three-tier architecture consisting of:

- **Application Layer**
- **Backend Services Layer**
- **Database Layer**

This separation enables modularity, facilitates debugging, improves system security, and scales with user needs. The architecture follows a classic **client-server model**, using HTTP protocols for communication. Data flows unidirectionally from Application → Backend → Database for storage, and in reverse for retrieval, ensuring that UI never directly accesses the data source. The **Backend layer** is the central unit where all business logic resides.

---

## 🧩 System Components

### 📱 Application Layer

The application supports **two primary user roles**:

#### ➤ Admin Interface

- **Dashboard**: View and manage all exhibitions, with search/filter capabilities.
- **Create New Exhibition**:
  - Title
  - Location and address
  - Assigned artists (from existing artist database)
  - Opening/Closing dates
  - Gallery upload: each artwork includes:
    - Image
    - Size (e.g., 50x70)
    - Technique
    - Title
    - Artist (linked from DB)
    - Phone
    - Serial number (auto-generated)
- **Edit Exhibition Page**:
  - Full content editing
  - Add more artworks
- **Artist Profile Management**:
  - View all registered artists
  - Edit artist details
- **Data Export**:
  - Artist profile as styled PDF
  - Label list per exhibition
  - Artwork summary table per exhibition (with thumbnails)

#### ➤ Artist Interface

- **Exhibition View**:
  - See only exhibitions they are associated with
  - View full exhibition content and artwork gallery
- **Registration Page**:
  - Self-registration form:
    - Full name
    - Phone
    - Email
    - Profile picture
    - Address
    - Artist bio
- **Profile Page**:
  - View/edit own profile

---

### 🧠 Backend Layer

The **backend** is developed in **Node.js** with **Express**, using **JWT** for authentication and **Firebase Admin SDK** for data operations. Key modules include:

#### 🔐 Authentication Module

- Admin login and exhibition creation
- JWT token validation and exhibition handling
- Secure role-based access control

#### 📆 Exhibition Management Module

- Create/update/delete exhibition 
- Manage exhibition schedules
- Handle user exhibition bookings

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

### 🔹 Exhibitions Collection

- `title`, `location`, `address`
- `artists`: array of references
- `startDate`, `endDate`
- `createdAt`

### 🔹 Artworks Collection

- `image`
- `size`
- `technique`
- `title`
- `artistId`: reference to Artists
- `phone`
- `serialNumber`: auto-generated
- `exhibitionId`: reference

### 🔹 Artists Collection

- `name`, `phone`, `email`, `profileImage`, `address`, `bio`
- `createdAt`

---

## 🖨️ Export Functions

### PDF Exports

- **Artist Profile PDF** – Styled profile based on artist’s data
- **Label List** – Based on exhibition, includes:
  - Artist name
  - Artwork name
  - Phone number
  - Email
- **Artwork Summary Sheet** – Gallery of artworks in an exhibition including:
  - Images
  - Titles
  - Metadata in tabular form

> Templates are pre-defined for all export types.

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
  exhibition ||--o{ REGISTRATIONS : includes
  USERS ||--o{ COMPLAINTS : submits
  USERS ||--o{ NEWS : posts

  USERS {
    string id PK
    string name
    string email
    string role
    timestamp createdAt
  }

  EXHIBITION {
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
    string exhibition Id
    string reason
    boolean isConfirmed
    timestamp createdAt time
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

### Admin Adding New Exhibition or News

```mermaid
sequenceDiagram
  participant Admin
  participant App
  participant API
  participant DB

  Admin->>App: Fill in form (exhibition/news)
  App->>API: POST /addExhibition or /addNews
  API->>DB: Store in Firestore
  DB-->>API: Confirm write
  API-->>App: Success message
```

### User Registers for a Exhibition

```mermaid
sequenceDiagram
  participant User
  participant App
  participant API
  participant DB

  User->>App: Select Exhibition and Register
  App->>API: POST /register
  API->>DB: Save registration entry
  DB-->>API: Confirm save
  API-->>App: Show confirmation
```

## ✅ Conclusion

This updated system allows efficient management of exhibitions and artists through a responsive, scalable platform. Administrators can manage content and data-rich exhibitions, while artists can register and participate independently. All data can be exported in styled formats for offline use and print.

2025-04-22