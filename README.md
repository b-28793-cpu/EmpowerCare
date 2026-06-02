# EmpowerCare: Inclusive Child Development Platform

## 🌟 Overview

**EmpowerCare** is a fully responsive web application designed to empower parents of special needs children by providing personalized, evidence-based activities tailored to each child's unique developmental profile.

### Key Features

- **Comprehensive Assessment System**: Multi-dimensional questionnaires assessing age, disability type, communication skills, cognitive abilities, and social behavior
- **Intelligent Level Assignment**: Automatic categorization into Basic, Intermediate, or Advanced levels based on assessment scores
- **Personalized Activity Library**: 500+ activities with step-by-step instructions, required materials, duration, difficulty levels, and YouTube video recommendations
- **Progress Tracking & Analytics**: Visual charts and detailed progress reports for each child
- **Secure JWT Authentication**: Industry-standard authentication with role-based access control
- **Responsive Design**: Mobile-first approach compatible with all devices
- **Admin Dashboard**: Complete activity and parent management system
- **Parent Dashboard**: Intuitive interface for managing children and tracking progress

## 🏗️ Architecture

### Technology Stack

**Backend:**
- Django 4.2+ with Django REST Framework
- PostgreSQL 13+ for data persistence
- JWT Authentication (djangorestframework-simplejwt)
- Celery for asynchronous tasks
- Docker for containerization

**Frontend:**
- React 18+ with Hooks
- Bootstrap 5 for responsive UI
- Axios for API communication
- React Router for navigation
- Chart.js for data visualization
- Responsive CSS with mobile-first design

**Database:**
- PostgreSQL with comprehensive schema
- Redis for caching and Celery broker
- Proper indexing and query optimization

## 📋 System Architecture

```
┌─────────────────────────────────────────────────────┐
│                   React Frontend                     │
│         (Components, Services, Context)              │
└──────────────────┬──────────────────────────────────┘
                   │ (HTTPS)
                   ▼
┌─────────────────────────────────────────────────────┐
│           Django REST API (Port 8000)                │
│    ├─ Authentication (JWT)                          │
│    ├─ User Management                               │
│    ├─ Assessment Engine                             │
│    ├─ Activity Management                           │
│    └─ Progress Tracking                             │
└──────────────────┬──────────────────────────────────┘
                   │
        ┌──────────┼──────────┬──────────┐
        ▼          ▼          ▼          ▼
    PostgreSQL  Redis     S3/Storage  Celery
    (Database) (Cache)   (Media)   (Background)
```

## 🚀 Quick Start

### Prerequisites

- Python 3.9+
- Node.js 16+
- PostgreSQL 13+
- Redis 6+
- Git

### Backend Setup

```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Create .env file
cp .env.example .env

# Configure database
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Load initial data (activities, assessment templates)
python manage.py loaddata initial_data.json

# Start development server
python manage.py runserver
```

### Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Start development server
npm run dev
```

## 📚 Project Structure

```
EmpowerCare/
├── backend/
│   ├── empowercare/          # Main project settings
│   ├── accounts/             # User management & authentication
│   ├── assessments/          # Assessment questionnaires & scoring
│   ├── activities/           # Activity library & management
│   ├── progress/             # Progress tracking & analytics
│   ├── manage.py
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/       # Reusable React components
│   │   ├── services/         # API service layer
│   │   ├── context/          # React Context for state management
│   │   ├── styles/           # CSS and responsive design
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── .env.example
├── docs/                     # Comprehensive documentation
├── docker-compose.yml
├── .gitignore
└── README.md
```

## 🔐 Authentication & Authorization

- **JWT Tokens**: Access and refresh tokens for stateless authentication
- **Role-Based Access Control (RBAC)**:
  - Parent: Manage children, view assessments, access activities
  - Admin: Manage activities, view analytics, system management
  - Superuser: Full system access

## 📊 Assessment System

### Assessment Dimensions

1. **Age Group**: Birth-3, 3-6, 6-12, 12+
2. **Disability Types**: Physical, Sensory, Cognitive, Autism Spectrum, Communication, Multiple
3. **Communication Skills**: Non-verbal, Verbal with support, Fluent
4. **Cognitive Abilities**: Mild, Moderate, Severe
5. **Social Behavior**: Withdrawn, Interactive with support, Socially engaged

### Scoring Algorithm

- Each question has weighted points (1-5)
- Total score determines level:
  - **Basic** (0-40 points): Foundational activities
  - **Intermediate** (41-70 points): Developmental activities
  - **Advanced** (71-100 points): Challenging activities

## 🎯 Activity Recommendations

Each activity includes:
- ✅ Step-by-step instructions
- 📦 Required materials list
- ⏱️ Duration estimate
- 🎓 Difficulty level
- 🎥 YouTube video tutorials
- 📈 Developmental benefits
- 🔄 Variations for different levels

## 📈 Progress Tracking

- Track activity completion
- Visual progress charts (line, bar, pie)
- Performance metrics per skill area
- Weekly/monthly/yearly reports
- Downloadable progress reports

## 🛠️ Development Workflow

### Git Branches

- `main`: Production-ready code
- `develop`: Integration branch
- `backend`: Backend development
- `frontend`: Frontend development
- `feature/*`: Feature branches

### Code Standards

- Follow PEP 8 for Python
- Use ESLint and Prettier for JavaScript/React
- Write unit tests for critical functions
- Document API endpoints
- Use meaningful commit messages

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/register/` - Register new parent
- `POST /api/auth/login/` - Login and get JWT tokens
- `POST /api/auth/refresh/` - Refresh access token
- `POST /api/auth/logout/` - Logout

### Users & Profiles
- `GET /api/users/profile/` - Get parent profile
- `PUT /api/users/profile/` - Update profile
- `POST /api/users/change-password/` - Change password

### Child Management
- `GET /api/children/` - List all children
- `POST /api/children/` - Create new child
- `GET /api/children/{id}/` - Get child details
- `PUT /api/children/{id}/` - Update child
- `DELETE /api/children/{id}/` - Delete child

### Assessments
- `GET /api/assessments/templates/` - List assessment templates
- `POST /api/assessments/` - Create new assessment
- `GET /api/assessments/{id}/` - Get assessment details
- `POST /api/assessments/{id}/submit/` - Submit assessment
- `GET /api/assessments/history/{child_id}/` - Get assessment history

### Activities
- `GET /api/activities/` - List activities (filtered by level)
- `GET /api/activities/{id}/` - Get activity details
- `POST /api/activities/` - Create activity (admin)
- `PUT /api/activities/{id}/` - Update activity (admin)
- `DELETE /api/activities/{id}/` - Delete activity (admin)

### Progress
- `GET /api/progress/{child_id}/` - Get child's progress
- `POST /api/progress/track/` - Log activity completion
- `GET /api/progress/charts/{child_id}/` - Get progress charts
- `GET /api/progress/reports/{child_id}/` - Generate reports

### Admin
- `GET /api/admin/dashboard/` - Admin dashboard stats
- `GET /api/admin/parents/` - List all parents
- `GET /api/admin/activities/` - Manage activities
- `GET /api/admin/assessments/` - View all assessments

## 🧪 Testing

```bash
# Backend tests
cd backend
python manage.py test

# Frontend tests
cd frontend
npm run test

# E2E tests
npm run test:e2e
```

## 🐳 Docker Deployment

```bash
# Build and run containers
docker-compose up --build

# Access services:
# Frontend: http://localhost:3000
# Backend: http://localhost:8000
# Admin: http://localhost:8000/admin
```

## 📚 Documentation

- `docs/API_DOCUMENTATION.md` - Detailed API reference
- `docs/SETUP_GUIDE.md` - Comprehensive setup instructions
- `docs/ARCHITECTURE.md` - System architecture details
- `docs/DATABASE_SCHEMA.md` - Database design documentation

## 🤝 Contributing

1. Create a feature branch from `develop`
2. Make your changes with meaningful commits
3. Write tests for new functionality
4. Create a pull request with description
5. Ensure CI/CD checks pass
6. Request code review

## 📝 License

This project is licensed under the MIT License - see LICENSE file for details.

## 👥 Support

For issues, questions, or suggestions, please:
- Open an issue on GitHub
- Contact: support@empowercare.com
- Visit: https://empowercare.com

## 🙏 Acknowledgments

Built with care for parents and caregivers of special needs children. Special thanks to all contributors and the special education community.

---

**EmpowerCare**: Empowering Every Child's Potential 💚