<img width="1920" height="1080" alt="Build a Full-Stack AI Web Solution with" src="https://github.com/user-attachments/assets/96e72214-ea6c-4a9d-9167-686d4af3b4ab" />

# Firebase Todo App (Workshop)

[Start Stepwik Codelab](https://stepwik.com/labs/build-a-full-stack-ai-web-solution-with-firebase-llzsjr)

A simple todo app built with **HTML, CSS, JavaScript**, **Vite**, and **Firebase**. No Cloud Functions — auth, data, and AI summary all run in the browser.

**What you get:**
- Email/password authentication (Firebase Auth)
- User-scoped todos (Cloud Firestore)
- AI summary of your list (Firebase AI Logic / Gemini)

---

## Prerequisites

- **Node.js** 18+ and **npm**
- A **Google account** (for Firebase Console)

---

## Setup (one-time)

### 1. Create a Firebase project

1. Open [Firebase Console](https://console.firebase.google.com/) → **Add project**
2. Name it (e.g. `todo-workshop`), disable Analytics if you like → **Create project**

### 2. Enable Authentication

1. **Build** → **Authentication** → **Get started**
2. **Sign-in method** → **Email/Password** → Enable → **Save**

### 3. Create Firestore database

1. **Build** → **Firestore Database** → **Create database**
2. Start in **test mode** (for the workshop)
3. Pick a region → **Enable**

### 4. Enable Firebase AI Logic (for Summarize)

1. **Build** → **Firebase AI Logic** → **Get started**
2. Finish the workflow and choose **Gemini Developer API**
3. The console creates and manages the API key — **do not put it in your app code**

[Full guide → Firebase AI Logic (Web)](https://firebase.google.com/docs/ai-logic/get-started?api=dev)

### 5. Register a web app and get config

1. **Project settings** (gear) → **Your apps** → **Web** (`</>`)
2. Register app (e.g. nickname `todo-web`) → copy the **firebaseConfig** object

### 6. Add config to the project

**`src/firebase.js`** — replace the placeholder with your config:

```js
export const firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "...",
};
```

**`.firebaserc`** — set your project ID:

```json
{
  "projects": {
    "default": "YOUR_PROJECT_ID"
  }
}
```

### 7. Firestore security rules

In **Firestore** → **Rules**, paste and **Publish**:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /todos/{todoId} {
      allow read, write: if request.auth != null && request.auth.uid == resource.data.uid;
      allow create: if request.auth != null && request.auth.uid == request.resource.data.uid;
    }
  }
}
```

(Or deploy from the repo: the project includes `firestore.rules`; run `firebase deploy --only firestore` after step 6.)

---

## Run locally

```bash
npm install
npm run dev
```

Open **http://localhost:5173**

- **Sign up** or **Sign in** with email/password  
- **Add** todos (they’re stored in Firestore; a loader shows while data is loading)  
- **Check/uncheck** or **Delete** items  
- **Summarize** to get an AI summary (Firebase AI Logic / Gemini)

Preview production build:

```bash
npm run build
npm run preview
```

---

## Deploy to Firebase Hosting

```bash
npm run build
firebase deploy --only hosting
```

App URL: **https://YOUR_PROJECT_ID.web.app**

---

## Project layout

```
├── index.html          # Entry page
├── src/
│   ├── main.js         # App + Firebase (Auth, Firestore, AI)
│   ├── firebase.js     # Your Firebase config
│   └── styles.css      # Styles
├── firebase.json       # Hosting (public: dist)
├── firestore.rules     # Firestore rules
├── .firebaserc         # Default project ID
├── package.json
└── vite.config.js
```

---

## Troubleshooting

| Issue | What to check |
|-------|----------------|
| **Sign in / Sign up does nothing** | Email/Password enabled in **Authentication**; correct config in `src/firebase.js` |
| **Todos don’t load** | Firestore created; security rules published; browser console for errors |
| **Summarize fails** | Firebase AI Logic enabled (step 4); [get started guide](https://firebase.google.com/docs/ai-logic/get-started?api=dev); browser console for details |
| **CORS / domain errors** | For production, add your domain under **Authentication** → **Settings** → **Authorized domains** |

---

## Tech stack

- **Vite** — dev server and build
- **Firebase JS SDK** — Auth, Firestore, AI Logic (`firebase/ai`) from npm
- No backend — no Cloud Functions; AI runs in the browser
