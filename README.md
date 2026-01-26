# 🤖 BITM College Admission Chatbot

An intelligent chatbot designed to assist students with admission-related queries for BITM (Ballari Institute of Technology & Management). Built using **Flask** and **MongoDB** with a modern web interface.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| **Admission Guidance** | Get detailed information about the admission process |
| **Program Details** | Learn about MCA, MBA, and BE programs |
| **Branch Information** | Explore BE branches: CSE, AIML, EEE, ECE, Civil, Mech, CS-DS, CS-AI |
| **Placement Statistics** | View year-wise placement data for all programs and branches |
| **Modern UI** | Clean, responsive Bootstrap-based interface |

---

## 🛠️ Tech Stack

- **Backend:** Python Flask
- **Database:** MongoDB
- **Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5
- **API:** RESTful JSON API

---

## 📁 Project Structure

```
final_chatbot/
├── app.py              # Flask backend server
├── populate_db.js      # MongoDB database seeding script
├── frontend/
│   ├── index.html      # Main chat interface
│   ├── styles.css      # Custom styling
│   ├── script.js       # Frontend JavaScript
│   ├── logo.jpg        # College logo
│   └── bitm1.jpg       # College image
└── README.md           # Documentation
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- MongoDB (running on `localhost:27017`)
- pip (Python package manager)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd final_chatbot
   ```

2. **Install Python dependencies**
   ```bash
   pip install flask pymongo
   ```

3. **Start MongoDB** (ensure MongoDB service is running)

4. **Populate the database**
   - Open MongoDB shell and run:
   ```bash
   mongosh < populate_db.js
   ```

5. **Run the application**
   ```bash
   python app.py
   ```

6. **Access the chatbot**
   - Open your browser and navigate to: `http://localhost:5000`

---

## 💬 Available Commands

| Command | Response |
|---------|----------|
| `hi`, `hello`, `hey` | Greeting and introduction |
| `admission process` | Details about admission steps |
| `admission` | List of available programs |
| `mca`, `mba`, `be` | Program-specific information |
| `cse`, `aiml`, `eee`, etc. | Branch details with placement info |
| `placement mca/mba/be` | Placement statistics by program |
| `placement cse/aiml/...` | Placement statistics by branch |

---

## 📊 Database Collections

- **admission_process** - Admission procedure details
- **programs** - MCA, MBA, BE program information
- **branches** - BE branch specializations
- **placements** - Year-wise placement statistics

---

## 👨‍💻 Author

Developed by **Yaseen Mahek**

---

## 📄 License

This project is developed for educational purposes at BITM.

---

## 🔗 References

For more information, visit: [www.bitm.edu.in](http://www.bitm.edu.in)
