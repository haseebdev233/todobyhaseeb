Todo App

A modern and responsive Todo Application built with React.js and Tailwind CSS.
This app helps users to manage daily tasks effectively with features like adding, deleting, and marking tasks as complete.

Features

➕ Add new tasks easily

✅ Mark tasks as completed

❌ Delete tasks

📱 Fully responsive UI (mobile, tablet, desktop)

🎨 Styled with Tailwind CSS and includes smooth transitions/animations

Technologies Used

React.js – Component-based UI

Tailwind CSS – Utility-first styling framework

JavaScript (ES6+)

HTML5 & CSS3

Installation & Usage

Clone the repository

git clone https://github.com/haseebdev233/todo-app.git


Navigate into the project folder

cd todo-app


Install dependencies

npm install


Start the development server

npm run dev

How It Works

Open the app in your browser.

Type your task in the input field and click Add.

You can check off completed tasks or delete them.

All changes update instantly with smooth animations.

Folder Structure
todo-app/
│── public/
│── src/
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── Footer.jsx
│   │   └── TodoList.jsx
│   ├── App.js
│   ├── index.css  # Tailwind CSS imports
│   └── main.jsx
│── tailwind.config.js
│── postcss.config.js
│── package.json
│── README.md

Tailwind CSS Setup

In case you need to configure Tailwind:

Install Tailwind CSS

npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p


Add paths in tailwind.config.js:

content: ["./index.html", "./src/**/*.{js,jsx,ts,tsx}"],


Import Tailwind in src/index.css:

@tailwind base;
@tailwind components;
@tailwind utilities;

Author

Haseeb Dev
Full Stack Developer

GitHub: https://github.com/haseebdev233

LinkedIn: www.linkedin.com/in/haseeb-dev-137671381
