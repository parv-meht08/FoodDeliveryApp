# Food Delivery App

A full-stack food delivery platform with separate admin, frontend, and backend applications.

## Features

- User authentication (sign up, login)
- Browse and filter menu items
- Add/remove items to cart
- Place orders and track order status
- Admin dashboard for managing food items and orders
- Stripe payment integration

## Folder Structure

```
admin/      # Admin dashboard (React + Vite)
frontend/   # User-facing frontend (React + Vite)
backend/    # Node.js/Express backend API
```

## Tech Stack

- **Frontend/Admin:** React, Vite, Axios, React Router
- **Backend:** Node.js, Express, MongoDB, Mongoose, Stripe
- **Styling:** CSS
- **Authentication:** JWT
- **File Uploads:** Multer

## Getting Started

### Backend

1. Install dependencies:
   ```sh
   cd backend
   npm install
   ```
2. Set up `.env` with your secrets.
3. Start server:
   ```sh
   npm run server
   ```

### Frontend

1. Install dependencies:
   ```sh
   cd frontend
   npm install
   ```
2. Start development server:
   ```sh
   npm run dev
   ```

### Admin

1. Install dependencies:
   ```sh
   cd admin
   npm install
   ```
2. Start development server:
   ```sh
   npm run dev
   ```

## Deployment

- Frontend is deployed at [https://app-food-tomato.netlify.app/](https://app-food-tomato.netlify.app/)
- Backend and admin can be deployed to your preferred cloud provider.# FoodDeliveryApp
