# CloudTask ☁️

**A Full-Stack Task Management Application**

CloudTask is a web-based task management application designed to help users organize, manage, and track their daily tasks through a clean and intuitive interface.

Built using modern web technologies, the project demonstrates full-stack development, REST API integration, authentication, database management, and cloud technology exploration.

## ✨ Features

- **User Authentication** – User registration and login.
- **Email Verification** – OTP-based email verification during account registration.
- **Task Management** – Create, view, update, and delete tasks.
- **User-Specific Tasks** – Each user can manage their own tasks.
- **Secure Authentication** – JWT-based authentication for protected API endpoints.
- **Database Integration** – MongoDB for persistent data storage.
- **Responsive Interface** – User-friendly application interface.

## 🛠️ Technology Stack

### Frontend
- React.js
- Vite
- JavaScript
- CSS

### Backend
- Node.js
- Express.js
- REST API
- JSON Web Tokens (JWT)
- Nodemailer

### Database
- MongoDB
- MongoDB Atlas

### Cloud & Development
- Amazon Web Services (AWS)
- Amazon Cognito (authentication integration exploration)
- Git and GitHub
- Visual Studio Code

## 🏗️ Project Structure

```text
cloudtask/
├── backend/
│   ├── server.js
│   ├── routes/
│   ├── models/
│   └── ...
├── public/
├── src/
│   ├── components/
│   ├── assets/
│   ├── App.jsx
│   └── main.jsx
├── .gitignore
├── package.json
└── README.md
```

*The directory structure may evolve as the project develops.*

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB Atlas account or local MongoDB installation
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Macki099/cloudtask.git
cd cloudtask
```

### 2. Install frontend dependencies

```bash
npm install
```

### 3. Install backend dependencies

```bash
cd backend
npm install
```

### 4. Configure environment variables

Create a `.env` file inside the `backend` directory.

Example configuration:

```env
PORT=4000
CLIENT_ORIGIN=http://localhost:5173

MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_gmail_app_password
MAIL_FROM=your_email@gmail.com
```

**Important:** Replace the placeholder values with your own credentials. Never commit `.env` files or expose passwords, API keys, or authentication secrets.

### 5. Start the backend

From the `backend` directory:

```bash
npm start
```

Use the appropriate development script if your backend is configured differently.

### 6. Start the frontend

Open another terminal in the project root:

```bash
npm run dev
```

Open the local development URL provided by Vite, typically:

```text
http://localhost:5173
```

## 🔐 Security Considerations

CloudTask uses authentication mechanisms and environment-based configuration to protect application resources.

- Sensitive credentials are stored in environment variables.
- Protected API endpoints require valid authentication.
- Task operations are restricted to their respective owners.
- Passwords should never be stored in plaintext.
- Environment files are excluded from version control.

## 🎯 Project Goals

CloudTask is an ongoing personal development project focused on strengthening practical skills in:

- Full-stack web application development.
- RESTful API development and integration.
- Authentication and authorization.
- Database design and management.
- AWS cloud services and architecture.
- Application security and deployment.

## 🗺️ Future Improvements

- [ ] Complete AWS Cognito authentication integration.
- [ ] Improve email verification and account recovery.
- [ ] Deploy the application using AWS services.
- [ ] Implement cloud-based infrastructure.
- [ ] Add task deadlines, priorities, and filtering.
- [ ] Improve automated testing and error handling.
- [ ] Implement CI/CD automation.

## 👨‍💻 Author

**Miguel Salvador M. Mayor**

Computer Engineering Graduate | Aspiring Cloud Engineer

- GitHub: [@Macki099](https://github.com/Macki099)
- LinkedIn: [Miguel Salvador Mayor](https://www.linkedin.com/in/miguel-salvador-mayor/)

---

*CloudTask is a personal learning and development project. Features and implementation may change as development progresses.*
