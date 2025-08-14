# 🌳 Family Tree

A modern **family relationship management platform** built with **Django REST Framework** and **PostgreSQL**.  
The backend is designed with **role-based permissions**, **scoped queries**, and **secure best practices** for development and production.

---

## 📌 Features

- **User Authentication & Roles**
  - JWT authentication via `django-rest-framework-simplejwt`
  - Role-based access control (Admin, Editor, Viewer)
  - Scoped queries to limit data visibility based on permissions

- **Family Tree Management**
  - Create, update, and view family members
  - Define relationships between members
  - Fetch nested family trees

- **Security & Best Practices**
  - Environment-specific settings
  - Secure JWT storage
  - CSRF & CORS protection
  - Queryset filtering to prevent data leaks

- **Production Ready**
  - PostgreSQL support
  - Dockerized deployment
  - Automated migrations
  - Gunicorn + Nginx configuration

---

## 🛠 Tech Stack

**Backend**
- Python 3.12+
- Django 5.x
- Django REST Framework
- SimpleJWT for authentication
- PostgreSQL for database
- Celery + Redis (optional, for background tasks)

**Deployment**
- Docker & Docker Compose
- Gunicorn + Nginx
- GitHub Actions for CI/CD

---

## 📂 Project Structure

