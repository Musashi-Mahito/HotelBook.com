# 🗺️ MERN Hotel Booking System - Complete Learning Path

Welcome to the **MERN Hotel Booking System Learning Path**! This guide is designed to take you from a high-level view of the application down to the deepest, most complex implementation details. 

Whether you are a student, a junior developer, or an experienced engineer looking to understand this codebase quickly, this document will serve as your architectural map, technical guide, and step-by-step masterclass.

---

## 📌 Table of Contents
1. [🌟 Project Overview & Core Capabilities](#-project-overview--core-capabilities)
2. [🏗️ High-Level System Architecture](#%EF%B8%8F-high-level-system-architecture)
3. [💾 Database Schema & Collection Design](#-database-schema--collection-design)
4. [⚡ Backend Core Logic (Express & Node.js)](#-backend-core-logic-express--node.js)
   - [Custom Parameter-Based Token Verification Flow](#custom-parameter-based-token-verification-flow)
   - [Availability and Aggregation Calculations](#availability-and-aggregation-calculations)
5. [🎨 Frontend Clients (React.js)](#-frontend-clients-react.js)
   - [State Management (Context API & useReducer)](#state-management-context-api--usereducer)
   - [Client Portal & Availability Logic](#client-portal--availability-logic)
   - [Admin Portal & Cloudinary Multi-Image Uploads](#admin-portal--cloudinary-multi-image-uploads)
6. [🚀 Quick-Start Setup & Verification](#-quick-start-setup--verification)
7. [🧠 Extended Learning Exercises](#-extended-learning-exercises)

---

## 🌟 Project Overview & Core Capabilities

The **Hotel Booking System** is a full-stack, production-grade application engineered using the MERN stack (MongoDB, Express, React, Node.js). 

It divides roles clearly between two user types:
- **Clients (End Users)**: Browse available hotels, search dynamically by city and date ranges, see real-time room availability, and reserve rooms.
- **Administrators**: Control inventory (hotels and rooms), delete users, upload photos to Cloudinary, and monitor business metrics via an analytical dashboard.

### Key Learning Objectives
By studying this codebase, you will master:
1. **Relational Subdocument Modeling** in a NoSQL MongoDB environment (handling room availability dates).
2. **Custom URL-Based JWT Routing Auth Middleware** instead of traditional header/cookie models.
3. **Double-State Synchronization** in React using Context API and `useReducer` for authentications and search queries.
4. **Third-party integrations** for binary media storage (direct Cloudinary REST uploads via `FormData`).

---

## 🏗️ High-Level System Architecture

The project is structured into three main directories, decoupling the server-side API from the two browser interfaces:

```mermaid
graph TD
    subgraph Client App (Port 3000)
        A[Client Webpage] -->|axios| B(API Calls)
    end

    subgraph Admin App (Port 3001)
        C[Admin Dashboard] -->|axios| D(API Calls)
    end

    subgraph Express Backend (Port 8080)
        E[API Router] -->|Controllers| F[Service Layer]
        F -->|Mongoose| G[(MongoDB Database)]
    end

    B -->|REST API| E
    D -->|REST API| E
    C -->|Direct REST Upload| H[Cloudinary API]
    H -->|Returns URLs| C
```

### Folder Structure Overview
* **`/server`**: Node.js & Express REST API using standard MVC pattern.
  * `/models`: Mongoose Schemas definitions.
  * `/controllers`: Route handler functions containing database queries.
  * `/routes`: Route mapping and middleware injection.
  * `/utils`: Error handling, database connection, and auth middleware.
* **`/client`**: React web application containing search tools, results lists, and booking workflows.
* **`/admin`**: React web application featuring stats dashboards, inventory crud, and image uploads.

---

## 💾 Database Schema & Collection Design

The system represents entities using three interconnected Mongoose collections: **User**, **Hotel**, and **Room**.

### 1. User Schema (`/server/models/user.js`)
* **Collection Name**: `UserCollection`
* **Purpose**: Stores profiles, handles credentials, and flags administrators.
* **Schema fields**:
  * `username` & `email`: Unique strings for credentials.
  * `password`: Encrypted hash.
  * `profilePicture`, `name`, `phone`: Optional profile fields.
  * `isAdmin`: Boolean flag controls whether the user is granted system-wide admin privileges.

### 2. Hotel Schema (`/server/models/hotel.js`)
* **Collection Name**: `hotelCollection`
* **Purpose**: Stores basic hotel details and references to associated rooms.
* **Schema fields**:
  * `name`, `type`, `city`, `address`, `distance`: Basic metadata.
  * `photos`: Array of image URL strings uploaded by admins.
  * `rooms`: **Array of Strings** containing the Room document ObjectIds. (Uniquely modeled without explicit `ref` types to simplify array lookups).
  * `cheapestPrice`, `rating`, `featured`: Search ranking indexes.

### 3. Room Schema (`/server/models/room.js`)
* **Collection Name**: `roomCollection`
* **Purpose**: Tracks inventory of specific room configurations and their reservation calendars.
* **Schema fields**:
  * `title`, `price`, `maxPeople`, `description`: Metadata defining configuration tier (e.g. "Deluxe Suite").
  * `roomNumbers`: **Array of Subdocuments**.
    ```javascript
    roomNumbers: [{ number: Number, unavailableDates: { type: [Date] } }]
    ```
    > [!IMPORTANT]
    > **Architecture Highlight**: Instead of creating a separate "Booking" table, dates are stored directly inside the physical room subdocument as an array of `unavailableDates`. This prevents double-booking at the document level.

---

## ⚡ Backend Core Logic (Express & Node.js)

### Custom Parameter-Based Token Verification Flow

Most MERN applications read JWT tokens from request headers (Authorization Bearer) or Cookies. This application uses a **custom URL parameter pattern** that explicitly secures endpoints. 

Let's look at `/server/utils/verification.js` to see how it works:

```javascript
export const verifyToken = (req, res, next) => {
    // Reads access token directly from the URL parameter instead of headers!
    const token = req.params.access_token;

    if (!token)
        return res.status(401).json({ error: "Unauthorized" });

    try {
        const decodedToken = jwt.verify(token, process.env.JWT_SECRET_KEY);
        req.user = decodedToken; // Inject decoded payload (id, isAdmin) into the request
        next();
    } catch (error) {
        next(createError(403, "Token is not valid"));
    }
}
```

This is applied to administrative routes in `/server/routes/hotels.js`:
```javascript
// Route contains /:access_token to extract token
router.post('/:access_token', verifyAdmin, createHotel);
```

#### Verification Middleware Hierarchy
- **`verifyToken`**: Validates the token string against the JWT Secret.
- **`verifyUser`**: Validates token, then ensures the logged-in user's ID matches the ID parameter in the request (`req.params.id`), or checks if they are an administrator.
- **`verifyAdmin`**: Validates token, then ensures `req.user.isAdmin === true`.

---

### Availability and Aggregation Calculations

#### 1. Checking Room Availability
Clients search for dates by passing a date range. The backend does not need a complex search database query because Mongoose aggregation does this cleanly. 

When updating availability during booking, `/server/controllers/room.js` uses a positional operator (`$`) to push the booked dates directly into the nested array:

```javascript
export const updateRoomAvailability = async (req, res, next) => {
    try {
        await Room.updateOne(
            { "roomNumbers._id": req.params.roomId }, // Matches specific subdocument ID
            {
                $push: {
                    "roomNumbers.$.unavailableDates": req.body.dates // Positional $ operator pushes dates array
                },
            }
        );
        res.status(200).json("Room status has been updated.");
    } catch (err) {
        next(err);
    }
};
```

#### 2. Advanced MongoDB Aggregation Pipelines
The Dashboard relies on dynamic calculations. Look at how `/server/controllers/room.js` aggregates future booking counts:

```javascript
export const getBookingCount = async (req, res, next) => {
    const currentDate = new Date();
    try {
        const count = await Room.aggregate([
            { $unwind: '$roomNumbers' }, // Splits roomNumbers array into multiple documents
            { $unwind: '$roomNumbers.unavailableDates' }, // Splits unavailableDates array into multiple documents
            {
                $match: {
                    'roomNumbers.unavailableDates': { $gte: currentDate }, // Filters only future dates
                },
            },
            {
                $count: 'unavailableDatesCount', // Counts documents
            },
        ]);
        const unavailableDatesCount = count[0]?.unavailableDatesCount || 0;
        res.json({ count: unavailableDatesCount });
    } catch (error) {
        next(error);
    }
}
```

---

## 🎨 Frontend Clients (React.js)

### State Management (Context API & useReducer)

Both client and admin web portals implement custom contexts to avoid prop-drilling:
1. **`AuthContext`** (`/client/src/Context/authContext.js`): Tracks `user` state, `loading`, and `error` parameters. Synchronizes credentials to `localStorage` automatically upon change so users stay logged in when they refresh.
2. **`SearchContext`** (`/client/src/Context/searchContext.js`): Global state representing the user's booking configurations:
   - `destination` (City search term)
   - `type` (Hotel type filter)
   - `dates` (Array of selected start/end dates from React-Date-Range)
   - `options` (Counters for Adults, Children, and Rooms)

---

### Client Portal & Availability Logic

The client's central search algorithm checks room availability entirely on the client-side for immediate responsiveness.

Let's look at `/client/src/components/Reserve/reserve.js`:

```javascript
// Calculates all day timestamps between the selected start and end dates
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
}

const allDates = getDatesInRange(requestedDates[0]?.startDate, requestedDates[0]?.endDate);

// Checks if any of the unavailable dates in MongoDB conflict with the requested range
const isAvailable = (roomNumber) => {
    const isFound = roomNumber?.unavailableDates?.some((date) =>
        allDates.includes(new Date(date).getTime())
    ) || false;

    return !isFound; // Returns true if no overlap is detected
};
```

When rendering checkboxes, `isAvailable(roomNumber)` is evaluated to disable booked rooms:
```jsx
<input
    type="checkbox"
    value={roomNumber?._id}
    onChange={handleSelect}
    disabled={!isAvailable(roomNumber)} // Disable check if overlapping date exists
/>
```

---

### Admin Portal & Cloudinary Multi-Image Uploads

The admin portal contains code demonstrating direct integration with Cloudinary. Instead of routing large binary files through the Node.js server, the admin portal uploads media directly using Cloudinary's REST API.

Let's analyze `/admin/src/pages/CreateHotel/createHotel.js`:

```javascript
const handleUpload = async (e) => {
    e.preventDefault();
    setCreating(true);
    try {
        const list = await Promise.all(
            Object.values(files).map(async (file) => {
                const data = new FormData();
                data.append("file", file);
                data.append("upload_preset", "HotelBook.com"); // Set up preset in Cloudinary Dashboard
                data.append("cloud_name", "dox9ptswj");
                
                const uploadRes = await axios.post(
                    "https://api.cloudinary.com/v1_1/dox9ptswj/image/upload",
                    data
                );

                const { url } = uploadRes.data;
                return url; // Gather the secure image URL string
            })
        );

        const newhotel = {
            ...formData,
            photos: list, // Inject array of URLs to our form payload
        };

        // Post clean metadata containing image URLs to the backend
        await axios.post(`${baseURL}/hotel/${localStorage.getItem('access_token')}`, newhotel);
        navigate('/hotels');
    } catch (err) {
        console.log(err);
    }
};
```

---

## 🚀 Quick-Start Setup & Verification

Follow these steps to launch the entire full-stack ecosystem:

### 1. Database & Config Setup
- Ensure **MongoDB** is running locally or obtain an active MongoDB Atlas cluster URI.
- Create a `.env` file inside the `/server` folder:
  ```env
  PORT=8080
  MONGO_URI=your_mongodb_connection_string
  JWT_SECRET_KEY=any_alphanumeric_secret_phrase
  ```

### 2. Startup Server API
```bash
cd server
npm install
npm start   # Runs using nodemon on port 8080
```

### 3. Startup Clients Portal
```bash
cd client
npm install
npm start   # Launches client application on port 3000
```

### 4. Startup Admin Dashboard
```bash
cd admin
npm install
npm start   # Launches admin panel on port 3001
```

---

## 🧠 Extended Learning Exercises

Ready to take your learning further? Here are some recommended development exercises to build upon this repository:

### 🥉 Bronze Level
- **Add Search Filters**: Modify the client search page to allow filtering results by rating (1-5 stars) or a sliding scale for maximum price.
- **Implement Logout Actions**: Add a standard logout button on the user navbar that dispatches `"LOGOUT"` to clear `localStorage` credentials.

### 🥈 Silver Level
- **Dynamic Bookings Cancellation**: Create a route on the server and button in the client allowing users to view their active bookings under their profile and cancel them (deleting matching dates from room document arrays).
- **Secure File Storage**: Modify the Cloudinary credentials to use environment variables rather than hardcoding credentials inside React scripts.

### 🥇 Gold Level
- **Stripe Payments Integration**: Capture checkout security deposits using Stripe. Integrate Stripe Elements into `/client/src/components/Reserve/reserve.js` so that `axios.patch` for room reservation is only triggered upon successful checkout confirmation.
- **Secure JWT Storage**: Refactor the custom Parameter token verification flow to traditional HttpOnly cookies to understand the difference between standard session storage and client-side URL passing.

---

*Happy learning and coding! 🚀*
