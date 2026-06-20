# 🤖 Q&A Bot using Groq API and Python

A simple AI-powered Question & Answer chatbot built using **Python** and the **Groq API**. This project uses a Large Language Model (LLM) through Groq's high-speed inference platform to generate accurate and conversational responses to user queries.

The bot accepts user questions as input and provides AI-generated answers in real time.

---

## 📌 Features

* AI-powered question answering
* Uses Groq API for fast response generation
* Simple Python implementation
* Interactive command-line chatbot
* Handles multiple user queries in a single session
* Easy to customize with different AI models

---

## 🛠️ Technologies Used

* **Python 3**
* **Groq API**
* **Large Language Model (LLM)**
* **Python dotenv**
* **Groq Python SDK**

---

## 📂 Project Structure

```
QnA-Bot/
│
├── main.py              # Main chatbot program
├── .env                 # Stores API key securely
├── requirements.txt     # Required Python libraries
└── README.md            # Project documentation
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/QnA-Bot.git
```

Move into the project folder:

```bash
cd QnA-Bot
```

---

### 2. Install required libraries

Run:

```bash
pip install -r requirements.txt
```

---

### 3. Add Groq API Key

Create a file named:

```
.env
```

Add your Groq API key:

```
GROQ_API_KEY=your_api_key_here
```

Do not upload your API key publicly.

---

## ▶️ Running the Project

Run the chatbot using:

```bash
python main.py
```

Example:

```
User: What is Artificial Intelligence?

Bot: Artificial Intelligence is a field of computer science that enables machines to simulate human intelligence and perform tasks like learning, reasoning, and problem solving.
```

---

## 🧠 How It Works

1. User enters a question.
2. Python sends the query to the Groq API.
3. The AI model processes the question.
4. Generated response is returned to the user.
5. The chatbot displays the answer.

---

## 📦 Requirements

Example `requirements.txt`:

```
groq
python-dotenv
```

---

## 🔒 Security

* API keys are stored using environment variables.
* The `.env` file should not be committed to GitHub.

Add this to `.gitignore`:

```
.env
```

---

## 🚀 Future Improvements

* Add a graphical user interface (GUI)
* Add conversation memory
* Add voice input/output
* Deploy as a web application
* Integrate document-based Q&A

---

## 👨‍💻 Author

**Harshil Gupta**

---

## ⭐ Acknowledgements

* Groq API for providing fast AI inference
* Python community for useful libraries and tools

---

## 📜 License

This project is open-source and available for educational purposes.
