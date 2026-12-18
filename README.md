# 🤖 AI Code Reviewer

An AI-powered Python Code Reviewer that analyzes source code, detects potential errors, evaluates code complexity, and provides intelligent code improvement suggestions.

## 🚀 Features

- **AI Code Review:** Analyzes Python code using Google Gemini API.
- **Syntax Checking:** Identifies Python syntax errors.
- **Static Code Analysis:** Detects potential code quality issues.
- **Complexity Analysis:** Evaluates time and space complexity using Radon.
- **Code Improvement Suggestions:** Provides recommendations to improve code quality and readability.
- **Interactive Interface:** User-friendly web interface built with Streamlit.

## 🛠️ Tech Stack

- Python
- Streamlit
- Google Gemini API
- Radon
- Static Code Analysis
- Git & GitHub

## 📁 Project Structure

```text
AI-Code-Reviewer/
│
├── app.py
├── reviewer.py
├── complexity.py
├── static_analysis.py
├── syntax_checker.py
├── utils.py
├── test.py
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/preetiswami1124/AI-Code-Reviewer.git
```

### 2. Navigate to Project Folder

```bash
cd AI-Code-Reviewer
```

### 3. Create Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure API Key

Create a `.env` file in the project directory and add your Google Gemini API key.

```env
GEMINI_API_KEY=your_api_key_here
```

Make sure the environment variable name matches the one used in your Python code.

### 7. Run the Application

```bash
streamlit run app.py
```

## 🔐 Security

- API keys are stored in environment variables.
- `.env` files are excluded using `.gitignore`.
- Sensitive credentials should never be uploaded to GitHub.

## 🎯 Project Objective

The main objective of this project is to simplify Python code analysis by combining AI-powered code review with static analysis and complexity evaluation, helping developers write cleaner, more efficient, and maintainable code.

## 👩‍💻 Author

**Preeti Swami**

GitHub: https://github.com/preetiswami1124