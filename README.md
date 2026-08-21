# 🚀 CodeRefine

### AI-Powered Code Review and Optimization Platform

CodeRefine is an AI-powered web application that helps developers **review, analyze, improve, and optimize source code** using Large Language Models.

The platform allows users to submit code, select the programming language and review focus areas, and receive AI-generated feedback along with optimized code. It also provides authentication, review history, analytics, and PDF export capabilities.

---

## 📌 Project Overview

Writing clean, efficient, secure, and maintainable code can be challenging, especially when developers have to manually identify bugs, code smells, performance issues, and optimization opportunities.

**CodeRefine** addresses this problem by providing an AI-assisted platform that automatically analyzes source code and provides useful suggestions.

### The platform can help identify:

* 🐛 Potential bugs and errors
* ⚡ Performance issues
* 🔐 Security concerns
* 🧹 Code quality problems
* 📖 Readability issues
* ♻️ Code duplication
* 🚀 Optimization opportunities

The user can then view the AI feedback and optimized version of the submitted code.

---

## ✨ Key Features

### 🤖 AI Code Review

Submit source code and receive AI-generated feedback covering areas such as:

* Code quality
* Bugs
* Performance
* Security
* Readability
* Best practices

### 🔧 AI Code Optimization

CodeRefine can generate an improved version of the submitted code while maintaining its intended functionality.

### 🌐 Multi-Language Support

The platform is designed to support code written in multiple programming languages.

### 🔐 JWT Authentication

Users can securely register and log in using JWT-based authentication.

### 📜 Review History

Previous code reviews can be stored and accessed through the History section.

### 📊 Charts & Analytics

The application provides analytics to help users understand their code-review activity and results.

### 📄 PDF Export

AI review results can be exported as PDF documents for documentation or sharing.

---

## 🛠️ Tech Stack

### Frontend

* React
* Vite
* Tailwind CSS
* JavaScript

### Backend

* FastAPI
* Python
* SQLAlchemy

### Database

* PostgreSQL
* Neon

### AI

* Groq API
* Llama 3.3 70B

### Authentication

* JWT Authentication

---

## 🏗️ System Architecture

```text
                    ┌─────────────────────┐
                    │       User          │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   React Frontend    │
                    │  Vite + Tailwind    │
                    └──────────┬──────────┘
                               │
                         API Requests
                               │
                               ▼
                    ┌─────────────────────┐
                    │   FastAPI Backend   │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
       ┌────────────┐   ┌────────────┐   ┌────────────┐
       │ PostgreSQL │   │   Groq AI  │   │    JWT     │
       │   / Neon   │   │ Llama 3.3  │   │   Auth     │
       └────────────┘   │    70B     │   └────────────┘
                        └────────────┘
```

---

## 🔄 How CodeRefine Works

```text
1. User registers / logs in
             ↓
2. User selects programming language
             ↓
3. User pastes source code
             ↓
4. User selects review focus areas
             ↓
5. Code is sent to the backend
             ↓
6. Backend sends the request to the AI model
             ↓
7. AI analyzes the submitted code
             ↓
8. AI generates review feedback
             ↓
9. AI generates optimized code
             ↓
10. Results are displayed to the user
             ↓
11. Review can be saved to history
             ↓
12. Results can be exported as PDF
```

---

## 📂 Project Structure

```text
CodeRefine
│
├── backend
│   ├── api
│   ├── core
│   ├── db
│   ├── models
│   ├── schemas
│   ├── services
│   └── main.py
│
├── frontend
│   ├── components
│   ├── pages
│   ├── services
│   └── App.jsx
│
├── images
│   └── dashboard.png
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/nikhilveerthatikonda/CodeRefine.git
```

```bash
cd CodeRefine
```

---

## 🔹 Backend Setup

Navigate to the backend directory:

```bash
cd CodeRefine-main/backend
```

Create and activate a virtual environment:

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables in a `.env` file.

Example:

```env
DATABASE_URL=your_postgresql_database_url
GROQ_API_KEY=your_groq_api_key
SECRET_KEY=your_secret_key
```

Start the FastAPI server:

```bash
uvicorn app.main:app --reload
```

The backend will be available at:

```text
http://127.0.0.1:8000
```

---

## 🔹 Frontend Setup

Open another terminal and navigate to the frontend:

```bash
cd CodeRefine-main/frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend will then be available at the URL displayed by Vite in the terminal.

---

## 🔑 API Features

The backend provides functionality for:

* User registration
* JWT-based login
* User profile
* AI code review
* AI code rewriting/optimization
* Review history
* Charts and analytics
* PDF export

---

## 🖥️ Application Flow

### Login / Registration

Users can create an account and securely access the CodeRefine platform.

### Code Review

The user selects a programming language, pastes the code, and chooses the areas they want the AI to analyze.

### AI Feedback

The AI analyzes the submitted code and provides detailed suggestions.

### Optimized Code

The platform generates an improved version of the submitted code.

### History

Previous reviews can be accessed later from the History section.

### Analytics

Users can view charts and statistics related to their code-review activity.

---

## 🎯 Objectives

The main objectives of CodeRefine are:

1. Automate repetitive code-review tasks.
2. Help developers identify potential problems in their code.
3. Improve code quality and readability.
4. Suggest performance optimizations.
5. Provide AI-assisted code rewriting.
6. Maintain a history of previous reviews.
7. Provide an easy-to-use developer interface.

---

## 🔮 Future Enhancements

Possible future improvements include:

* 🐳 Docker support
* 🔄 CI/CD pipeline integration
* 💻 VS Code extension
* 🐙 GitHub repository integration
* 💬 AI coding assistant/chatbot
* 👥 Team collaboration
* 🔍 Advanced static code analysis
* 📈 More detailed developer analytics
* 🔔 Notifications for code-review results

---

## 🔒 Security

CodeRefine uses JWT-based authentication to protect user accounts and API access.

API keys and other sensitive configuration values should be stored in environment variables and **must not be committed to GitHub**.

Make sure `.env` files are included in `.gitignore`.

---

## 📸 Project Preview

Add screenshots of your application inside the `images` folder and display them here.

```markdown
![CodeRefine Dashboard](images/dashboard.png)
```

---

## 🚀 Why CodeRefine?

CodeRefine combines **Artificial Intelligence + Software Development** to make code review and optimization faster and easier.

Instead of manually analyzing every part of a program, developers can use CodeRefine to get AI-assisted feedback and optimization suggestions through a simple web interface.

---

## 👨‍💻 Author

**Nikhil Veer Thatikonda**

GitHub: [nikhilveerthatikonda](https://github.com/nikhilveerthatikonda)

---

## 📄 License

This project is intended for educational and development purposes.
