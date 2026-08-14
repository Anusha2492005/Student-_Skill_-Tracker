# SkillTrack - Student Skill Tracker

A comprehensive full-stack web application designed to track and manage student skills, assignments, certificates, and academic progress. Built with React and Node.js, this platform supports multiple user roles: Students, Teachers, and Administrators with real-time collaboration features.

---

## 🎯 Features Overview

### 👨‍🎓 Student Features
- **Dashboard** - Personal overview and academic progress tracking
- **Skill Profile** - Track acquired skills with proficiency levels
- **Assignments** - Submit work and track grading status in real-time
- **Certificates** - View achievements with AI-powered skill extraction
- **Chat** - Direct communication with teachers via Socket.IO
- **Resume Builder** - Generate PDF resumes from extracted skills
- **AI Mascot** - Personalized chatbot guidance

### 👨‍🏫 Teacher Features
- **Class Management** - Manage student roster and assignments
- **Assignment Creation** - Create and distribute assignments
- **Grading Dashboard** - Review and grade submissions efficiently
- **Real-time Chat** - Communicate with students instantly
- **Progress Analytics** - Monitor individual student development
- **Class Overview** - Statistics and performance insights

### 👨‍💼 Admin Features
- **User Management** - Complete control over students, teachers, and admins
- **Student Directory** - View and filter all student records
- **System Analytics** - Monitor platform usage and statistics
- **Role Management** - Assign and manage user permissions
- **Audit Trail** - Track system activities

---

## 🛠️ Technology Stack

### Backend
- **Node.js** - JavaScript runtime with ES Modules
- **Express.js** - Web framework (v4.x)
- **MongoDB** - NoSQL database with Mongoose ODM
- **JWT** - Authentication (stored in httpOnly cookies)
- **Socket.IO** - Real-time bidirectional communication
- **Security**: Helmet.js, bcryptjs, CORS, express-rate-limit
- **AI**: Google Generative AI (Gemini API)
- **File Processing**: Multer, pdf-parse, Tesseract.js, PDFKit
- **Utilities**: morgan, cookie-parser, dotenv

### Frontend
- **React** - UI library (v18)
- **Vite** - Build tool and dev server (v7.x)
- **React Router** - Client-side routing (v6)
- **Socket.IO Client** - Real-time communication
- **CSS3** - Responsive design

---

## 📁 Project Architecture

```
skill-tracer-main/
├── backend/
│   ├── src/
│   │   ├── app.js                          # Express configuration
│   │   ├── server.js                       # Server entry point
│   │   ├── controllers/
│   │   │   ├── admin.controller.js         # Admin operations
│   │   │   ├── assignment.controller.js    # Assignment management
│   │   │   ├── auth.controller.js          # Authentication logic
│   │   │   ├── certificate.controller.js   # Certificate operations
│   │   │   ├── chat.controller.js          # Chat messaging
│   │   │   ├── mascot.controller.js        # AI chatbot
│   │   │   ├── resume.controller.js        # PDF generation
│   │   │   ├── student.controller.js       # Student profile
│   │   │   └── teacher.controller.js       # Teacher operations
│   │   ├── models/
│   │   │   ├── User.js                     # User schema
│   │   │   ├── Assignment.js               # Assignment schema
│   │   │   ├── Certificate.js              # Certificate schema
│   │   │   ├── Chat.js                     # Chat schema
│   │   │   ├── MascotConversation.js       # AI conversations
│   │   │   ├── SkillProfile.js             # Skills schema
│   │   │   └── Submission.js               # Submission schema
│   │   ├── routes/
│   │   │   ├── auth.routes.js
│   │   │   ├── student.routes.js
│   │   │   ├── teacher.routes.js
│   │   │   ├── admin.routes.js
│   │   │   ├── assignment.routes.js
│   │   │   ├── chat.routes.js
│   │   │   ├── certificate.routes.js
│   │   │   ├── mascot.routes.js
│   │   │   ├── resume.routes.js
│   │   │   └── directory.routes.js
│   │   ├── middleware/
│   │   │   ├── auth.js                     # JWT verification
│   │   │   └── error.js                    # Error handling
│   │   ├── services/
│   │   │   └── ai.service.js               # Gemini integration
│   │   ├── sockets/
│   │   │   └── chat.js                     # WebSocket handlers
│   │   └── utils/
│   │       ├── db.js                       # Database connection
│   │       └── ensureDirs.js               # Directory management
│   ├── backend/uploads/
│   │   ├── certificates/                   # Certificate storage
│   │   └── submissions/                    # Submission storage
│   ├── package.json
│   ├── server.js
│   └── env.sample
│
├── frontend/
│   ├── src/
│   │   ├── main.jsx                        # React entry
│   │   ├── App.jsx                         # Main router
│   │   ├── styles.css                      # Global styles
│   │   ├── components/
│   │   │   └── MascotChat.jsx              # AI chat widget
│   │   ├── layouts/
│   │   │   ├── AdminLayout.jsx
│   │   │   ├── StudentLayout.jsx
│   │   │   └── TeacherLayout.jsx
│   │   ├── lib/
│   │   │   └── api.js                      # API client
│   │   ├── pages/
│   │   │   ├── Landing.jsx
│   │   │   ├── auth/
│   │   │   │   ├── LoginStudent.jsx
│   │   │   │   ├── LoginTeacher.jsx
│   │   │   │   ├── LoginAdmin.jsx
│   │   │   │   └── SignupStudent.jsx
│   │   │   ├── admin/
│   │   │   │   ├── AdminDashboard.jsx
│   │   │   │   ├── AdminStudents.jsx
│   │   │   │   ├── AdminTeachers.jsx
│   │   │   │   ├── AdminOverview.jsx
│   │   │   │   └── AdminStudentDetail.jsx
│   │   │   ├── student/
│   │   │   │   ├── StudentDashboard.jsx
│   │   │   │   ├── StudentAssignments.jsx
│   │   │   │   ├── StudentCertificates.jsx
│   │   │   │   ├── StudentChat.jsx
│   │   │   │   ├── StudentSkills.jsx
│   │   │   │   ├── StudentProfile.jsx
│   │   │   │   └── StudentOverview.jsx
│   │   │   └── teacher/
│   │   │       ├── TeacherDashboard.jsx
│   │   │       ├── TeacherAssignments.jsx
│   │   │       ├── TeacherChat.jsx
│   │   │       └── TeacherOverview.jsx
│   │   └── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── env.sample
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** v14.0.0 or higher
- **MongoDB** (local or MongoDB Atlas cloud)
- **npm** or **yarn**
- **Google Generative AI API Key** (optional, fallback available)

### Step 1: Backend Setup

```bash
cd backend
npm install
```

Create `.env` file from template:
```bash
copy env.sample .env
```

Configure `.env` variables:
```plaintext
# Database
MONGO_URI=mongodb://localhost:27017
MONGO_DB=student_profile_tracer

# Authentication
JWT_SECRET=your_super_secret_jwt_key_here

# AI Integration (optional)
GEMINI_API_KEY=your_google_generative_ai_api_key

# Admin Credentials
ADMIN_USER=admin@skilltrack.com
ADMIN_PASS=your_admin_password

# Server
FRONTEND_ORIGIN=http://localhost:5173
PORT=5000
```

Run backend:
```bash
npm run dev      # Development (with hot reload)
npm run start    # Production
```

**Backend URL**: http://localhost:5000

### Step 2: Frontend Setup

```bash
cd frontend
npm install
```

Create `.env` file (optional):
```bash
copy env.sample .env
```

Configure if needed:
```plaintext
VITE_API_BASE=http://localhost:5000
VITE_SOCKET_URL=http://localhost:5000
```

Run frontend:
```bash
npm run dev      # Development (with hot reload)
```

**Frontend URL**: http://localhost:5173

### Production Build

**Backend**:
```bash
cd backend
npm run start
```

**Frontend**:
```bash
cd frontend
npm run build    # Creates optimized build in dist/
npm run preview  # Preview production build
```

---

## 📚 API Reference

### Authentication Routes (`/api/auth`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/student/signup` | Register new student |
| POST | `/student/login` | Student login |
| POST | `/teacher/login` | Teacher login |
| POST | `/admin/login` | Admin login |
| GET | `/me` | Get current user |
| POST | `/logout` | Logout user |

### Student Routes (`/api/students`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/me` | Get current student profile |
| PUT | `/:id` | Update student profile |
| GET | `/:id/skills` | Get skill profile |
| GET | `/:id/assignments` | Get assignments |

### Teacher Routes (`/api/teachers`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/:id` | Get teacher profile |
| GET | `/assignments` | Get teacher's assignments |
| POST | `/assignments` | Create assignment |

### Admin Routes (`/api/admin`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/students` | List all students |
| GET | `/teachers` | List all teachers |
| PUT | `/users/:id` | Update user |
| DELETE | `/users/:id` | Delete user |
| GET | `/stats` | System statistics |

### Assignment Routes (`/api/assignments`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | List assignments |
| POST | `/` | Create assignment (teacher) |
| POST | `/:id/submit` | Submit assignment |
| GET | `/:id/submissions` | Get submissions |
| POST | `/:id/submissions/:subId/grade` | Grade submission |

### Certificate Routes (`/api/certificates`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/:studentId` | Get certificates |
| POST | `/upload` | Upload certificate |
| POST | `/:id/extract` | Extract text (AI) |
| DELETE | `/:id` | Delete certificate |

### Chat Routes (`/api/chat`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/:peerId` | Get chat history |
| POST | `/:peerId/send` | Send message |

### Other Routes
| Route | Method | Purpose |
|-------|--------|---------|
| `/api/resume/generate` | POST | Generate PDF resume |
| `/api/mascot/chat` | POST | AI mascot chat |
| `/api/directory/search` | GET | Search users |

---

## 🔐 Security Implementation

### Authentication
- ✅ **JWT-based auth** with httpOnly cookies (XSS protection)
- ✅ **Password hashing** using bcryptjs (10 salt rounds)
- ✅ **Role-Based Access Control** (RBAC) - STUDENT, TEACHER, ADMIN
- ✅ **Token expiration** - configure in backend

### Security Headers
- ✅ **Helmet.js** - Secure HTTP headers
- ✅ **CORS** - Configured for frontend origin only
- ✅ **Rate Limiting** - 1000 requests per 15 minutes
- ✅ **Input Validation** - Server-side validation on all endpoints

### Login Methods
- **Student**: `registrationNumber` + `password`
- **Teacher**: `teacherId` + `password`
- **Admin**: `ADMIN_USER` + `ADMIN_PASS` (from .env)

---

## 📊 Database Models

### User Model
```javascript
{
  role: String,                      // STUDENT | TEACHER | ADMIN
  name: String (required),
  email: String (unique, required),
  phone: String,
  passwordHash: String (required),
  
  // Student-specific
  registrationNumber: String (unique),
  course: String,
  branch: String,                    // CSE, Civil, Mech, etc.
  section: String,
  
  // Teacher-specific
  teacherId: String (unique),
  subject: String,
  
  timestamps: true
}
```

### Assignment Model
```javascript
{
  title: String (required),
  description: String,
  createdBy: ObjectId (Teacher reference),
  deadline: Date,
  submissions: [ObjectId],
  timestamps: true
}
```

### Certificate Model
```javascript
{
  studentId: ObjectId (required),
  title: String,
  fileUrl: String (path to uploaded file),
  issuedDate: Date,
  extractedText: String (AI-extracted),
  skills: [String] (extracted skills)
}
```

### SkillProfile Model
```javascript
{
  studentId: ObjectId (unique),
  skills: [{
    name: String,
    proficiency: String,             // Beginner | Intermediate | Advanced
    endorsements: Number
  }]
}
```

### Chat Model
```javascript
{
  senderId: ObjectId (required),
  recipientId: ObjectId (required),
  message: String (required),
  createdAt: Date
}
```

---

## 🤖 AI Features

### Google Generative AI (Gemini) Integration

**Features**:
- Skill extraction from certificates
- Job role recommendations
- Personalized learning guidance
- Resume enhancement suggestions

**Configuration**:
```env
GEMINI_API_KEY=your_google_api_key
```

**Fallback**: All features gracefully degrade if API key is missing.

---

## 📁 File Management

### Upload Configuration
- **Max File Size**: 10MB
- **Supported Formats**: JPG, PNG, GIF, PDF

### Storage Locations
- **Certificates**: `backend/uploads/certificates/`
- **Submissions**: `backend/uploads/submissions/`

### File Processing
- **OCR**: Tesseract.js (text extraction from images)
- **PDF Processing**: pdf-parse (read PDF content)
- **PDF Generation**: PDFKit (create resume PDFs)

---

## 🔄 Real-time Features

### Socket.IO Integration
- **Real-time Chat**: Instant message delivery
- **Live Notifications**: Assignment updates, grades
- **Online Status**: See who's active
- **Broadcast Events**: Announce new assignments

Example:
```javascript
// Client
import { io } from 'socket.io-client';
const socket = io(process.env.VITE_SOCKET_URL);

socket.emit('chat:message', { recipientId, message });
socket.on('chat:receive', (data) => console.log(data));
```

---

## 🎓 Frontend Routes

| Route | Purpose |
|-------|---------|
| `/` | Landing page |
| `/auth/student/login` | Student login |
| `/auth/student/signup` | Student registration |
| `/auth/teacher/login` | Teacher login |
| `/auth/admin/login` | Admin login |
| `/student/*` | Student dashboard & pages |
| `/teacher/*` | Teacher dashboard & pages |
| `/admin/*` | Admin dashboard & pages |

---

## 🐛 Error Handling

- **Global Error Middleware**: Catches all exceptions
- **Descriptive Messages**: User-friendly error responses
- **HTTP Status Codes**: Proper status code usage
- **Logging**: Morgan middleware for request logging

---

## 📈 Performance Optimization

- **Vite**: Ultra-fast HMR (Hot Module Replacement) in development
- **Database Indexing**: Optimized Mongoose schemas
- **Caching**: Can be extended with Redis
- **Gzip Compression**: Enabled by default
- **CDN-Ready**: Build artifacts optimized for distribution

---

## 🤝 Contributing

1. **Fork** the repository
2. **Create feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit changes**: `git commit -m 'Add amazing feature'`
4. **Push to branch**: `git push origin feature/amazing-feature`
5. **Open Pull Request**

### Code Standards
- Use ES6+ JavaScript
- Follow existing code patterns
- Add comments for complex logic
- Test features before submitting

---

## 📄 License

MIT License - See LICENSE file for details

---

## 👨‍💻 Author

**Anusha2492005**  
GitHub: https://github.com/Anusha2492005

---

## 📧 Support & Issues

- 🐛 **Report Bugs**: GitHub Issues
- ✨ **Feature Requests**: GitHub Issues
- 💬 **Questions**: GitHub Discussions
- 📝 **Documentation**: Check Wiki

---

## 🔗 Useful Resources

- [MongoDB Documentation](https://docs.mongodb.com/)
- [Express.js Guide](https://expressjs.com/)
- [React Docs](https://react.dev/)
- [Socket.IO Documentation](https://socket.io/docs/)
- [Google Generative AI](https://ai.google.dev/)
- [Vite Documentation](https://vitejs.dev/)

---

## 🎉 Acknowledgments

- Express.js and Node.js community
- React team for excellent library
- MongoDB for reliable database
- Google AI for Gemini API
- All contributors and users

---

**Built with ❤️ for Educational Excellence**

*Last Updated: November 2025*
- /student, /teacher, /admin

Notes
- If GEMINI_API_KEY is missing, pleaAI features use safe fallbacks.
- Ensure MongoDB is running. Update MONGO_URI if remote cluster.
- To use sockets from the browser, update VITE_SOCKET_URL if backend isn’t on localhost:5000.


