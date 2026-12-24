University Portal

![CI/CD Pipeline](https://github.com/withilq/University-Portal/actions/workflows/ci-cd.yml/badge.svg)

## About the Project
**University Portal** is a web application developed to make university work easier. It provides different dashboards for students, teachers, and administrators. Users can log in and use the features available for their roles. The main goal of this project is to bring important university activities together in one place — now complete with monitoring, centralized logging, automatic alerts, and an automated CI/CD pipeline.

## Technologies Used
- **Backend:** Python, Flask, SQLAlchemy, Gunicorn
- **Database:** PostgreSQL
- **Frontend:** HTML, CSS, Bootstrap 5
- **Containerization & Proxy:** Docker, Docker Compose, Nginx
- **Monitoring & Logging:** Prometheus, Grafana, Grafana Alloy, Alertmanager
- **CI/CD:** GitHub Actions, GitHub Container Registry (GHCR)
- **Performance Testing & Automation:** Locust, PowerShell scripts
- **Version Control:** Git, GitHub

## Main Features
- Login and registration
- Different dashboards for students, teachers, and administrators
- Student information management
- GPA calculation and semester tracking
- Assignment management and teacher grading system
- Email notifications about grade updates
- PostgreSQL database connection with automated backup/restore scripts
- Prometheus and Grafana monitoring for the application and Docker containers
- Centralized logging with Grafana Alloy
- Automatic alerts with Alertmanager (Telegram notifications)
- Automated CI/CD pipeline (syntax check, dependency install, Docker build & push)
