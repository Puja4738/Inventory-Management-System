# Inventory & Order Management System

A full-stack Inventory & Order Management System built with React, FastAPI, PostgreSQL, and Docker.

## Frontend URL :- https://full-stack-inventory-order-manageme-five.vercel.app

## Backend URL :- https://full-stack-inventory-order-management.onrender.com

## Backend Docker Hub Image Link :- https://hub.docker.com/r/rajansi7488/inventory-system-backend

## Features

### Product Management

* Add new products
* Edit product details
* Delete products
* Track stock quantity
* Low stock alerts

### Customer Management

* Add customers
* Delete customers
* Manage customer information

### Order Management

* Create orders
* Automatic inventory deduction
* Delete orders
* Automatic inventory restoration

### Dashboard Analytics

* Total Products
* Total Customers
* Total Orders
* Total Revenue
* Total Inventory Value
* Low Stock Products Overview

## Tech Stack

### Frontend

* React.js
* Vite
* Tailwind CSS
* Axios
* React Hot Toast

### Backend

* FastAPI
* SQLAlchemy
* Pydantic

### Database

* PostgreSQL

### DevOps

* Docker
* Docker Compose

## Project Structure

```bash
Inventory-System/
├── backend/
│   ├── app/
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   ├── package.json
│   └── Dockerfile
│
├── docker-compose.yml
├── .env
└── README.md
```

## Installation

### Clone Repository

```bash
git clone <https://github.com/rajan7488/Full-stack-Inventory-Order-Management>
cd Inventory-System
```

### Run with Docker

```bash
docker compose up --build
```

### Access Application

Frontend:

```bash
http://localhost:5173
```

Backend API:

```bash
http://localhost:8000
```

Swagger Documentation:

```bash
http://localhost:8000/docs
```

## Database Configuration

Environment Variables:

```env
DATABASE_URL=postgresql://postgres:password@db:5432/inventory_db
POSTGRES_DB=inventory_db
POSTGRES_USER=postgres
POSTGRES_PASSWORD=password
```

## Key Functionalities

### Inventory Control

* Real-time stock tracking
* Automatic quantity deduction when orders are placed
* Automatic quantity restoration when orders are deleted

### Business Insights

* Revenue tracking
* Inventory valuation
* Low stock monitoring

## Future Enhancements

* User Authentication & Authorization
* Sales Reports Export (PDF/Excel)
* Advanced Analytics Dashboard
* Role-Based Access Control
* Email Notifications
* AI-powered Inventory Forecasting

## Author

Rajan Kumar

Full Stack Developer
