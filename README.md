# TaskFlow Pro 🚀

A production-ready, enterprise-grade **Project Management Platform** built with React 19 + Django REST Framework + WebSockets. Inspired by Trello, Asana, Jira, Linear, and Notion.

![TaskFlow Pro](https://img.shields.io/badge/TaskFlow-Pro-6366f1?style=for-the-badge&logo=lightning&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react)
![Django](https://img.shields.io/badge/Django-5-092E20?style=flat-square&logo=django)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat-square&logo=postgresql)

---

## ✨ Features

### Authentication & Authorization
- User Registration / Login / Logout
- JWT Authentication with Refresh Token flow
- Forgot Password & Reset Password (email-based)
- Protected Routes & Role-Based Access Control
- Roles: **Admin**, **Pro**, **Free**

### Project Management
- Create, update, archive, and delete projects
- Color-coded project cards with status badges
- Project member management (invite by email, assign roles)
- Project activity timeline

### Kanban Board
- Drag & drop task cards between columns (powered by `@dnd-kit`)
- Create, reorder, and delete columns
- Real-time updates via **WebSockets** (Django Channels)

### Task Management
- Full task CRUD with priority, status, labels, due dates
- Assign tasks to project members
- File attachments (Cloudinary)
- Task duplication

### Comments & Collaboration
- Threaded comment system with replies
- Real-time comment updates via WebSocket
- @mention support

### Dashboard & Analytics
- Stats overview (projects, tasks, completion rate)
- Task Activity area chart (Recharts)
- Task distribution pie chart
- Recent projects & activity feed

### UI/UX
- Premium dark/light mode with smooth transitions
- Command Palette (Ctrl+K / Cmd+K)
- Framer Motion animations throughout
- Fully responsive layout
- Toast notifications

---

## 🛠 Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React 19 + TypeScript | Core framework |
| Vite | Build tool |
| Tailwind CSS | Styling |
| Shadcn/UI | Component library |
| Framer Motion | Animations |
| React Router v6 | Routing |
| Axios | HTTP client |
| TanStack Query | Server state management |
| Redux Toolkit | Global state |
| @dnd-kit | Drag and drop |
| Recharts | Data visualization |
| Lucide React | Icons |
| React Hot Toast | Notifications |

### Backend
| Technology | Purpose |
|---|---|
| Django 5 | Core framework |
| Django REST Framework | API |
| Django Channels | WebSockets |
| Simple JWT | JWT Authentication |
| PostgreSQL | Primary database |
| Cloudinary | File/image storage |
| dj-database-url | DB configuration |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.12+
- Node.js 20+
- PostgreSQL 14+

### Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv ../venv
../venv/Scripts/activate  # Windows
# source ../venv/bin/activate  # macOS/Linux

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your database credentials

# Run migrations
python manage.py migrate --settings=config.settings.development

# Create superuser
python manage.py createsuperuser --settings=config.settings.development

# Start server
python manage.py runserver --settings=config.settings.development
```

### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Configure environment
cp .env.example .env.local
# Edit .env.local with your API URL

# Start development server
npm run dev
```

The app will be available at:
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8000/api/v1/
- **Admin Panel**: http://localhost:8000/admin/

---

## 🐳 Docker Setup

```bash
# Start all services (PostgreSQL + Redis + Django + React)
docker-compose up --build
```

---

## 📁 Project Structure

```
codealpha_3/
├── backend/
│   ├── apps/
│   │   ├── authentication/    # JWT auth, registration, password reset
│   │   ├── users/             # User profiles, avatars
│   │   ├── projects/          # Projects, members, invitations
│   │   ├── tasks/             # Tasks, columns, boards, attachments
│   │   ├── comments/          # Threaded comments
│   │   ├── notifications/     # User notifications
│   │   ├── activity/          # Activity logs
│   │   └── websockets/        # Django Channels consumers
│   ├── config/
│   │   ├── settings/
│   │   │   ├── base.py
│   │   │   ├── development.py
│   │   │   └── production.py
│   │   ├── urls.py
│   │   └── asgi.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── api/               # Axios API client
│   │   ├── components/        # Reusable UI components
│   │   │   ├── board/         # Kanban components
│   │   │   ├── comments/      # Comment thread
│   │   │   ├── layout/        # App layout, sidebar, header
│   │   │   ├── shared/        # Command palette
│   │   │   └── tasks/         # Task modals
│   │   ├── hooks/             # Custom React hooks
│   │   ├── pages/             # Route pages
│   │   ├── store/             # Redux store slices
│   │   ├── types/             # TypeScript types
│   │   └── lib/               # Utilities
│   └── package.json
├── docker-compose.yml
└── README.md
```

---

## 🔑 Environment Variables

### Backend (`.env`)
```env
SECRET_KEY=your-secret-key
DEBUG=True
DATABASE_URL=postgresql://user:password@localhost:5432/taskflow_db
CLOUDINARY_URL=cloudinary://api_key:api_secret@cloud_name
EMAIL_HOST=smtp.gmail.com
EMAIL_HOST_USER=your@email.com
EMAIL_HOST_PASSWORD=your-app-password
FRONTEND_URL=http://localhost:5173
```

### Frontend (`.env.local`)
```env
VITE_API_URL=http://localhost:8000/api/v1
VITE_WS_URL=ws://localhost:8000
```

---

## 📝 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/register/` | Register new user |
| POST | `/api/v1/auth/login/` | Login & get tokens |
| POST | `/api/v1/auth/logout/` | Logout (blacklist token) |
| GET | `/api/v1/auth/me/` | Get current user |
| GET | `/api/v1/projects/` | List projects |
| POST | `/api/v1/projects/` | Create project |
| GET | `/api/v1/projects/:id/members/` | List members |
| POST | `/api/v1/projects/:id/members/` | Invite member |
| GET | `/api/v1/tasks/board/:projectId/` | Get board data |
| POST | `/api/v1/tasks/` | Create task |
| PUT | `/api/v1/tasks/:id/move/` | Move task |
| WS | `/ws/project/:id/` | Real-time updates |

---

## 🤝 Contributing

This project was built as part of the CodeAlpha internship program.

---

## 📄 License

MIT License — feel free to use and modify.
