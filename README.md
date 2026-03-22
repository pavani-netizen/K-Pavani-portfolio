# SecureBank — Online Banking System

A full-featured online banking management system built with Django and Bootstrap 5.

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python)
![Django](https://img.shields.io/badge/Django-6.0-green?logo=django)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-purple?logo=bootstrap)
![SQLite](https://img.shields.io/badge/Database-SQLite-lightgrey?logo=sqlite)

---

## Features

### Customer Portal
- **Registration** — Multi-field signup with account type, gender, DOB, initial deposit, address
- **Login / Logout** — Email-based authentication with password hashing
- **Dashboard** — Balance overview, stat cards, quick action tiles, recent transactions
- **Profile Management** — Edit personal details (name, phone)
- **Deposit Money** — Instant deposit with confirmation
- **Withdraw Money** — Withdrawal with account-type-based limits
- **Transaction History** — Filterable by date range with daterangepicker
- **Password Reset via OTP** — 3-step flow: enter email → verify 6-digit OTP → set new password (OTP sent via Gmail SMTP)

### Admin Panel
- **Professional UI** — Jazzmin dark theme with sidebar navigation and icons
- **User Management** — View/edit all registered users and their details
- **Bank Account Management** — View/edit account types, balances, account numbers
- **Transaction Oversight** — View all transactions with search, filters, date hierarchy
- **OTP Verification Logs** — Track password reset OTP records
- **Address Management** — View/edit customer addresses

### Security
- Password hashing (Django's built-in PBKDF2)
- CSRF protection on all forms
- Login-required middleware on protected pages
- OTP expiry (10 minutes) for password reset
- Admin/Customer role separation
- Environment variables for sensitive credentials (`.env`)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.13, Django 6.0 |
| Frontend | Bootstrap 5.3, Font Awesome 6.5, Google Fonts (Inter) |
| Database | SQLite |
| Admin Theme | django-jazzmin (Darkly theme) |
| Email | Gmail SMTP (python-dotenv for credentials) |
| Task Queue | Celery + Redis (optional, for background tasks) |

---

## Project Structure

```
Online Banking System/
├── manage.py
├── requirements.txt
├── .env                        # Gmail & secret key credentials
├── .gitignore
├── db.sqlite3                  # SQLite database
│
├── banking_system/             # Project settings
│   ├── settings.py             # Django settings + Jazzmin config
│   ├── urls.py                 # Root URL configuration
│   ├── celery.py               # Celery configuration
│   ├── wsgi.py
│   └── asgi.py
│
├── accounts/                   # User & authentication app
│   ├── models.py               # User, UserBankAccount, BankAccountType, UserAddress, OTPVerification
│   ├── views.py                # Registration, Login, Dashboard, Profile, Password Reset (OTP)
│   ├── forms.py                # Registration, Login, Profile Update, OTP forms
│   ├── urls.py                 # 8 URL patterns
│   ├── admin.py                # Enhanced admin classes
│   ├── managers.py             # Custom UserManager (email-based)
│   └── constants.py            # Gender choices
│
├── transactions/               # Banking transactions app
│   ├── models.py               # Transaction model
│   ├── views.py                # Deposit, Withdraw, Transaction Report
│   ├── forms.py                # Deposit, Withdraw, DateRange forms
│   ├── urls.py                 # 3 URL patterns
│   ├── admin.py                # TransactionAdmin
│   └── constants.py            # Transaction type constants
│
├── core/                       # Home/landing page app
│   └── views.py                # HomeView with role-based redirect
│
├── templates/
│   ├── core/
│   │   ├── base.html           # Master template (Bootstrap 5 + FA 6)
│   │   ├── navbar.html         # Role-aware navbar (admin vs customer)
│   │   ├── footer.html         # 4-column footer
│   │   ├── index.html          # Landing page (hero + features + CTA)
│   │   └── messages.html       # Flash messages
│   ├── accounts/
│   │   ├── user_registration.html
│   │   ├── user_login.html
│   │   ├── dashboard.html      # Customer control panel
│   │   ├── profile.html        # Profile management
│   │   ├── password_reset_request.html  # Step 1: Enter email
│   │   ├── otp_verify.html              # Step 2: Enter OTP
│   │   └── password_reset_new.html      # Step 3: New password
│   └── transactions/
│       ├── transaction_form.html   # Deposit/Withdraw form
│       └── transaction_report.html # Transaction history table
│
└── static/                     # Static assets directory
```

---

## Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd "Online Banking System"
```

### 2. Create Virtual Environment (recommended)

```bash
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
pip install django-jazzmin python-dotenv
```

### 4. Configure Environment Variables

Edit the `.env` file in the project root:

```env
# Gmail SMTP (for OTP password reset)
EMAIL_HOST_USER=your-gmail@gmail.com
EMAIL_HOST_PASSWORD=your-16-char-app-password

# Django Secret Key
SECRET_KEY=your-secret-key-here
```

**To get a Gmail App Password:**
1. Go to [Google Account](https://myaccount.google.com/)
2. Enable **2-Step Verification** under Security
3. Go to [App Passwords](https://myaccount.google.com/apppasswords)
4. Generate a new App Password and paste it in `.env`

### 5. Run Migrations

```bash
python manage.py migrate
```

### 6. Create Superuser (Admin)

```bash
python manage.py createsuperuser
```

> Enter email and password when prompted. This user will access the admin panel.

### 7. Create Bank Account Types

Open Django shell and create at least one account type:

```bash
python manage.py shell
```

```python
from accounts.models import BankAccountType
BankAccountType.objects.create(name='Savings', maximum_withdrawal_amount=50000, annual_interest_rate=5.00, interest_calculation_per_year=12)
BankAccountType.objects.create(name='Current', maximum_withdrawal_amount=100000, annual_interest_rate=2.00, interest_calculation_per_year=4)
exit()
```

### 8. Run the Server

```bash
python manage.py runserver
```

Visit **http://127.0.0.1:8000/**

---

## How to Run

After completing the installation steps above, follow these steps every time you want to start the project:

### 1. Open Terminal & Navigate to Project

```bash
cd "Online Banking System"
```

### 2. Activate Virtual Environment (if created)

```bash
# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

### 3. Start the Development Server

```bash
python manage.py runserver
```

The server will start at **http://127.0.0.1:8000/**

### 4. Access the Application

| Page | URL |
|------|-----|
| Home Page | http://127.0.0.1:8000/ |
| Customer Login | http://127.0.0.1:8000/accounts/login/ |
| Register | http://127.0.0.1:8000/accounts/register/ |
| Admin Panel | http://127.0.0.1:8000/admin/ |

### 5. Stop the Server

Press `Ctrl + C` in the terminal to stop the server.

### Quick Run (Single Command)

```bash
cd "Online Banking System" && python manage.py runserver
```

---

## URL Routes

### Public
| URL | Description |
|-----|-------------|
| `/` | Landing page |
| `/accounts/login/` | Customer & Admin login |
| `/accounts/register/` | New customer registration |
| `/accounts/password-reset/` | Password reset — Step 1 (email) |
| `/accounts/password-reset/verify/` | Password reset — Step 2 (OTP) |
| `/accounts/password-reset/new-password/` | Password reset — Step 3 (new password) |

### Customer (login required)
| URL | Description |
|-----|-------------|
| `/accounts/dashboard/` | Customer dashboard |
| `/accounts/profile/` | Profile management |
| `/transactions/deposit/` | Deposit money |
| `/transactions/withdraw/` | Withdraw money |
| `/transactions/report/` | Transaction history |
| `/accounts/logout/` | Logout |

### Admin (staff only)
| URL | Description |
|-----|-------------|
| `/admin/` | Admin dashboard (Jazzmin) |
| `/admin/accounts/user/` | Manage users |
| `/admin/accounts/userbankaccount/` | Manage bank accounts |
| `/admin/transactions/transaction/` | View all transactions |

---

## Default Test Credentials

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@gmail.com` | `Admin@1234` |
| Customer | `customer@gmail.com` | `Customer@1234` |

> **Note:** These are pre-seeded credentials for testing. Change them in production.

---

## Design

- **Color Scheme:** Navy Blue (`#0b3d91`) + Teal Accent (`#1abc9c`)
- **Font:** Inter (Google Fonts)
- **UI Framework:** Bootstrap 5.3.2 (CDN)
- **Icons:** Font Awesome 6.5.0 (CDN)
- **Admin Theme:** Jazzmin with Darkly (dark mode)

---

## License

This project is for educational purposes.
