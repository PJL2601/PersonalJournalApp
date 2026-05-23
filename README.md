# Personal Journal Application

**Developers:**  
- Patel, Pranjal Rakeshbhai

## Introduction
The **Personal Journal Application** is a desktop-based journaling tool developed using Python. It provides a secure, user-friendly platform for writing, managing, and searching journal entries. The application incorporates a clean graphical user interface (GUI), robust SQLite data storage, and secure user authentication mechanisms.

---

## Features
- **Journal Entry Management**
  - Create, edit, and delete journal entries
  - Entries automatically timestamped and organized by date
  - Basic text formatting: bold, italic, underline

- **Graphical User Interface**
  - Developed using Tkinter
  - Minimalist and clean layout for ease of use
  - Intuitive interaction with buttons, entry fields, text areas, and calendar widgets

- **Data Storage & Security**
  - SQLite database for storing journal entries
  - User authentication using bcrypt for password hashing
  - Password prompt on app launch to ensure privacy

- **Error Handling & Debugging**
  - Handles invalid date input, database connection issues, and empty input fields
  - Errors logged into a local log file for debugging

- **Search & Filtering**
  - Search through journal entries by date or keywords

---

## Technology Stack
| Component        | Technology                  |
|-----------------|-----------------------------|
| Programming Language | Python                  |
| GUI Framework    | Tkinter                     |
| Database         | SQLite                      |
| Security         | bcrypt (password hashing)   |
| Version Control  | Git + GitHub                |

---

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/personal-journal-app.git
Navigate to the project directory:

bash
Copy code
cd personal-journal-app
Install required dependencies:

bash
Copy code
pip install -r requirements.txt
Usage
Run the application:

bash
Copy code
python main.py
Enter your password to access your journal entries.

Use the interface to:

Create, edit, or delete entries

Search and filter your entries

Apply basic text formatting

Testing
Manual testing performed for all features

Functional tests ensure correct behavior

Security tests confirm password protection

Debug logs used to identify and fix minor issues

Challenges & Learnings
Challenges Faced:

Ensuring GUI component compatibility across platforms

Managing database concurrency and input validation

Designing a secure, user-friendly password system

Key Learnings:

Practical experience in GUI programming

Integration of SQLite database with Python

Secure user authentication using bcrypt

Enhanced debugging and logging skills

Future Improvements
Cloud synchronization for backup and multi-device access

Advanced text formatting and multimedia support (images, videos)

Enhanced search filters with tags and categories

Export options to PDF or text files
