<img width="3188" height="1202" alt="frame (3)" src="https://github.com/user-attachments/assets/517ad8e9-ad22-457d-9538-a9e62d137cd7" />


# [PetGram] 🎯


## Basic Details
### Team Name: [Smart boys]


### Team Members
- Team Lead: [Muhammed Anfal vm] - [st. joseph's college devagiri]
- Member 2: [vyshnav p] - [st. joseph's college deavgiri]


### Project Description
[A social media platform for pets. it helps them to interact with each other]

### The Problem (that doesn't exist)
[the chat of pets each other]

### The Solution (that nobody asked for)
[our project can be act as a link between two distinct animals]

## Technical Details
### Technologies/Components Used
For Software:
- [html,css and javascript]
- [font awesome,bootstrap,AOS]
- [cloud,deepseek]

### Implementation
For Software:
# Installation
[🧩 Step 1: Install Required Tools
✅ What you need:
A Google account

VS Code or any code editor

Node.js installed (Download Node.js)

Firebase CLI (for deploying & initializing Firebase)

📦 Step 2: Install Firebase CLI
🔹 Open terminal / Git Bash and run:
bash
Copy
Edit
npm install -g firebase-tools
🔐 Step 3: Login to Firebase
bash
Copy
Edit
firebase login
It will open your browser — login with your Google account.

🏗️ Step 4: Create a Firebase Project
Go to https://console.firebase.google.com

Click "Add project"

Enter project name: PetGram

Disable Google Analytics (optional) → Click Create Project

📁 Step 5: Initialize Firebase in Your Project
Inside your project folder:
bash
Copy
Edit
firebase init
🔽 Choose the following options when prompted:

Hosting → Spacebar to select

Use existing project → select PetGram

Public directory → type public

Configure as SPA? → Yes

Overwrite index.html? → No (you already have your HTML)

Your folder should now have:

bash
Copy
Edit
/public
/firebase.json
/.firebaserc
Move your existing HTML, CSS, images, and JS files into the /public folder.

🌐 Step 6: Deploy the App to Web
bash
Copy
Edit
firebase deploy
You’ll get a public link like:

nginx
Copy
Edit
Hosting URL: https://petgram-app.web.app
🔑 Step 7: Add Firebase Auth (Login/Signup)
Go to Firebase Console > Authentication > Get Started

Enable Email/Password provider

Now integrate Firebase SDK into your HTML (register.html, login.html):

Add this in <head> or before </body>:
html
Copy
Edit
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-auth.js"></script>
<script>
  const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    appId: "YOUR_APP_ID"
  };
  firebase.initializeApp(firebaseConfig);
</script>
Then in script.js, add signup/login functions using firebase.auth().]

# Run
[🔧 Step 1: Setup Project Folder
Create a folder for your project (e.g. PetGram)

Inside it, create these files:

pgsql
Copy
Edit
PetGram/
├── public/
│   ├── index.html       ← your landing page
│   ├── login.html       ← login page
│   ├── register.html    ← signup page
│   ├── style.css        ← styles
│   ├── script.js        ← JS logic
│   └── pet_together.webp (or other images)
Place all your HTML/CSS/JS inside the public/ folder.

💡 Step 2: Install Node.js (if not already installed)
Download and install Node.js:
👉 https://nodejs.org

🌐 Step 3: Install Firebase CLI
In your terminal or Git Bash:

bash
Copy
Edit
npm install -g firebase-tools
🔐 Step 4: Login to Firebase
bash
Copy
Edit
firebase login
It opens the browser → log in with your Google account.

🏗️ Step 5: Initialize Firebase Project
In the root of your PetGram folder:

bash
Copy
Edit
firebase init
Choose:

Hosting → ✅

Use existing project → select your Firebase project

Public folder → public

Configure as SPA → Yes

Overwrite index.html? → No

✍️ Step 6: Add Firebase SDK to Your HTML
In all HTML files that need Firebase (e.g., login.html, register.html), add this before </body>:

html
Copy
Edit
<script type="module">
  // Import Firebase modules
  import { initializeApp } from "https://www.gstatic.com/firebasejs/9.23.0/firebase-app.js";
  import { getAuth } from "https://www.gstatic.com/firebasejs/9.23.0/firebase-auth.js";

  const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    appId: "YOUR_APP_ID"
  };

  const app = initializeApp(firebaseConfig);
  const auth = getAuth(app);
</script>
(Replace the keys with values from your Firebase project settings)

🧪 Step 7: Run Locally (Preview)
To preview locally:

bash
Copy
Edit
firebase emulators:start
Or use a simple live server:

bash
Copy
Edit
npx live-server public/
🌐 Step 8: Deploy to Web (Live Site)
To push your site live:

bash
Copy
Edit
firebase deploy
You’ll get:

arduino
Copy
Edit
✔ Hosting URL: https://petgram-name.web.app
✅ What Next?
✅ You can now visit your hosted PetGram site online

✅ You can add Firebase Authentication to allow signup/login

✅ Later: Add Firestore for pet profiles and chat]

### Project Documentation
For Software:

# Screenshots (Add at least 3)
![<img width="1829" height="947" alt="Screenshot 2025-08-02 073052" src="https://github.com/user-attachments/assets/42b5d985-a863-4db6-ba06-d674bb670dbb" />](Add screenshot 1 here with proper name)
*Add caption explaining what this shows*

![<img width="1829" height="947" alt="Screenshot 2025-08-02 073052" src="https://github.com/user-attachments/assets/5420ba94-0b04-4e99-ab7e-41f75002a42a" />
](Add screenshot 2 here with proper name)
*Add caption explaining what this shows*

![<img width="1866" height="1033" alt="Screenshot 2025-08-02 073438" src="https://github.com/user-attachments/assets/08d6aa10-f833-4ca8-8036-84becd36d4f3" />
](Add screenshot 3 here with proper name)
*Add caption explaining what this shows*


### Project Demo
# Video
[[Screen Recording 2025-08-02 081218.zip](https://github.com/user-attachments/files/21556314/Screen.Recording.2025-08-02.081218.zip)
]
*Explain what the video demonstrates*

# Additional Demos
[Add any extra demo materials/links]

## Team Contributions
- [Name 1]: [Specific contributions]
- [Name 2]: [Specific contributions]
- [Name 3]: [Specific contributions]

---
Made with ❤️ at TinkerHub Useless Projects 

![Static Badge](https://img.shields.io/badge/TinkerHub-24?color=%23000000&link=https%3A%2F%2Fwww.tinkerhub.org%2F)
![Static Badge](https://img.shields.io/badge/UselessProjects--25-25?link=https%3A%2F%2Fwww.tinkerhub.org%2Fevents%2FQ2Q1TQKX6Q%2FUseless%2520Projects)
