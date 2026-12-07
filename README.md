
# QuickNotes - Note Taking Application

A simple and user-friendly web-based note-taking application developed using Python Flask and SQLite. Users can create, save, and view their notes through a clean dashboard interface.

## 🚀 Features

- Create and save personal notes.
- View all saved notes.
- Display notes in newest-first order.
- Search notes.
- Prevent empty note submissions.
- Store notes permanently using SQLite.
- Responsive dashboard interface.
- Fetch API integration without page reload.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web framework |
| SQLite | Database |
| HTML | Page structure |
| CSS | Dashboard styling |
| JavaScript | Frontend interactions |
| Fetch API | Backend communication |

## 📁 Project Structure

```text
Quick-Note-Application/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── templates/
│   └── index.html
│
├── static/
│   └── style.css
│
└── screenshots/
    ├── dashboard.png
    ├── notes-api.png
    └── github-repository.png
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ramyamohan200712-collab/Quick-Note-Application.git
```

### 2. Navigate to the Project Folder

```bash
cd Quick-Note-Application
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
python app.py
```

### 7. Open in Browser

Visit:

http://127.0.0.1:5000/

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/notes` | Retrieve all saved notes |
| POST | `/notes` | Create and save a new note |

### Example POST Request

```json
{
  "text": "My first QuickNote"
}
```

## 🗄️ Database

The application uses SQLite to store notes.

**Table: `notes`**

| Column | Description |
|---|---|
| id | Unique note ID |
| text | Note content |
| created_at | Note creation timestamp |

## 📸 Screenshots

Project screenshots are available in the `screenshots/` folder.

## 👩‍💻 Developer

**Ramya Mohan**

GitHub: https://github.com/ramyamohan200712-collab

---

⭐ If you find this project useful, feel free to explore the repository!
