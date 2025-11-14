# 📚 Book Management Portal

A modern, full-stack Book Management Portal built with Next.js, NestJS, Prisma, and SQLite. This application provides a comprehensive solution for managing books, user authentication, role-based access control, and a robust feedback system with API documentation and comprehensive testing.

## 📑 Table of Contents

- [Features](#-features)
- [Tech Stack](#️-tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#-getting-started)
- [Testing](#-testing)
- [API Documentation](#-api-documentation)
- [Database Schema](#️-database-schema)
- [Design Decisions](#️-design-decisions)
- [Default Credentials](#-default-credentials)
- [Environment Variables](#️-environment-variables)
- [Deployment](#-deployment)
- [License](#license)

## ✨ Features

### 🔐 Authentication & Authorization

- JWT-based authentication with secure token storage
- Role-based access control (Admin & User roles)
- Protected routes on both frontend and backend
- Automatic token refresh handling
- Secure password hashing with bcrypt

### 📖 Book Management

- **Admin**: Full CRUD operations (Create, Read, Update, Delete)
- **All Users**: Browse books with pagination and filtering
- Advanced search by title, author, or ISBN
- Detailed book information with publication dates
- Responsive card-based UI with consistent sizing
- Real-time book availability tracking

### 💬 Feedback System

- **Users**: Submit ratings (1-5 stars) and reviews on books
- **Admins**: Moderate feedback (approve/reject)
- View aggregated ratings and review counts
- Filter feedback by status (All, Pending, Approved)
- User-friendly review submission interface

### 👨‍💼 Admin Dashboard

- Moderate user reviews and feedback
- Manage complete book collection
- View comprehensive feedback statistics
- User management and role assignment
- Intuitive interface with tabs and filters

## 🛠️ Tech Stack

### Backend

- **Framework**: NestJS (TypeScript)
- **Database**: SQLite with Prisma ORM
- **Authentication**: JWT (Passport.js)
- **Validation**: class-validator, class-transformer
- **API Documentation**: Swagger/OpenAPI
- **Testing**: Jest (unit + integration tests)
- **Security**: bcrypt for password hashing

### Frontend

- **Framework**: Next.js 13+ (App Router)
- **Language**: TypeScript
- **UI Library**: Material UI (MUI)
- **State Management**: React Context API
- **Form Handling**: React Hook Form + Zod
- **HTTP Client**: Axios with interceptors
- **Styling**: MUI's sx prop, responsive design
- **Type Safety**: Full TypeScript coverage

### DevOps

- **Containerization**: Docker & Docker Compose
- **CI/CD**: GitHub Actions
- **Version Control**: Git
- **Database Migrations**: Prisma Migrate

## Project Structure

```
book-management-portal/
├── backend/                      # NestJS Backend
│   ├── prisma/
│   │   ├── schema.prisma        # Database schema
│   │   ├── migrations/          # Database migrations
│   │   ├── seed.ts              # Database seeding
│   │   └── dev.db               # SQLite database (dev)
│   ├── src/
│   │   ├── auth/                # Authentication module
│   │   │   ├── dto/             # Data Transfer Objects
│   │   │   ├── __tests__/       # Unit & integration tests
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── jwt.strategy.ts
│   │   │   ├── jwt-auth.guard.ts
│   │   │   ├── roles.decorator.ts
│   │   │   └── roles.guard.ts
│   │   ├── books/               # Books module
│   │   │   ├── dto/
│   │   │   ├── __tests__/
│   │   │   ├── books.controller.ts
│   │   │   └── books.service.ts
│   │   ├── feedback/            # Feedback module
│   │   │   ├── dto/
│   │   │   ├── __tests__/
│   │   │   ├── feedback.controller.ts
│   │   │   └── feedback.service.ts
│   │   ├── users/               # Users module
│   │   │   ├── dto/
│   │   │   ├── __tests__/
│   │   │   ├── users.controller.ts
│   │   │   └── users.service.ts
│   │   ├── common/              # Shared utilities
│   │   │   └── prisma/          # Prisma service
│   │   ├── app.module.ts        # Root module
│   │   └── main.ts              # Application entry
│   ├── Dockerfile               # Backend container
│   ├── .dockerignore
│   ├── package.json
│   └── tsconfig.json
│
├── frontend/                     # Next.js Frontend
│   ├── src/
│   │   ├── app/                 # App Router pages
│   │   │   ├── auth/
│   │   │   │   ├── login/       # Login page
│   │   │   │   └── signup/      # Signup page
│   │   │   ├── books/
│   │   │   │   ├── page.tsx     # Books listing
│   │   │   │   ├── new/         # Add book (Admin)
│   │   │   │   └── [id]/
│   │   │   │       ├── page.tsx          # Book details
│   │   │   │       ├── edit/             # Edit book (Admin)
│   │   │   │       └── feedback/         # Submit review
│   │   │   ├── admin/
│   │   │   │   └── feedback/    # Moderate reviews (Admin)
│   │   │   ├── page.tsx         # Landing page
│   │   │   ├── layout.tsx       # Root layout
│   │   │   ├── globals.css
│   │   │   └── providers.tsx    # Theme & Auth providers
│   │   ├── components/
│   │   │   └── DashboardLayout.tsx  # Sidebar layout
│   │   ├── hooks/
│   │   │   └── useAuth.tsx      # Auth context & hook
│   │   └── lib/
│   │       ├── api.ts           # Axios instance
│   │       └── auth.ts          # Auth utilities
│   ├── Dockerfile               # Frontend container
│   ├── .dockerignore
│   ├── next.config.ts
│   ├── package.json
│   └── tsconfig.json
│
├── docker-compose.yml           # Container orchestration
├── env.example                  # Environment template
└── README.md                    # This file
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18 or higher
- **npm** or **yarn**
- **Docker** & **Docker Compose** (for containerized setup)
- **Git** (for cloning the repository)

### Option 1: Docker Setup (Recommended)

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd book-management-portal
   ```

2. **Set up environment variables**

   ```bash
   cp env.example .env
   ```

3. **Build and run containers**

   ```bash
   docker-compose build
   docker-compose up -d
   ```

4. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:3001
   - Swagger Docs: http://localhost:3001/api

5. **Stop containers**
   ```bash
   docker-compose down
   ```

### Option 2: Local Development

#### Backend Setup

1. **Navigate to backend directory**

   ```bash
   cd backend
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Set up environment variables**

   ```bash
   cp ../env.example .env
   ```

4. **Set up database**

   ```bash
   npx prisma generate
   npx prisma migrate deploy
   npx prisma db seed
   ```

5. **Start development server**

   ```bash
   npm run start:dev
   ```

   Backend will be available at http://localhost:3001

#### Frontend Setup

1. **Open a new terminal and navigate to frontend**

   ```bash
   cd frontend
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Set up environment variables**

   ```bash
   # Create .env.local file
   echo 'NEXT_PUBLIC_API_URL=http://localhost:3001' > .env.local
   ```

4. **Start development server**

   ```bash
   npm run dev
   ```

   Frontend will be available at http://localhost:3000

## 🧪 Testing

### Backend Tests

```bash
cd backend

# Run all tests (unit + integration)
npm run test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:cov
```

### Test Structure

- **Unit Tests**: Test services and controllers in isolation with mocked dependencies
- **Integration Tests**: Test component interactions with real database
- **Test Coverage**: Comprehensive coverage for all modules

Example test files:

- `src/auth/__tests__/auth.service.spec.ts` - Unit tests
- `src/auth/__tests__/auth.integration.spec.ts` - Integration tests

## 📖 API Documentation

The backend API is fully documented using Swagger/OpenAPI. All endpoints include request/response schemas, authentication requirements, and example payloads.

**Access Swagger UI**: http://localhost:3001/api

### 🔑 Key Endpoints

#### Authentication

- `POST /auth/signup` - Register new user
- `POST /auth/login` - Login and get JWT token

#### Books

- `GET /books` - List books (paginated)
- `GET /books/:id` - Get book details
- `POST /books` - Create book (Admin only)
- `PATCH /books/:id` - Update book (Admin only)
- `DELETE /books/:id` - Delete book (Admin only)

#### Feedback

- `GET /feedback` - List all feedback (Admin only)
- `GET /feedback/book/:bookId` - Get feedback for a book
- `POST /feedback` - Submit feedback (Authenticated)
- `PATCH /feedback/:id` - Update feedback approval (Admin only)
- `DELETE /feedback/:id` - Delete feedback (Admin only)

#### Users

- `GET /users/me` - Get current user profile
- `GET /users` - List users (Admin only)
- `PATCH /users/:id/role` - Update user role (Admin only)

## 🗄️ Database Schema

The application uses SQLite with Prisma ORM for database management. The schema includes the following models:

### Models

**User**

- `id` - Unique identifier
- `name` - User's full name
- `email` - Unique email address
- `password` - Hashed password (bcrypt)
- `roleId` - Foreign key to Role table
- `createdAt`, `updatedAt` - Timestamps

**Role**

- `id` - Unique identifier
- `name` - Role name (USER, ADMIN)

**Book**

- `id` - Unique identifier
- `title` - Book title
- `author` - Author name
- `isbn` - International Standard Book Number
- `description` - Book description
- `publishedAt` - Publication date
- `createdAt`, `updatedAt` - Timestamps

**Feedback**

- `id` - Unique identifier
- `rating` - Rating from 1 to 5 stars
- `comment` - Review comment text
- `userId` - Foreign key to User table
- `bookId` - Foreign key to Book table
- `isApproved` - Approval status (boolean)
- `createdAt`, `updatedAt` - Timestamps

## 🏗️ Design Decisions

### Architecture

**Modular Design**: Backend follows NestJS module pattern for clear separation of concerns and maintainability.

**JWT Authentication**: Stateless authentication with role-based guards for scalability and performance.

**Repository Pattern**: Prisma ORM provides a clean data access layer with type-safe queries.

**API-First**: RESTful API design with Swagger documentation for easy integration and testing.

**Type Safety**: Full TypeScript implementation ensures compile-time error detection.

### Frontend

**App Router**: Next.js 13+ App Router for modern routing, layouts, and server components.

**Component Architecture**: Reusable components with consistent styling via Material UI.

**Context API**: Simple global state management for authentication without external dependencies.

**Form Validation**: Zod schemas ensure type-safe form validation on both client and server.

**Responsive Design**: Mobile-first approach with MUI breakpoints for optimal user experience.

### Testing

**Co-located Tests**: Tests live next to the code they test for easy maintenance and discovery.

**Test Pyramid**: Focus on unit tests, with integration tests for critical flows and edge cases.

**Real Database**: Integration tests use SQLite for realistic scenarios and data validation.

**Test Coverage**: Comprehensive test coverage ensures reliability and prevents regressions.

### DevOps

**Environment Variables**: Centralized configuration via .env files for different environments.

**Docker**: Containerized setup ensures consistent development and deployment environments.

**Git Hygiene**: Clear commit messages with conventional format for better project history.

## 🔑 Default Credentials

After seeding the database, you can login with the following test accounts:

**Admin User:**

- **Email**: admin@example.com
- **Password**: Admin123!
- **Role**: Administrator (full access)

**Regular User:**

- **Email**: user@example.com
- **Password**: User123!
- **Role**: User (limited access)

## ⚙️ Environment Variables

See `env.example` for all required environment variables. Copy this file to create your local `.env` configuration.

### Backend (.env in backend/)

```env
DATABASE_URL="file:./dev.db"
JWT_SECRET="your-super-secret-jwt-key"
JWT_EXPIRES_IN="7d"
PORT=3001
NODE_ENV="development"
```

**Important**: Change `JWT_SECRET` to a strong, random string in production environments.

### Frontend (.env.local in frontend/)

```env
NEXT_PUBLIC_API_URL="http://localhost:3001"
```

**Note**: Update `NEXT_PUBLIC_API_URL` to match your backend API URL in production.

## 🚢 Deployment

### CI/CD Pipeline

The project includes a GitHub Actions CI/CD pipeline that:
- Automatically runs tests on pull requests and pushes
- Builds and validates both frontend and backend
- Ensures code quality with linting and type checking
- Provides automated deployment capabilities
- Validates Docker builds before deployment

### Docker Deployment

The application is containerized and ready for deployment. Use `docker-compose` for easy orchestration:

```bash
docker-compose up -d
```

For production deployments, ensure all environment variables are properly configured and use secure secrets management.

## License

This project is licensed under the MIT License.
