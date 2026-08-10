# 🚀 FutureCraft

FutureCraft is a web-based healthcare management project designed to connect patients, doctors, laboratory technicians, and administrators through a simple and user-friendly platform.

## 📌 Features

* 👤 Patient registration and login
* 👨‍⚕️ Doctor dashboard
* 🧑‍🔬 Laboratory technician dashboard
* 🛠️ Admin dashboard
* 📋 Patient information management
* 🧪 Laboratory report management
* 📅 Healthcare-related services
* 🔐 User authentication
* 🌐 Frontend and backend integration

## 🛠️ Technologies Used

### Frontend

* HTML
* CSS
* JavaScript

### Backend

* Python
* Django

### Database

* SQLite / Django Database

### Development Tools

* Visual Studio Code
* Git
* GitHub

## 📂 Project Structure

```text
FutureCraft-Project-main/
│
├── backend/
│   ├── manage.py
│   ├── requirements.txt
│   └── ...
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── patient-dashboard.html
│   ├── doctor-dashboard.html
│   ├── labtech-dashboard.html
│   └── admin-dashboard.html
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/FutureCraft-Project-main.git
```

Go into the project folder:

```bash
cd FutureCraft-Project-main
```

### 2. Go to Backend

```bash
cd backend
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

#### Windows PowerShell

```powershell
venv\Scripts\activate
```

If PowerShell gives an **Execution Policy** error, use:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Then:

```powershell
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run Database Migrations

```bash
python manage.py migrate
```

### 7. Start the Server

```bash
python manage.py runserver
```

The server will start at:

```text
http://127.0.0.1:8000/
```

Open the URL in your browser.

## 💻 If Virtual Environment Activation Does Not Work

You can run the project without activating the virtual environment:

```powershell
venv\Scripts\python.exe -m pip install -r requirements.txt
```

Then:

```powershell
venv\Scripts\python.exe manage.py migrate
```

Finally:

```powershell
venv\Scripts\python.exe manage.py runserver
```

## 🌐 Running the Frontend

Open the `frontend` folder in Visual Studio Code.

You can use the **Live Server** extension to run the HTML files.

For example:

```text
frontend/index.html
```

Right-click the file and select:

```text
Open with Live Server
```

## 🔑 User Roles

The application supports different users:

| Role           | Purpose                                         |
| -------------- | ----------------------------------------------- |
| Patient        | Manage patient-related information              |
| Doctor         | Access doctor dashboard and patient information |
| Lab Technician | Manage laboratory reports                       |
| Admin          | Manage the application                          |

## 📸 Screenshots

Add screenshots of your project here:

```markdown
![Home Page](screenshots/home.png)
![Login Page](screenshots/login.png)
![Dashboard](screenshots/dashboard.png)
```

## 🎯 Project Objective

The main objective of FutureCraft is to provide a simple digital platform for managing healthcare-related activities and improving communication between patients, doctors, laboratory technicians, and administrators.

## 🔮 Future Improvements

* Online doctor appointments
* Online payment integration
* Email/SMS notifications
* Improved security
* Cloud database integration
* Mobile application
* Online prescription management
* Advanced medical report management

## 👨‍💻 Author

**Shaik Sheksha Vali**

GitHub: `https://github.com/YOUR-USERNAME`

## 📄 License

This project is developed for educational and learning purposes.
