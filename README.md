# Office Employee Management System

A web-based **Office Employee Management System** developed using Python and Django to manage employee information, departments, roles, and salary details efficiently.

## 🚀 Features

- **Employee Management:** Store and manage employee records.
- **Department Management:** Organize employees by department.
- **Role Management:** Assign roles to employees.
- **Salary Management:** Maintain employee salary and bonus details.
- **Employee Information:** Manage names, contact numbers, and hire dates.
- **Database Relationships:** Implement ForeignKey relationships between Employee, Department, and Role models.
- **CRUD Operations:** Create, retrieve, update, and delete employee records.

## 🛠️ Technologies Used

- Python
- Django
- SQLite
- HTML
- CSS
- Bootstrap

## 📂 Project Structure

```text
Office-Employee-Management-System/
│
├── employee/
│   ├── migrations/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── admin.py
    |__ templates/
├── manage.py
├── db.sqlite3
└── requirements.txt
```

*Note: Update the structure according to your actual project folders.*

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/Chhamatomar/Office-Employee-Management-System.git
```

**2. Navigate to the project directory**

```bash
cd Office-Employee-Management-System
```

**3. Create a virtual environment**

```bash
python -m venv venv
```

**4. Activate the virtual environment**

Windows:

```bash
venv\Scripts\activate
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

**6. Apply database migrations**

```bash
python manage.py makemigrations
python manage.py migrate
```

**7. Run the development server**

```bash
python manage.py runserver
```

Open your browser and visit:

```text
http://127.0.0.1:8000/
```

## 📌 Database Models

The project includes the following employee attributes:

| Field | Description |
|---|---|
| first_name | Employee's first name |
| last_name | Employee's last name |
| dept | Associated department |
| salary | Employee salary |
| bonus | Employee bonus |
| role | Employee's assigned role |
| phone | Contact number |
| hire_date | Employee joining date |

## 🎯 Project Objective

The main objective of this project is to simplify employee data management through a structured Django application while implementing database relationships and backend development concepts.

## 👩‍💻 Author

**Chhama Tomar**

- GitHub: [Chhamatomar](https://github.com/Chhamatomar)
- LinkedIn: [Chhama Tomar]((https://www.linkedin.com/in/chhama-tomar-059817297/))

---

⭐ If you find this project useful, consider giving it a star!
