# AI Code Analysis Engine

A high-performance full-stack application that leverages Large Language Models to provide real-time code reviews, bug detection, and optimization suggestions. Built with the MERN stack and Google Generative AI (Gemini).

## 🚀 Overview
This tool serves as an automated peer-review system. It accepts raw code inputs across multiple programming languages, processes them through a secure Express gateway, and utilizes AI to return structured, actionable feedback including:
- **Efficiency Analysis:** Identifying O(n) improvements.
- **Security Audits:** Spotting potential vulnerabilities.
- **Clean Code Suggestions:** Refactoring for readability.

## 🛠 Tech Stack
- **Frontend:** React (Vite), Tailwind CSS (for modern UI), PrismJS (for syntax highlighting)
- **Backend:** Node.js, Express.js
- **Database:** MongoDB (User history and analysis logs)
- **AI Integration:** Google Generative AI SDK (Gemini-1.5-Flash)
- **API Communication:** Axios

## ⚙️ Core Features
- **Real-time Processing:** Asynchronous API handling for near-instant AI feedback.
- **Markdown Rendering:** Feedback is formatted with code blocks and headers for maximum readability.
- **Responsive Editor:** A developer-focused UI designed for focus and clarity.
- **Secure Environment:** Environment variable management to protect sensitive AI credentials.

## 🏃 Quick Start

### Prerequisites
- Node.js installed
- A Google Gemini API Key

### Installation
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/varuntiwari09/ai-code-analysis-engine.git](https://github.com/varuntiwari09/ai-code-analysis-engine.git)
   cd ai-code-analysis-engine

### Backend Setup
cd server
npm install
# Create a .env file and add: 
# PORT=3000
# GEMINI_API_KEY=your_key_here
npm start

### FrontEnd Setup

cd client
npm install
npm run dev

## 📈 Future Roadmap
- [ ] Support for multiple file uploads for full-project analysis.
- [ ] Integration with GitHub Webhooks to review Pull Requests automatically.
- [ ] User authentication for saving and sharing review history.





