🤖 AI Chatbot Mentor – Domain-Specific Learning Assistant

An AI-powered chatbot mentor built with Streamlit, LangChain, and Google Gemini, designed to provide module-restricted, focused learning assistance across key data and AI domains.
This application ensures accurate, domain-specific responses by strictly limiting answers to the selected module, making it ideal for structured learning and mentorship.
🚀 Features
📚 Multiple Learning Modules
Python
SQL / MySQL
Power BI
Exploratory Data Analysis (EDA)
Machine Learning
Deep Learning
Generative AI
Agentic AI

🎯 Module-Constrained AI Mentor
The chatbot answers only questions related to the selected module
Politely rejects out-of-scope questions to maintain learning focus

💬 Chat Interface
Interactive chat-style UI using st.chat_message
Maintains full conversation history via Streamlit session state

📥 Download Chat History
Automatically enables conversation download when the user ends the session

🔁 Dynamic Module Switching
Reset and switch modules without restarting the app

🔐 Secure API Key Management
Uses .env file for Google Gemini API key

🛠️ Tech Stack
Frontend: Streamlit
LLM: Google Gemini (gemini-2.5-flash)
LLM Orchestration: LangChain
Environment Management: python-dotenv
Language: Python

🧠 How It Works
User selects a learning module
A custom LangChain prompt template enforces domain restriction
Questions are sent to Google Gemini via LangChain

Responses are validated by prompt rules

Chat history is stored and downloadable at session end
