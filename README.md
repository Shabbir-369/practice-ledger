# 📊 Practice Ledger

A production-grade, mobile-first web application designed to log, track, and visualize daily practice sessions across various skills. 

Built with a scalable architecture, Practice Ledger allows users to dynamically add new learning categories (trackers) and sub-skills via a simple configuration object, requiring zero structural code changes. The application leverages Firebase Realtime Database for instant cross-device synchronization and anonymous authentication for frictionless security.

---

## ✨ Key Features

*   **Config-Driven Scalability:** The entire UI renders dynamically from centralized JavaScript objects. Seamlessly scale from a single tracker to dozens.
*   **Real-time Persistence:** Powered by Firebase Realtime Database to instantly sync data and state across all devices.
*   **Frictionless Security:** Implements Firebase Anonymous Authentication. No passwords required, keeping user sessions secure and partitioned.
*   **Advanced Data Visualization:** 
    *   Dynamic SVG Sparklines for visualizing the last 10 session scores.
    *   Custom SVG tally marks grouped by 5s for quick session counts.
*   **Premium UI/UX:** Features a bold, unique aesthetic with staggered motion animations, responsive card grids, and a cohesive CSS-variable-driven color palette.
*   **Mobile-First Design:** Fully fluid layout adapting perfectly from 320px mobile screens to large desktop monitors, featuring adaptable touch targets and navigation.

---

## 🛠️ Tech Stack

*   **Frontend:** HTML5, Vanilla JavaScript (ES6+), Custom CSS3 (CSS Grid, Flexbox, CSS Variables)
*   **Backend/Database:** Firebase Realtime Database (CDN integration)
*   **Authentication:** Firebase Anonymous Auth
*   **Hosting Compatibility:** Vercel, GitHub Pages, Netlify, or any static host.

---

## 🚀 Setup & Installation

To run this project locally or host it yourself, you need to connect it to your own Firebase project.

### 1. Firebase Configuration
1. Navigate to the [Firebase Console](https://console.firebase.google.com/) and create a new project.
2. Go to **Build > Authentication**, click "Get Started", and enable **Anonymous** sign-in.
3. Go to **Build > Realtime Database**, click "Create Database", and start in **Test Mode** (or apply the secure rules below).

### 2. Database Security Rules
To secure your database so only authenticated users can read/write their own data, go to the "Rules" tab in your Realtime Database and apply the following JSON:

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
3. Connect the Application
In Firebase, go to Project Overview > Project Settings (gear icon).

Scroll down to "Your apps", click the Web (</>) icon, and register the app.

Copy the firebaseConfig object provided.

Open index.html, locate the firebaseConfig placeholder in the <script> tag, and replace it with your credentials:

JavaScript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  databaseURL: "https://YOUR_PROJECT_ID-default-rtdb.firebaseio.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
📈 Extending the App (Adding New Trackers)  
The application is built to scale seamlessly. To add new subjects or categories, simply append them to the configuration arrays at the top of the <script> section in index.html.  

No HTML or CSS modifications are required. The app will automatically generate the new tabs, forms, filter buttons, and analytical cards.  

JavaScript
const TRACKERS = [
  { id: 'communication', name: 'Communication', icon: '🗣️' },
  // Example of adding a new tracker:
  { id: 'cs-core', name: 'CS Core', icon: '🧠' }, 
  { id: 'gate', name: 'GATE', icon: '📘' }        
];

const SKILLS = {
  communication: [
    { id: 'interview', name: 'Interview Prep' },
    { id: 'storytelling', name: 'Storytelling' },
    { id: 'explaining', name: 'Explaining Topics' },
    { id: 'english', name: 'English' }
  ],
  // Example of mapping skills to the new tracker:
  'cs-core': [                                    
    { id: 'dsa', name: 'Data Structures' },
    { id: 'oops', name: 'OOPs Concept' },
    { id: 'dbms', name: 'Database Management' }
  ]
};
🌐 Deployment
Because the application is fully self-contained within standard web files, it can be deployed in seconds.

Using Vercel (Recommended):

Create a free account on Vercel.

Drag and drop the project folder containing index.html into the Vercel dashboard, OR import the repository directly.

The application will be live globally.