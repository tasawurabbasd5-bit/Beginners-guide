# Beginners-guide
Guide for Beginners 
Beginner Guide: Publish Your First Website on GitHub

🧩 What You’ll Create

A simple webpage that says hello and greets the user with their name.

Example output 👇

> 👋 Hello, Sherry! Welcome to my first GitHub website!




---

🪜 Step 1: Create a New GitHub Repository

1. Go to https://github.com/new


2. Fill in:

Repository name: my-first-website

Description: “My first website hosted on GitHub Pages.”

Choose Public

✅ Tick Add a README file



3. Click Create Repository




---

🖥️ Step 2: Clone It to Your Computer

Open your terminal (or Git Bash):

git clone https://github.com/your-username/my-first-website.git
cd my-first-website


---

💻 Step 3: Add Your Web Files

Inside your repo folder, create three files:

index.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First GitHub Website</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <h1>👋 Welcome to My First Website</h1>
    <input type="text" id="nameInput" placeholder="Enter your name">
    <button onclick="greet()">Say Hello</button>
    <p id="greeting"></p>
  </div>
  <script src="script.js"></script>
</body>
</html>


---

style.css

body {
  font-family: 'Arial', sans-serif;
  background: linear-gradient(to right, #74ebd5, #ACB6E5);
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  margin: 0;
}

.container {
  background: white;
  padding: 30px;
  border-radius: 20px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
  text-align: center;
  width: 300px;
}

input {
  padding: 8px;
  width: 80%;
  border: 1px solid #ccc;
  border-radius: 8px;
  margin-bottom: 10px;
}

button {
  padding: 8px 12px;
  border: none;
  background-color: #007bff;
  color: white;
  border-radius: 8px;
  cursor: pointer;
}

button:hover {
  background-color: #0056b3;
}


---

script.js

function greet() {
  const name = document.getElementById("nameInput").value.trim();
  const greeting = document.getElementById("greeting");
  
  if (name) {
    greeting.textContent = `Hello, ${name}! Welcome to my first GitHub website 🎉`;
  } else {
    greeting.textContent = "Please enter your name!";
  }
}


---

🚀 Step 4: Commit and Push to GitHub

In your terminal:

git add .
git commit -m "Add HTML, CSS, and JS files"
git push origin main


---

🌍 Step 5: Publish with GitHub Pages

1. Go to your repository on GitHub.


2. Click Settings → scroll down to Pages.


3. Under Source, choose:

Branch: main

Folder: / (root)



4. Click Save



Wait 1–2 minutes ⏳
GitHub will give you a link like:

https://your-username.github.io/my-first-website/

🎉 That’s your live website!


---

📁 Final Folder Structure

my-first-website/
│
├── index.html
├── style.css
├── script.js
└── README.md


---

🧠 Optional Enhancements

You can later add:

🌈 Animated background or icons

🖼️ Profile photo

📝 About section

📬 Contact form
