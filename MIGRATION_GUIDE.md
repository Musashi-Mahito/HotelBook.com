# 📋 Project Ownership Migration & Configuration Guide

Welcome, **Prathmesh**! This guide outlines the exact, step-by-step actions required to fully migrate the **Hotel Booking System** project from the original developer's accounts and identity to your own infrastructure.

Following these steps will ensure that all user data, hotel images, and Google authentication sessions are powered entirely by your own databases, Cloudinary buckets, and Firebase applications.

---

## 📌 Migration Roadmap Checklist
- [ ] [Step 1: Database & API Credentials (MongoDB & JWT)](#1-database--api-credentials-mongodb--jwt)
- [ ] [Step 2: Google Authentication (Firebase Console)](#2-google-authentication-firebase-console)
- [ ] [Step 3: Media Storage Configuration (Cloudinary)](#3-media-storage-configuration-cloudinary)
- [ ] [Step 4: Update Existing Database Records (Optional)](#4-update-existing-database-records-optional)
- [x] [Step 5: Codebase Identity Cleanup (Completed)](#5-codebase-identity-cleanup-completed)

---

## 1. Database & API Credentials (MongoDB & JWT)

Currently, the server connects to a MongoDB database and signs user sessions with a JWT key using values defined in your environment file.

### 🛠️ Actions Needed:
1. Open the `/server` folder in your terminal or editor.
2. Create a new file named `.env` (if it does not exist already).
3. Populate it with your unique credentials:

```env
PORT=8080
MONGO_URI=your_new_mongodb_connection_string
JWT_SECRET_KEY=your_secure_custom_jwt_secret
```

> [!TIP]
> - **MongoDB**: You can get a free database cluster instantly at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register).
> - **JWT Secret Key**: Choose a strong random string (e.g. `4f0a9b8c2d1e7f3...`) to encrypt user cookies and sign JWT credentials safely.

---

## 2. Google Authentication (Firebase Console)

The client webpage and admin dashboard use Firebase Authentication to implement Google Single Sign-On (SSO). The codebase currently points to the previous author's Firebase project (`hotelbook-b6654`).

### 🛠️ Actions Needed:
1. Go to the [Firebase Console](https://console.firebase.google.com/) and click **Add Project**.
2. Name your project (e.g., `hotelbook-prathmesh`) and complete setup.
3. In the Firebase Sidebar, navigate to **Build > Authentication** and click **Get Started**.
4. Select the **Sign-in method** tab, click **Google**, enable it, specify your support email, and click **Save**.
5. Go back to your Firebase Project Settings (Gear icon in the top-left) and under **Your Apps**, click the `</>` (Web App) icon. Name it, and copy the new `firebaseConfig` object.
6. Replace the configuration in both files below:

#### 📍 Files to Modify:
* **Client App**: [`/client/src/components/GoogleAuth/googleAuth.js`](file:///Users/prathmesh/Desktop/Projects/HotelBook.com/client/src/components/GoogleAuth/googleAuth.js) (Lines 4–12)
* **Admin App**: [`/admin/src/components/GoogleAuth/googleAuth.js`](file:///Users/prathmesh/Desktop/Projects/HotelBook.com/admin/src/components/GoogleAuth/googleAuth.js) (Lines 4–12)

```javascript
// Replace this block in both files with your copied config:
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "YOUR_SENDER_ID",
    appId: "YOUR_APP_ID",
    measurementId: "YOUR_MEASUREMENT_ID"
};
```

---

## 3. Media Storage Configuration (Cloudinary)

When creating hotels, uploading room photos, or changing profile avatars, files are uploaded directly from the browser to Cloudinary's REST API. They are currently sent to the original author's cloud name (`dox9ptswj`).

### 🛠️ Actions Needed:
1. Sign up for a free account at [Cloudinary](https://cloudinary.com/).
2. On your Cloudinary Dashboard page, locate and copy your unique **Cloud Name**.
3. Go to **Settings (Gear Icon)** in the bottom-left corner of the sidebar, select the **Upload** tab, and scroll down to **Upload presets**.
4. Click **Add upload preset**:
   - **Upload preset name**: Enter exactly `HotelBook.com`.
   - **Signing Mode**: Change this from *Signed* to **Unsigned** (⚠️ *Crucial for direct client-side uploads*).
   - Click **Save**.
5. Update your Cloud Name in the following 3 files:

#### 📍 Files & Code Snippets to Modify:

##### A. Client Profile Uploads
* File: [`/client/src/pages/User/user.js`](file:///Users/prathmesh/Desktop/Projects/HotelBook.com/client/src/pages/User/user.js) (Lines 35 & 37)
```javascript
data.append("cloud_name", "YOUR_NEW_CLOUD_NAME");
// And the URL:
"https://api.cloudinary.com/v1_1/YOUR_NEW_CLOUD_NAME/image/upload"
```

##### B. Admin Profile Uploads
* File: [`/admin/src/pages/AdminProfile/adminProfile.js`](file:///Users/prathmesh/Desktop/Projects/HotelBook.com/admin/src/pages/AdminProfile/adminProfile.js) (Lines 40 & 42)
```javascript
data.append("cloud_name", "YOUR_NEW_CLOUD_NAME");
// And the URL:
"https://api.cloudinary.com/v1_1/YOUR_NEW_CLOUD_NAME/image/upload"
```

##### C. Admin Hotel Creation Uploads
* File: [`/admin/src/pages/CreateHotel/createHotel.js`](file:///Users/prathmesh/Desktop/Projects/HotelBook.com/admin/src/pages/CreateHotel/createHotel.js) (Lines 73 & 75)
```javascript
data.append("cloud_name", "YOUR_NEW_CLOUD_NAME");
// And the URL:
"https://api.cloudinary.com/v1_1/YOUR_NEW_CLOUD_NAME/image/upload"
```

---

## 4. Update Existing Database Records (Optional)

Any existing hotels or users currently stored in MongoDB might have image URLs pointing to the previous author's Cloudinary storage. 

If you want to keep using the identical stock images but store them inside your new Cloudinary account:
1. Visit the website and download the pictures you wish to preserve.
2. Upload them directly inside your **Cloudinary Media Library** console dashboard.
3. Copy their new secure URLs.
4. Open your MongoDB GUI client (like [MongoDB Compass](https://www.mongodb.com/products/tools/compass)), connect to your database, and edit the `photos` fields inside the `hotelCollection` documents with your new URLs.

---

## 5. Codebase Identity Cleanup (Completed)

To simplify the process, the general codebase copyright references have already been updated to point to your developer identity:

- [x] **Client Footer**: Updated copyright owner name from `Priyansh Sahu` to `Prathmesh` inside the React footer component.
- [x] **MIT License**: Updated copyright year range and main holder name from `2023 thepriyansh01` to `2023 - 2026 Prathmesh (Musashi-Mahito)`.
- [x] **Project Repository Link**: Updated clone command inside the central `README.md` to reference your GitHub username `Musashi-Mahito`.

---

*Now the project is completely set up under your own control! Happy Coding! 🚀*
