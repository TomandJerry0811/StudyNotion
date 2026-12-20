# StudyNotion – Online Learning Platform

## 1. Project Overview

**StudyNotion** is a full-stack EdTech platform designed to provide an interactive online learning environment for students and instructors. It enables instructors to create and manage courses while allowing students to explore courses, enroll in learning programs, and access educational content.

The platform aims to simplify online education by bringing course management, student engagement, and learning resources together in one place.

- **GitHub Repository:** https://github.com/TomandJerry0811/StudyNotion
- **Live Demo:** https://study-notion-seven-ashy.vercel.app/

## 2. Features and Functionality

- **User Authentication:** User registration, login, and authentication.
- **Course Management:** Create, update, and manage courses.
- **Student Dashboard:** Access enrolled courses and learning-related information.
- **Instructor Dashboard:** Manage courses and instructor-related activities.
- **Media Management:** Upload and manage media using Cloudinary.
- **Payment Integration:** Razorpay integration for payment processing.
- **Email Services:** Email communication and OTP-related functionality.
- **Course Reviews:** Rating and feedback functionality.
- **Responsive UI:** User-friendly interface designed for different screen sizes.
- **State Management:** Centralized application state using Redux Toolkit.

## 3. Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Styling | Tailwind CSS |
| State Management | Redux Toolkit |
| API Communication | Axios |
| Authentication | JWT, bcrypt |
| Media Storage | Cloudinary |
| Payment Gateway | Razorpay |
| Email Services | Nodemailer |
| Form Management | React Hook Form |
| Data Visualization | Chart.js |
| Routing | React Router |

## 4. Application Architecture

StudyNotion follows a client-server architecture based on the MERN stack.

```text
                    STUDYNOTION
                         |
          +--------------+--------------+
          |                             |
      FRONTEND                       BACKEND
      React.js                   Node.js + Express
          |                             |
    Redux Toolkit                  REST APIs
          |                             |
    React Router                 Controllers
          |                             |
    Axios API Calls              Middleware
          |                             |
          +--------------+--------------+
                         |
                      DATABASE
                      MongoDB
                         |
              +----------+----------+
              |          |          |
          Cloudinary  Razorpay  Nodemailer
```

**Architecture Components:**

- **Frontend:** Handles user interaction, navigation, course browsing, and dashboards.
- **Backend:** Handles API requests, authentication, business logic, and application services.
- **Database:** MongoDB stores application data.
- **External Services:** Cloudinary handles media storage, Razorpay supports payments, and Nodemailer handles email communication.

## 5. Setup and Installation

### Prerequisites

Make sure the following tools are installed:

- Node.js
- npm
- MongoDB or MongoDB Atlas account
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/TomandJerry0811/StudyNotion.git
```

### Step 2: Navigate to the Project Directory

```bash
cd StudyNotion
```

### Step 3: Install Frontend Dependencies

```bash
npm install
```

### Step 4: Install Backend Dependencies

```bash
cd Backend
npm install
cd ..
```

### Step 5: Configure Environment Variables

Create a `.env` file inside the `Backend` directory and configure the environment variables required by the application.

Typical configuration includes:

```env
MONGODB_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLOUD_NAME=your_cloudinary_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
RAZORPAY_KEY=your_razorpay_key
RAZORPAY_SECRET=your_razorpay_secret
MAIL_HOST=your_mail_host
MAIL_USER=your_email
MAIL_PASS=your_email_password
```

**Note:** Use the exact variable names expected by your source code. Never expose actual credentials in the repository.

## 6. Running the Application

### Run Frontend and Backend Together

From the root directory:

```bash
npm run dev
```

### Run Frontend Separately

```bash
npm start
```

### Run Backend Separately

```bash
cd Backend
npm run dev
```

Once the application starts, open the frontend URL displayed in the terminal. The default Create React App URL is:

```text
http://localhost:3000
```

## 7. AI Development Experience – Code0

During the development of StudyNotion, AI-assisted development with Code0 helped support the software development workflow.

Code0 was used to assist with understanding implementation requirements, exploring solutions, improving code structure, and troubleshooting development issues.

AI-generated suggestions were reviewed and adapted before integration to ensure that the implementation aligned with the project's requirements.

This experience provided practical exposure to AI-assisted software development and demonstrated how AI tools can support developer productivity, problem-solving, and code quality.

## 8. Specific Tasks Performed Using Code0

The following are examples of development activities supported by AI assistance:

1. **Frontend Development:** Assisted with React component development, UI structure, and interface improvements.
2. **Backend API Development:** Explored Express.js route structures, controller logic, and API implementation.
3. **Authentication:** Assisted in understanding JWT-based authentication and related implementation logic.
4. **Debugging:** Helped analyze error messages, identify potential issues, and explore possible fixes.
5. **Code Optimization:** Explored improvements in code readability, component organization, and maintainability.

## 9. Learning Outcomes

Working on StudyNotion provided practical experience in:

- Full-stack web application development.
- Building RESTful APIs using Node.js and Express.js.
- Database management using MongoDB.
- Frontend development using React.js.
- Authentication and application security concepts.
- Third-party service and payment gateway integration.
- Working with AI-assisted development tools.

---

**Developed as a full-stack EdTech project using the MERN stack.**
