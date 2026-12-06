# 🏋️ OPERA VF — Fitness Club Management System

A web-based management application designed to simplify the daily operations of fitness clubs and spas. OPERA VF provides a centralized platform for managing visitors, clients, subscriptions, sales, payments, and business performance.

> **Repository Notice:** This public repository contains the project's documentation and technical overview. The source code is maintained in a private repository.

## 🏗️ System Architecture

OPERA VF follows a three-tier client-server architecture. The React frontend communicates with the Laravel backend through RESTful APIs, while the backend handles business logic and database operations.

```mermaid
flowchart TB
    subgraph T1["Tier 1 — Presentation Layer"]
        UI["React 18+ Application"]
        STYLE["Tailwind CSS"]
        ROUTER["React Router"]
        CHARTS["Recharts"]
        UI --- STYLE
        UI --- ROUTER
        UI --- CHARTS
    end

    subgraph T2["Tier 2 — Application Layer"]
        API["Laravel 10 REST API"]
        AUTH["JWT Authentication"]
        ORM["Eloquent ORM"]
        API --- AUTH
        API --- ORM
    end

    subgraph T3["Tier 3 — Data Layer"]
        DB[("MySQL / PostgreSQL")]
    end

    UI <-->|"HTTP / JSON"| API
    ORM <-->|"Database Queries"| DB
```

### Architecture Overview

- **Presentation Layer:** React manages the user interface, navigation, forms, and data visualization.
- **Application Layer:** Laravel handles business logic, REST API endpoints, authentication, and data operations through Eloquent ORM.
- **Data Layer:** A relational database stores application information.

## 🚀 Main Features

### 📊 Dashboard & Analytics
- Overview of active clients, revenue, and subscriptions.
- Interactive charts for sales and subscription distribution.
- Key performance indicators (KPIs).

### 👥 Visitor Management
- Visitor registration and information management.
- Visit history, status tracking, and personal notes.
- Visitor-to-client conversion tracking.
- Statistics about visitor sources and interests.

### 👤 Client Management
- Detailed client profiles and personal information.
- History of visits, purchases, and payments.
- Notifications and reminders.

### 💳 Subscription Management
- Monthly, quarterly, and annual subscription plans.
- Subscription renewal tracking and reminders.
- Retention and subscription statistics.

### 💰 Sales & Payment Management
- Sales and payment tracking.
- Billing and transaction management.
- Financial reports and revenue monitoring.

### 📈 Reports & Analysis
- Business performance dashboards.
- Sales and subscription trends.
- Data export in PDF, Excel, and CSV formats.

## 🛠️ Technology Stack

### Frontend
- React 18+
- Tailwind CSS
- Recharts
- React Hook Form
- React Router
- Axios

### Backend
- PHP 8.1+
- Laravel 10
- Eloquent ORM
- JWT Authentication
- RESTful API

### Database
- MySQL / PostgreSQL

## 👥 Authors & Project Context

Developed during a **Technical Internship at Visual Access, Témara, Morocco (July–August 2025)**.

The project focused on the analysis, design, and development of a management system for fitness clubs and spas.

**Contributor:**
- **Abdelmoughit Mouradi** — Requirements Analysis, Detailed Design & Full-Stack Development.

## 🔒 Source Code & License

The source code is hosted in a private repository and is not publicly accessible.

This public repository is intended to present the project, its architecture, main features, and technical stack.

The project's source code and distribution terms remain subject to the conditions of the private repository.
