# Personal Journal Application

## Overview
The **Personal Journal Application** is a secure, desktop-based journaling tool developed in Python. It allows users to create, manage, and search through journal entries in a clean and intuitive interface. The application ensures data security with password protection and encrypted storage using SQLite and bcrypt.

---

## Features
- **Journal Entry Management**
  - Create, edit, and delete entries
  - Automatic timestamping and organization by date
  - Basic text formatting: bold, italic, underline

- **Graphical User Interface**
  - Built using Tkinter
  - Minimalist and user-friendly layout
  - Calendar widgets, buttons, text areas, and input fields for intuitive interaction

- **Data Storage & Security**
  - SQLite database for local storage
  - Password-protected login with bcrypt hashing
  - Secure handling of sensitive data

- **Search & Filtering**
  - Easily search and filter journal entries by date or keyword

- **Error Handling**
  - Exception handling for invalid input, database issues, and empty fields
  - Logging of errors for easier debugging

---

## Technology Stack
| Component | Technology |
|-----------|------------|
| Programming Language | Python |
| GUI Framework | Tkinter |
| Database | SQLite |
| Security | bcrypt (password hashing) |
| Version Control | Git + GitHub |

---

## Installation
1. Clone the repository:  
   ```bash
   git clone https://github.com/PJL2601/personal-journal-app.git
Navigate to the project folder:

bash
 -Copy code
 -cd personal-journal-app
 -Install dependencies:

bash
 -Copy code
 -pip install -r requirements.txt
 -Run the application:

bash
 -Copy code
 -python main.py
 
Usage
 -> Launch the app and log in with your password.
 -> Create, edit, or delete journal entries.
 -> Use the search bar to filter entries by date or keyword.
 -> Close the application safely to ensure your data is securely stored.

Project Timeline
Week	Milestone
1-2	Setup environment and dependencies
2-3	Journal entry management
3-4	GUI implementation
5-6	Search and filtering features
7-8	Security implementation
9-10	Testing and debugging
11-12	Final report and presentation

Challenges & Learnings
Challenges:
-> Ensuring GUI compatibility across platforms
-> Managing database concurrency
-> Designing a secure and user-friendly password system

Learnings:
 -> Practical experience in Python GUI programming
-> Database integration with SQLite
-> Secure user authentication using bcrypt
-> Debugging and logging best practices

Future Improvements
-> Cloud synchronization for backups and cross-device access
-> Advanced text formatting and multimedia support (images, videos)
-> Enhanced search filters (tags, categories)
-> Export entries to PDF or text files

Contributors
Pranjal Patel
