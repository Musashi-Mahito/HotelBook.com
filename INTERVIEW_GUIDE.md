# 🚀 MERN Hotel Booking System - Technical Interview Guide & Architecture Deep-Dive

This document is designed to help you explain the **Hotel Booking System** during technical interviews. It covers the high-level architecture, database schemas, core technical workflows (with code snippets), key design decisions, and common interview questions with structured answers.

---

## 📌 Table of Contents
1. [🌟 High-Level Overview](#-high-level-overview)
2. [🏗️ System Architecture & Decoupling](#%EF%B8%8F-system-architecture--decoupling)
3. [💾 Database Design & Relational Subdocuments](#-database-design--relational-subdocuments)
4. [⚡ Key Tech Stack & Workflows (With Code Snippets)](#-key-tech-stack--workflows-with-code-snippets)
   - [A. Custom URL-Parameter-Based JWT Verification](#a-custom-url-parameter-based-jwt-verification)
   - [B. Dynamic Search & Client-Side Availability Verification](#b-dynamic-search--client-side-availability-verification)
   - [C. Concurrent Booking & Mongoose Positional Array Update](#c-concurrent-booking--mongoose-positional-array-update)
   - [D. MongoDB Aggregation for Admin Dashboard Analytics](#d-mongodb-aggregation-for-admin-dashboard-analytics)
   - [E. Direct Cloudinary REST Image Uploads](#e-direct-cloudinary-rest-image-uploads)
5. [🧠 Common Technical Interview Q&A](#-common-technical-interview-qa)
6. [📈 Future Scalability & Architecture Improvements](#-future-scalability--architecture-improvements)

---

## 🌟 High-Level Overview

This is a full-stack, production-grade hotel booking platform built using the **MERN (MongoDB, Express, React, Node.js)** stack. The application consists of three main modules:
*   **Customer Web App (Client)**: A user-facing search and booking portal where clients filter hotels by city, dates, and capacity, and book individual rooms.
*   **Admin Dashboard**: A business management console where administrators manage inventory (hotels and rooms), view transaction counts, upload media assets, and manage user accounts.
*   **Backend REST API**: A stateless Node.js/Express server that acts as the data-handling gateway, applying JWT authentication, custom routing middleware, and database access.

---

## 🏗️ System Architecture & Decoupling

The project uses a fully decoupled architecture, separating client-side presentation from backend business logic.

```mermaid
graph TD
    subgraph ClientApp ["Client Portal (React - Port 3000)"]
        A[Search & Room Listing UI] -->|Axios REST Calls| B[State Management: Context API & useReducer]
    end

    subgraph AdminApp ["Admin Portal (React - Port 3001)"]
        C[Inventory CRUD & Stats UI] -->|Direct REST Upload| H[Cloudinary API]
        C -->|Axios REST Calls| D[State Management: Auth Context]
    end

    subgraph ExpressBackend ["Express.js API Server (Node.js - Port 8080)"]
        E[API Router / Routes] -->|Custom Auth Middleware| F[Controllers / Business Logic]
        F -->|Mongoose Queries| G[(MongoDB Database)]
    end

    B -->|Fetch Hotels / PATCH Rooms| E
    D -->|Post Hotels / Manage Rooms| E
```

### Folder Structure
*   `server/`: Contains backend API routing, database schemas, controllers, and error handlers.
*   `client/`: User-facing application utilizing React, React Context, and date-range pickers.
*   `admin/`: Management panel with analytical components and asset uploading tools.

---

## 💾 Database Design & Relational Subdocuments

The database layer is modeled in **MongoDB** using **Mongoose**. Because MongoDB is a document-based NoSQL database, the schema has been optimized to handle relational-like data (hotels, rooms, bookings) without the overhead of heavy joins.

```mermaid
erDiagram
    USER {
        ObjectId id PK
        string username
        string email
        string password
        string profilePicture
        boolean isAdmin
    }
    HOTEL {
        ObjectId id PK
        string name
        string type
        string city
        string address
        string distance
        string[] photos
        string[] rooms "Array of Room ObjectIds"
        number cheapestPrice
        number rating
        boolean featured
    }
    ROOM {
        ObjectId id PK
        string title
        number price
        number maxPeople
        string description
        object[] roomNumbers "Array of Subdocuments"
    }
    ROOM ||--o{ ROOM_NUMBER_SUBDOC : contains
    ROOM_NUMBER_SUBDOC {
        ObjectId id PK
        number number
        Date[] unavailableDates
    }
```

### Architectural Highlight: Denormalized Availability
Instead of creating a dedicated `Booking` table/collection, the system stores unavailable dates directly inside the `Room` document as a subdocument array:
```javascript
roomNumbers: [{ 
    number: Number, 
    unavailableDates: { type: [Date] } 
}]
```
*   **Why?** This prevents relational joins during availability checks. When loading a hotel's rooms, we fetch the `Room` documents directly, and availability is determined on-the-fly by intersecting the user's requested date-range with the `unavailableDates` array.

---

## ⚡ Key Tech Stack & Workflows (With Code Snippets)

### A. Custom URL-Parameter-Based JWT Verification
Instead of standard cookie-based or authorization header-based transmission, this application secures administrative and user-specific endpoints by passing the JWT directly in the request URL parameters (`/:access_token`).

#### Backend Implementation (`server/utils/verification.js`):
```javascript
export const verifyToken = (req, res, next) => {
    // Extract access token from URL parameters
    const token = req.params.access_token;

    if (!token)
        return res.status(401).json({ error: "Unauthorized" });

    try {
        // Verify JWT signature using server secret key
        const decodedToken = jwt.verify(token, process.env.JWT_SECRET_KEY);
        req.user = decodedToken; // Inject decoded payload (id, isAdmin) into request context
        next();
    } catch (error) {
        next(createError(403, "Token is not valid"));
    }
};

export const verifyAdmin = (req, res, next) => {
    verifyToken(req, res, () => {
        // Ensure user payload has admin flag active
        if (req.user.isAdmin) {
            next();
        } else {
            return next(createError(403, "Unauthorized"));
        }
    });
};
```

#### Application in Routing (`server/routes/hotels.js`):
```javascript
// Secured POST endpoint: Only administrative tokens permit hotel creation
router.post('/:access_token', verifyAdmin, createHotel);
```

---

### B. Dynamic Search & Client-Side Availability Verification
When a user searches for a hotel, their parameters (destination, date range, capacity options) are stored in a global React state using the **Context API** combined with `useReducer` to prevent prop-drilling.

When the customer views the booking modal, the application calculates all intermediate dates in the selected range and evaluates whether they overlap with any room's `unavailableDates`.

#### Client-Side Logic (`client/src/components/Reserve/reserve.js`):
```javascript
// 1. Generate array of timestamps for each date in the requested range
const getDatesInRange = (startDate, endDate) => {
    const start = new Date(startDate);
    const end = new Date(endDate);
    const date = new Date(start.getTime());
    let list = [];

    while (date <= end) {
        list.push(new Date(date).getTime());
        date.setDate(date.getDate() + 1);
    }
    return list;
};

const allDates = getDatesInRange(requestedDates[0].startDate, requestedDates[0].endDate);

// 2. Perform intersection checks on the room's unavailable dates
const isAvailable = (roomNumber) => {
    const isFound = roomNumber?.unavailableDates?.some((date) =>
        allDates.includes(new Date(date).getTime())
    ) || false;

    return !isFound; // Returns true only if no date conflicts exist
};
```

---

### C. Concurrent Booking & Mongoose Positional Array Update
When a user checks out, the backend updates the room's availability state. Because room numbers are stored inside nested subdocuments under the `Room` collection, the server uses Mongoose's **positional operator (`$`)** to push dates directly into the matching subdocument array.

#### Controller Code (`server/controllers/room.js`):
```javascript
export const updateRoomAvailability = async (req, res, next) => {
    try {
        await Room.updateOne(
            { "roomNumbers._id": req.params.roomId }, // Match specific nested subdocument ID
            {
                $push: {
                    "roomNumbers.$.unavailableDates": req.body.dates // '$' represents the matched index
                },
            }
        );
        res.status(200).json("Room status has been updated.");
    } catch (err) {
        next(err);
    }
};
```

---

### D. MongoDB Aggregation for Admin Dashboard Analytics
To keep track of future metrics, the Admin Dashboard shows the current number of future bookings. The server computes this by running an **aggregation pipeline** on MongoDB:

#### Aggregation pipeline (`server/controllers/room.js`):
```javascript
export const getBookingCount = async (req, res, next) => {
    const currentDate = new Date();
    try {
        const count = await Room.aggregate([
            // Deconstructs the roomNumbers array to process subdocuments independently
            { $unwind: '$roomNumbers' },
            // Deconstructs the unavailableDates array to process individual dates
            { $unwind: '$roomNumbers.unavailableDates' },
            // Filter only bookings scheduled in the future
            {
                $match: {
                    'roomNumbers.unavailableDates': { $gte: currentDate },
                },
            },
            // Group and return the cumulative count of matching documents
            {
                $count: 'unavailableDatesCount',
            },
        ]);
        const unavailableDatesCount = count[0]?.unavailableDatesCount || 0;
        res.json({ count: unavailableDatesCount });
    } catch (error) {
        next(error);
    }
};
```

---

### E. Direct Cloudinary REST Image Uploads
To prevent the Express server from bottlenecking when admins upload multi-megapixel hotel photos, the client uploads binary images directly to Cloudinary using their REST API. Only the returned secure URL strings are sent to the Node.js server.

#### Frontend Code (`admin/src/pages/CreateHotel/createHotel.js`):
```javascript
const handleUpload = async (e) => {
    e.preventDefault();
    setCreating(true);
    try {
        // Upload images concurrently using Promise.all
        const list = await Promise.all(
            Object.values(files).map(async (file) => {
                const data = new FormData();
                data.append("file", file);
                data.append("upload_preset", "HotelBook.com"); // Cloudinary configuration preset
                data.append("cloud_name", "dox9ptswj");
                
                const uploadRes = await axios.post(
                    "https://api.cloudinary.com/v1_1/dox9ptswj/image/upload",
                    data
                );

                const { url } = uploadRes.data;
                return url; // Secure URL returned by Cloudinary CDN
            })
        );

        const newhotel = {
            ...formData,
            photos: list, // Inject CDN URLs into metadata payload
        };

        // Post finalized metadata to backend
        await axios.post(`${baseURL}/hotel/${localStorage.getItem('access_token')}`, newhotel);
        navigate('/hotels');
    } catch (err) {
        console.log(err);
    }
};
```

---

## 🧠 Common Technical Interview Q&A

### Q1: How did you design the database schemas to support room bookings, and what are the trade-offs of this approach?
**Answer**: 
*   **Design**: The system uses a denormalized schema. Instead of separating bookings into a distinct collection, room numbers are represented as subdocuments under the `Room` collection, and each room subdocument contains an array of `unavailableDates` (dates when the room is reserved).
*   **Trade-off (Pros)**: High read throughput. When fetching a hotel's rooms, we get all the availability details in a single query without doing any `$lookup` or application-level joins. 
*   **Trade-off (Cons)**: Document growth. MongoDB documents have a 16MB limit. If a room gets booked every day for several years, the `unavailableDates` array will grow, which could degrade performance. In a production system at scale, we should migrate older dates to an archive table or use a dedicated `Booking` collection with appropriate indexes.

### Q2: Why did you pass the JWT in the URL parameters instead of HTTP headers or HttpOnly cookies? What are the implications?
**Answer**: 
*   **Design Choice**: The project passes the token as a URL parameter (`/:access_token`) which the backend intercepts via `req.params.access_token`. This was implemented to explicitly connect user sessions to endpoints without relying on global Axios config setup or handling cookie domains across frontends hosted on different ports (e.g., ports 3000 and 3001).
*   **Implications (Security Risks)**: This is a major security risk for production. URL parameters are logged in server logs, browser history, and reverse proxies (like Nginx). If an attacker intercepts logs, they can hijack the session.
*   **Correction in Production**: For production, the best practice is to store the JWT in a secure, `HttpOnly`, `SameSite=Strict` cookie, which prevents Cross-Site Scripting (XSS) access to the token, and use a CSRF token to prevent Cross-Site Request Forgery (CSRF).

### Q3: What happens if two clients try to book the same room for the same dates simultaneously? How would you handle this race condition?
**Answer**:
*   **Current State**: In the current implementation, if two users request the same room concurrently, both requests will send a PATCH request to `$push` the selected dates into `unavailableDates`. This would result in double-booking the room, as both updates succeed independently.
*   **Solution**: To solve this race condition, we should change the MongoDB query to use **optimistic locking** or check availability atomically within the update query. 
    Instead of unconditionally pushing dates, we should query the database to ensure *none* of the requested dates are in the current array, and update it in a single atomic transaction:
    ```javascript
    const result = await Room.updateOne(
        { 
            "roomNumbers._id": roomId, 
            "roomNumbers.unavailableDates": { $nin: requestedDates } // Verify dates aren't already booked
        },
        { 
            $push: { "roomNumbers.$.unavailableDates": requestedDates } 
        }
    );
    if (result.matchedCount === 0) {
        throw new Error("Room is already booked for the selected dates.");
    }
    ```

### Q4: Why did you upload images directly to Cloudinary from the React client instead of routing them through the Node.js backend?
**Answer**:
*   **Performance & Scale**: Uploading large binary files (like high-res photos) to an Express backend consumes significant CPU cycles and memory buffer space, blockading Node's single-threaded event loop. By using Cloudinary's direct upload endpoint, the client sends binary payloads straight to the Cloudinary CDN. The Express server only handles lightweight metadata strings (URLs), which makes it highly scalable.
*   **Security Trade-off**: The client-side code includes the upload preset name directly in the frontend script. While it is an "unsigned upload" preset, it exposes the preset to anyone inspecting the frontend. In production, we should use **Signed Uploads** where the client requests a secure signature from the backend before uploading, keeping credentials safe.

---

## 📈 Future Scalability & Architecture Improvements

If asked how to transition this codebase to a high-traffic production application, discuss these steps:

1.  **Distributed Caching (Redis)**: 
    *   *Problem*: Reading all hotel records and aggregating counts on every search query will put a heavy load on MongoDB as database size grows.
    *   *Solution*: Store popular city counts and active hotel details in a Redis cache. Invalidate/refresh the cache when hotels are updated or deleted by admins.
2.  **Relational Database Transition**:
    *   *Problem*: Hotel booking is transactional. MongoDB does not enforce strict relational constraints by default, and handling transactions across multiple collections requires manual code logic.
    *   *Solution*: Migrate the transaction and inventory layers to SQL (e.g., PostgreSQL). Set up a strict relational structure with tables for `Users`, `Hotels`, `Rooms`, and a `Bookings` table with unique constraint checks to prevent double bookings.
3.  **Secure Cookie Session Store**:
    *   *Solution*: Remove `access_token` from URL parameters. Configure Express to set a signed, secure, HTTP-Only cookie during authentication, preventing frontend JavaScript (XSS) from reading the token.
