The CBC Results Management System (CRMS) is a full-featured, modern, secure, and automated platform built to help Kenyan schools manage continuous assessment results for PP1–PP2, Grade 1–6, and JSS Grade 7–9.

It enables teachers to record assessments, track competencies, generate learner reports, and produce professional end-of-term report cards aligned with the Competency-Based Curriculum (CBC) structure as defined by KICD.

CRMS is built using Django and includes support for PDF report generation, analytics, multi-user roles, and mobile responsiveness.


---

⭐ Key Features

1️⃣ Multi-User Access

Admin

Add teachers, students, classes, subjects, strands & competencies.

Manage school settings, logo, terms, and grading structure.

View full-school analytics.


Teacher

Record competencies (EE, ME, AE, BE), scores, and remarks.

Mark attendance and behavior notes.

Generate per-class report cards.


Parent

Secure login to view child’s results.

Download report cards.




---

2️⃣ CBC-Aligned Assessment Structure

Supports all CBC learning areas:

Knowledge

Skills

Values


Teachers can enter:

Grades (EE / ME / AE / BE)

Numeric scores

Descriptors

Competency remarks

Strengths & improvements



---

3️⃣ Automated Report Cards (PDF)

CRMS generates:

Student bio-data

Subject performance

Strand/sub-strand summary

Competency results

Overall performance descriptor

Attendance & discipline

Teacher & Head teacher comments

Clean, professional end-term PDF report



---

4️⃣ Smart Analytics Dashboard

Class averages

Top-performing learners

Weak competencies

Growth charts across terms

Strand performance graphs

Export analytics for school records



---

5️⃣ Import/Export Features

Import students or assessments using Excel (.xlsx)

Export results & analyses for archival



---

6️⃣ Optimized for Mobile & PC

Fully responsive interface

Teachers can work using phone or laptop

Clean UI with modern components



---

🏗 Tech Stack

Backend: Django 4+

Frontend: HTML, TailwindCSS / Bootstrap

Database: SQLite / MySQL (optional)

PDF Engine: WeasyPrint / xhtml2pdf

Excel Import/Export: Pandas + openpyxl

API Layer: Django REST Framework (optional for mobile integration)



---

📂 Project Structure

cbcrms/
│
├── cbcrms/                 # Main project settings
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── cbc/                    # Main CBC app
│   ├── models.py           # Students, subjects, competencies, results
│   ├── views.py            # Teacher/Admin/Parent logic
│   ├── forms.py
│   ├── reports.py          # PDF generator
│   ├── utils.py
│   ├── serializers.py
│   ├── templates/
│   │   └── cbc/            # HTML pages
│   └── static/
│
├── manage.py
├── requirements.txt
└── README.md


---

⚙ Installation (Local / Termux / Linux / Windows)

1️⃣ Clone the Repository

git clone https://github.com/your-username/cbcrms.git
cd cbcrms

2️⃣ Create a Virtual Environment

python -m venv venv
source venv/bin/activate

3️⃣ Install Dependencies

pip install -r requirements.txt

4️⃣ Run Migrations

python manage.py makemigrations
python manage.py migrate

5️⃣ Create Super Admin

python manage.py createsuperuser

6️⃣ Run Server

python manage.py runserver


---

🔐 Default User Roles

Role	Permissions

Admin	Full control
Teacher	Record results, attendance, generate reports
Parent	View child’s performance & downloads



---

📝 How to Use the System

1️⃣ Admin Setup

Add school information

Add classes, streams

Add subjects, strands & competencies

Upload/enter student data

Assign teachers to subjects/classes


2️⃣ Teacher Section

Select class → subject

Enter competencies

Add descriptors: EE, ME, AE, BE

Fill attendance, discipline, and comments

Generate PDFs


3️⃣ Parent Portal

Login using admission number/parent code

View term performance

Download report cards



---

📜 PDF Report Card Sample Contents

School details & logo

Student profile

Subject performance table

Competency descriptors

Knowledge / Skills / Values summary

Term comments

Principal signature & stamp



---

🌐 Deployment Guide

Option A — PythonAnywhere

1. Upload project


2. Set up virtualenv


3. Configure WSGI


4. Set DB


5. Run collectstatic



Option B — Render (FREE Hosting)

1. Connect GitHub repo


2. Build command:

pip install -r requirements.txt

Start command:

gunicorn cbcrms.wsgi



Option C — cPanel (using Passenger or Docker)

Create Python app environment

Upload via File Manager or Git version control

Install dependencies

Set WSGI path



---

🧪 Testing

Run Django tests:

python manage.py test


---

🤝 Contributing

Pull requests are welcome.
For major changes, open an issue to discuss improvements.


---

🛡 License

MIT License (fully open-source unless client requires private license)


---

⭐ Author

Donald Kipkorir
Full-stack Developer | AI Integrator | Systems Designer
Kenya


---

🎉 Final Note

CRMS is designed for real-life Kenyan school operations.
It simplifies CBC grading, reduces workload for teachers, and produces high-quality report cards that fully align with Ministry of Education guidelines.

This README guarantees a professional impression, helps clients trust your work, and makes your GitHub project look like enterprise-level software.
