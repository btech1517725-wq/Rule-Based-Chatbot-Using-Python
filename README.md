# 🤖 Rule-Based Chatbot Using Python

## 📌 Project Overview

The **Rule-Based Chatbot** is a simple interactive chatbot developed using Python. It is designed to simulate basic human-computer conversations by responding to user messages through predefined rules and conditional statements.

The chatbot accepts text input from users, identifies specific keywords or phrases, and generates appropriate responses based on predefined conditions.

Unlike advanced AI chatbots that use Machine Learning and Natural Language Processing models, this project follows a rule-based approach using Python's `if-elif-else` statements.

It can respond to greetings, answer basic questions, display the current date and time, and handle simple conversational interactions.

This project was developed as part of the **CodeSoft Internship Program**.

---

## 🎯 Project Objectives

The main objectives of this project are:

- To develop a simple chatbot using Python.
- To understand the fundamentals of rule-based systems.
- To implement conditional statements for decision-making.
- To understand user input and output handling.
- To create an interactive conversation loop.
- To explore the basic working principles of conversational systems.
- To strengthen Python programming and logical thinking skills.

---

## ✨ Key Features

### 1. Greeting Responses
- Responds to common greetings such as `hello` and `hi`.
- Provides friendly responses to users.

### 2. Basic Conversation
The chatbot can respond to predefined questions such as:

- How are you?
- What is your name?
- Who created you?
- What can you do?

### 3. Current Time
- Displays the current system time.
- Uses Python's `datetime` module.

### 4. Current Date
- Displays the current system date.
- Uses Python's `date` functionality.

### 5. Thank You Responses
- Recognizes messages such as `thank you` and `thanks`.
- Generates an appropriate response.

### 6. Exit Functionality
- Allows users to end the conversation by typing `bye`.
- Displays a goodbye message before terminating the program.

### 7. Unknown Input Handling
- Identifies messages that do not match predefined rules.
- Displays a default response asking the user to try another question.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Main programming language |
| if-elif-else | Rule-based decision-making |
| while Loop | Continuous chatbot interaction |
| input() | Accepting user messages |
| print() | Displaying chatbot responses |
| datetime Module | Retrieving current date and time |
| String Methods | Converting user input to lowercase |

---

## 🧠 How the Chatbot Works

The chatbot follows a simple rule-based architecture.

### Step 1: User Input

The chatbot accepts a message from the user through the terminal.

### Step 2: Input Processing

The input is converted into lowercase using Python's `.lower()` method.

This helps the chatbot recognize uppercase and lowercase variations of supported phrases.

### Step 3: Rule Matching

The program compares the user's input with predefined conditions using `if-elif-else` statements.

### Step 4: Response Generation

If a matching condition is found, the chatbot displays the corresponding response.

### Step 5: Fallback Response

If the input does not match any predefined condition, the chatbot displays a default message.

### Step 6: Exit

When the user enters `bye`, the chatbot displays a goodbye message and terminates the conversation loop.

---

## 🔄 Chatbot Workflow

```text
             START
               |
               v
       Display Welcome Message
               |
               v
         Accept User Input
               |
               v
        Convert Input to
            Lowercase
               |
               v
       Check Predefined Rules
               |
       +-------+--------+
       |                |
     Match           No Match
       |                |
       v                v
 Generate Response   Fallback
       |             Response
       |                |
       +-------+--------+
               |
               v
         Is Input "bye"?
               |
         +-----+-----+
         |           |
        Yes          No
         |           |
         v           v
    Goodbye       Continue
     Message      Conversation
         |           |
         v           |
        END <--------+
```

---

## 💬 Sample Conversation

```text
===================================
 Welcome to Simple Chatbot
Type 'bye' to exit the chat.
===================================

You: hello
Bot: Hello! How can I help you?

You: how are you
Bot: I am fine. Thanks for asking!

You: what is your name
Bot: My name is RuleBot.

You: what can you do
Bot: I can answer simple questions based on predefined rules.

You: time
Bot: Current Time is 12:30:45

You: date
Bot: Today's Date is 2026-12-18

You: thank you
Bot: You're welcome!

You: bye
Bot: Goodbye! Have a nice day.
```

*Note: Date and time shown above are illustrative. Actual values depend on the computer's system clock.*

---

## 📂 Project Structure

```text
CODE-SOFT-INTERNSHIP/
│
├── Rule-Based Chatbot
│
├── PROJECT DISCRIPTION
│
├── SAMPLE OUTPUT
│
└── README.md
```

### Important Files

| File | Description |
|---|---|
| `Rule-Based Chatbot` | Main Python source code containing chatbot logic |
| `PROJECT DISCRIPTION` | Project objectives and functionality |
| `SAMPLE OUTPUT` | Example chatbot interaction |
| `README.md` | Project documentation |

---

## 💻 Installation and Execution

### Prerequisites

- Python 3 installed on your computer.
- A code editor such as Visual Studio Code.
- Basic knowledge of running Python programs.

### Step 1: Clone the Repository

```bash
git clone https://github.com/btech1517725-wq/CODE-SOFT-INTERNSHIP.git
```

### Step 2: Navigate to the Project Directory

```bash
cd CODE-SOFT-INTERNSHIP
```

### Step 3: Rename the Source File (Recommended)

Rename:

`Rule-Based Chatbot`

to:

`rule_based_chatbot.py`

### Step 4: Run the Application

```bash
python rule_based_chatbot.py
```

On some systems:

```bash
python3 rule_based_chatbot.py
```

The chatbot will start in the terminal and display its welcome message.

**Note:** No external Python libraries are required. The project uses Python's built-in functionality.

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Python programming fundamentals.
- Rule-based chatbot development.
- Conditional statements and decision-making.
- While loops and continuous execution.
- User input and output handling.
- String manipulation.
- Python datetime module.
- Basic conversational system design.
- Logical thinking and problem-solving.

---

## 🚀 Future Improvements

The chatbot can be enhanced with additional functionalities:

- Add more predefined questions and responses.
- Implement keyword-based matching.
- Introduce regular expressions for flexible input recognition.
- Add a graphical interface using Tkinter.
- Implement conversation history.
- Add voice input and speech output.
- Support multiple languages.
- Integrate Natural Language Processing techniques.
- Explore Machine Learning-based response generation.

---

## ⚠️ Current Limitations

- The chatbot responds only to predefined phrases.
- It does not understand the meaning or context of arbitrary sentences.
- It does not use Machine Learning or Deep Learning.
- It cannot learn new responses automatically.
- The current implementation uses exact phrase matching after converting input to lowercase.

---

## 👨‍💻 Author

**Raunak**

GitHub: https://github.com/btech1517725-wq

---

## ⭐ Acknowledgement

This project was developed as part of the CodeSoft Internship Program.

Working on this project helped me understand the fundamentals of conversational systems and how simple rule-based logic can be used to create interactive applications using Python.


