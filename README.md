# Delta Ops: Advanced Flood Management & Prediction System

Delta Ops is a Django-based web application designed for comprehensive disaster management, focusing on real-time flood monitoring, early warnings, and intelligent shelter coordination for the districts of Kerala. 

The system leverages Machine Learning (Random Forest) coupled with Explainable AI (SHAP) to predict flood risks and explain exactly which factors (such as rainfall, soil moisture, or elevation) contribute to the calculated risk levels.

---

## Key Features

### 1. Machine Learning & Explainable AI (XAI)
* **Flood Risk Prediction**: Predicts flood risk levels (Low, Medium, High) for Kerala districts based on live weather input.
* **SHAP Explanations**: A dedicated dashboard explains *why* the model made a specific prediction, breaking down the exact impact of features like cumulative 7-day rainfall, humidity, soil moisture, and river proximity.
* **Model Retraining**: Administrators can retrain the Random Forest model directly from the admin dashboard.

### 2. User & Public Portal
* **OTP Authentication**: Secure signup and signin using email-based OTP verification.
* **Shelter Finder**: Helps citizens locate the nearest active relief shelter during emergencies.
* **Public Dashboard**: Provides real-time weather status, alerts, and shelter recommendations.

### 3. Shelter Management & Manager Portal
* **Inventory & Occupancy Tracking**: Shelter managers can log details about capacities, supply levels (food, water, medical kits), and occupants.
* **Volunteer Coordination**: Assign, manage, and communicate with volunteers registered at specific shelters.

### 4. Volunteer Portal (Offline Enabled)
* **Status Updates**: Volunteers can report field status directly.
* **Offline Sync**: Built-in support for caching updates locally and synchronizing them with the server once network connectivity is restored (essential during flood disasters).

### 5. Super Admin Dashboard
* **Weather Alert Broadcasting**: Send broadcast alerts directly to users.
* **Live Weather Monitoring**: Real-time district weather monitoring powered by the OpenWeather API.
* **User Management**: Approve and manage shelter managers, volunteers, and system users.

---

## Tech Stack
* **Backend Framework**: Django 5.x / 6.0 (Python)
* **Database**: SQLite (Development) / PostgreSQL compatible
* **Machine Learning**: Scikit-Learn (Random Forest), SHAP (Explainable AI), Pandas, NumPy, Joblib
* **APIs**: OpenWeatherMap API (Live weather feeds)
* **Frontend**: Django Templates, Vanilla CSS (Glassmorphism, custom micro-animations), Lucide Icons

---

## Project Structure
```text
Delta_ops-development/
│
├── delta_ops/                 # Main Django project settings & URLs
├── public/                    # Authentication (OTP, Sign-in, Sign-up) and Homepage
├── user/                      # Public citizen dashboard, alerts, & shelter finder
├── super_admin/               # Super admin features, weather feeds & ML views
│   └── ml/                    # Trained model binaries and XAI logic (.pkl files)
├── shelters/                  # Shelter registry, supply logging, & volunteer sync APIs
├── utils/                     # Helper modules (e.g., weather fetching logic)
├── templates/                 # Django HTML templates
├── static/                    # CSS stylesheets, Javascript files, and images
├── manage.py                  # Django CLI entrypoint
├── requirements.txt           # Python dependency manifest
└── .env                       # Local secrets (ignored by Git)
```

---

## Setup & Installation

### 1. Prerequisites
Make sure you have **Python 3.10+** installed on your system.

### 2. Clone and Navigate
```bash
git clone https://github.com/ANANDAKRISHNAN-C-M/Delta_ops-development.git
cd Delta_ops-development
```

### 3. Create a Virtual Environment
```bash
# Create environment
python -m venv env

# Activate environment (Windows)
env\Scripts\activate

# Activate environment (macOS/Linux)
source env/bin/activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables
Create a `.env` file in the root directory and add the following keys:
```env
SECRET_KEY=your-django-secret-key
EMAIL_HOST_PASSWORD=your-gmail-app-password
OPENWEATHER_API_KEY=your-openweather-api-key
```
> **Note**: A `.env` file is automatically ignored by Git to prevent your secrets from being pushed to public repositories.

### 6. Run Migrations & Create Superuser
```bash
# Run database migrations
python manage.py migrate

# Create an administrator account
python manage.py createsuperuser
```

### 7. Start the Development Server
```bash
python manage.py runserver
```
Visit `http://127.0.0.1:8000/` in your browser.

---

## License
This project is licensed under the MIT License.
