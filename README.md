# Ecommerce Web Application - Graduation Project

A comprehensive e-commerce web application built with modern technologies as a graduation project.

## Project Structure

This project consists of three main components:

### 1. **ecommerce-api** (Backend)
- **Framework**: Laravel (PHP)
- **Purpose**: RESTful API backend providing data and business logic
- **Features**: 
  - User authentication and authorization
  - Product management
  - Order processing
  - Payment integration
  - Admin panel APIs

### 2. **ecommerce-client-side** (Customer Frontend)
- **Framework**: Next.js (React/TypeScript)
- **Purpose**: Customer-facing e-commerce website
- **Features**:
  - Product browsing and search
  - Shopping cart functionality
  - User account management
  - Order placement and tracking
  - Responsive design

### 3. **ecommerce-back-office** (Admin Panel)
- **Framework**: Vue.js (TypeScript)
- **Purpose**: Administrative dashboard for managing the e-commerce platform
- **Features**:
  - Product inventory management
  - Order management
  - User management
  - Analytics and reporting
  - System configuration

## Tech Stack

- **Backend**: Laravel (PHP)
- **Frontend (Customer)**: Next.js, React, TypeScript
- **Frontend (Admin)**: Vue.js, TypeScript
- **Database**: MySQL/PostgreSQL (configurable)
- **Authentication**: Laravel Sanctum
- **Build Tools**: Vite, Webpack
- **Styling**: CSS, possibly Tailwind CSS

## Getting Started

### Prerequisites
- PHP 8.1+
- Node.js 18+
- Composer
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Cheasokluy/Graduation_Project.git
   cd Graduation_Project
   ```

2. **Setup Backend (Laravel API)**
   ```bash
   cd ecommerce-api
   composer install
   cp .env.example .env
   php artisan key:generate
   php artisan migrate
   php artisan serve
   ```

3. **Setup Customer Frontend (Next.js)**
   ```bash
   cd ecommerce-client-side
   npm install
   npm run dev
   ```

4. **Setup Admin Panel (Vue.js)**
   ```bash
   cd ecommerce-back-office
   npm install
   npm run dev
   ```

## Development

### Backend Development
The Laravel API provides RESTful endpoints for all e-commerce functionality. API documentation and endpoints can be found in the `routes/api.php` file.

### Frontend Development
Both frontend applications are configured with hot reloading for efficient development. They communicate with the Laravel backend through HTTP requests.

## Contributing

This is a graduation project. For any questions or suggestions, please contact the project author.

## License

This project is for educational purposes as part of a graduation project.

## Author

Cheasokluy - Graduation Project 2024/2025
