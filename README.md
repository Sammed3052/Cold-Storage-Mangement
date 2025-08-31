**Introduction**

Cold storage is essential for preserving perishable products such as fruits, vegetables, dairy, meat, and pharmaceuticals. A Cold Storage Management System helps streamline and automate the daily operations of a cold storage facility.

This project is developed using Python Django and provides features to manage inventory, clients, and storage conditions efficiently.

** Features**

✅User authentication (Admin & Staff)

✅ Product entry and exit management

✅ Storage capacity tracking

✅ Temperature and condition monitoring (manual input in this version)

✅ Customer and billing management

✅ Dashboard and reports generation

**🛠️ Tech Stack**

Frontend: HTML, CSS, Bootstrap

Backend: Python (Django Framework)

Database: SQLite / MySQL

Tools: VS Code, Git, GitHub

**📂 Project Structure**
Cold-Storage-Management/
│-- coldstorage/       # Main Django project folder
│-- managementapp/     # App for storage management
│-- templates/         # HTML templates
│-- static/            # CSS, JS, Images
│-- db.sqlite3         # Default database (ignored if MySQL used)
│-- manage.py          # Django project manager

⚙️ Installation & Setup

1.**Clone the repository**

git clone https://github.com/sammed3052/Cold-Storage-Mangement.git
cd Cold-Storage-Mangement


2.Create & activate virtual environment

python -m venv venv
venv\Scripts\activate   # On Windows
source venv/bin/activate # On Linux/Mac


3.Install dependencies

pip install -r requirements.txt


4.Run migrations

python manage.py migrate


5.Start development server

python manage.py runserver


Open in browser

http://127.0.0.1:8000/

