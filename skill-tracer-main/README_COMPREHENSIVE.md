# SkillTrack - Student Skill Tracker

A comprehensive full-stack web application designed to track and manage student skills, assignments, certificates, and academic progress. Built with React and Node.js, this platform supports multiple user roles: Students, Teachers, and Administrators.

## 🎯 Features

### Student Features
- **Dashboard**: View personal overview and academic progress
- **Skill Profile**: Track and manage acquired skills with proficiency levels
- **Assignments**: View, submit, and track assignment submissions with real-time updates
- **Certificates**: View earned certificates and achievements with AI-powered extraction
- **Chat**: Real-time communication with teachers via Socket.IO
- **Resume Management**: Generate PDF resumes from AI-extracted skills
- **AI Mascot**: Interactive AI-powered chatbot for personalized guidance

### Teacher Features
- **Class Management**: Manage students and view class roster
- **Assignment Management**: Create, distribute, and track assignments
- **Grading System**: View and grade student submissions with feedback
- **Chat**: Direct real-time communication with students
- **Student Progress**: Track and monitor individual student development
- **Dashboard**: Overview of class statistics and assignments

### Admin Features
- **User Management**: Manage students, teachers, and administrators
- **Student Directory**: View and manage all student records with filters
- **System Overview**: Monitor overall platform statistics and usage
- **Audit Trail**: Track user activities and changes
- **Role Management**: Control access and user permissions

## 🛠️ Tech Stack

### Backend
- **Runtime**: Node.js with ES Modules
- **Framework**: Express.js 4.x
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT with httpOnly cookies
- **Real-time Communication**: Socket.IO 4.x
- **Security**: 
  - Helmet.js (HTTP headers)
  - bcryptjs (password hashing)
  - CORS middleware
  - Rate limiting (express-rate-limit)
- **AI Integration**: Google Generative AI (Gemini)
- **File Processing**: 
  - Multer (file uploads)
  - pdf-parse (PDF reading)
  - Tesseract.js (OCR)
  - PDFKit (PDF generation)
- **Utilities**: morgan (logging), cookie-parser, dotenv

### Frontend
- **Library**: React 18
- **Build Tool**: Vite 7.x (fast development server)
- **Routing**: React Router v6
- **Real-time**: Socket.IO Client 4.x
- **Styling**: CSS3 with responsive design

## 📁 Project Structure

```
skill-tracer-main/
├── backend/
│   ├── src/
│   │   ├── app.js                    # Express app setup & middleware config
│   │   ├── server.js                 # Server initialization & startup
│   │   ├── controllers/              # Business logic & request handlers
│   │   │   ├── admin.controller.js      (user & system management)
│   │   │   ├── assignment.controller.js (assignment CRUD & grading)
│   │   │   ├── auth.controller.js       (authentication logic)
│   │   │   ├── certificate.controller.js (certificate management & AI extraction)
│   │   │   ├── chat.controller.js       (message handling)
│   │   │   ├── mascot.controller.js     (AI chatbot interactions)
│   │   │   ├── resume.controller.js     (PDF generation)
│   │   │   ├── student.controller.js    (student profile & skills)
│   │   │   └── teacher.controller.js    (teacher profile & assignments)
│   │   ├── models/                   # MongoDB schemas
│   │   │   ├── User.js                  (Students, Teachers, Admins)
│   │   │   ├── Assignment.js            (Assignment metadata)
│   │   │   ├── Certificate.js           (Student certificates)
│   │   │   ├── Chat.js                  (Chat messages)
│   │   │   ├── MascotConversation.js    (AI conversation history)
│   │   │   ├── SkillProfile.js          (Student skills & proficiency)
│   │   │   └── Submission.js            (Assignment submissions)
│   │   ├── routes/                   # API endpoint definitions
│   │   │   ├── auth.routes.js           (signup, login, logout)
│   │   │   ├── student.routes.js        (student profile & data)
│   │   │   ├── teacher.routes.js        (teacher profile & assignments)
│   │   │   ├── admin.routes.js          (admin functions)
│   │   │   ├── assignment.routes.js     (assignment management)
│   │   │   ├── chat.routes.js           (messaging endpoints)
│   │   │   ├── certificate.routes.js    (certificate endpoints)
│   │   │   ├── mascot.routes.js         (AI mascot endpoint)
│   │   │   ├── resume.routes.js         (resume generation)
│   │   │   └── directory.routes.js      (directory search)
│   │   ├── middleware/               # Express middleware
│   │   │   ├── auth.js                  (JWT verification, role checks)
│   │   │   └── error.js                 (global error handling)
│   │   ├── services/                 # Business logic services
│   │   │   └── ai.service.js            (Google Gemini integration)
│   │   ├── sockets/                  # WebSocket handlers
│   │   │   └── chat.js                  (real-time chat events)
│   │   └── utils/                    # Helper functions
│   │       ├── db.js                    (MongoDB connection)
│   │       └── ensureDirs.js            (uploads directory setup)
│   ├── backend/uploads/              # File storage directories
│   │   ├── certificates/                (uploaded certificate images/PDFs)
│   │   └── submissions/                 (student assignment submissions)
│   ├── package.json                  # Dependencies & scripts
│   ├── server.js                     # Main backend entry point
│   └── env.sample                    # Environment variables template
│
├── frontend/
│   ├── src/
│   │   ├── main.jsx                  # React DOM render entry
│   │   ├── App.jsx                   # Main component & routing
│   │   ├── styles.css                # Global CSS styles
│   │   ├── components/               # Reusable React components
│   │   │   └── MascotChat.jsx           (AI mascot chat widget)
│   │   ├── layouts/                  # Layout wrapper components
│   │   │   ├── AdminLayout.jsx          (admin page wrapper)
│   │   │   ├── StudentLayout.jsx        (student page wrapper)
│   │   │   └── TeacherLayout.jsx        (teacher page wrapper)
│   │   ├── lib/
│   │   │   └── api.js                   (fetch wrapper with auth)
│   │   ├── pages/                    # Page-level components
│   │   │   ├── Landing.jsx              (home/landing page)
│   │   │   ├── auth/
│   │   │   │   ├── LoginAdmin.jsx       (admin login page)
│   │   │   │   ├── LoginStudent.jsx     (student login page)
│   │   │   │   ├── LoginTeacher.jsx     (teacher login page)
│   │   │   │   └── SignupStudent.jsx    (student registration)
│   │   │   ├── admin/
│   │   │   │   ├── AdminDashboard.jsx   (admin main dashboard)
│   │   │   │   ├── AdminOverview.jsx    (system overview)
│   │   │   │   ├── AdminStudentDetail.jsx (individual student detail)
│   │   │   │   ├── AdminStudents.jsx    (all students list)
│   │   │   │   └── AdminTeachers.jsx    (all teachers list)
│   │   │   ├── student/
│   │   │   │   ├── StudentAssignments.jsx (student's assignments)
│   │   │   │   ├── StudentCertificates.jsx (earned certificates)
│   │   │   │   ├── StudentChat.jsx      (chat with teachers)
│   │   │   │   ├── StudentDashboard.jsx (student main dashboard)
│   │   │   │   ├── StudentOverview.jsx  (personal overview)
│   │   │   │   ├── StudentProfile.jsx   (edit profile)
│   │   │   │   └── StudentSkills.jsx    (skill profile)
│   │   │   └── teacher/
│   │   │       ├── TeacherAssignments.jsx (manage assignments)
│   │   │       ├── TeacherChat.jsx      (chat with students)
│   │   │       ├── TeacherDashboard.jsx (teacher main dashboard)
│   │   │       └── TeacherOverview.jsx  (class overview)
│   ├── index.html                    # HTML entry point
│   ├── package.json                  # Dependencies & scripts
│   ├── vite.config.js                # Vite configuration
│   └── env.sample                    # Environment variables template
│
└── README.md                         # This file
```

## 🚀 Getting Started

### Prerequisites
- **Node.js**: v14.0.0 or higher
- **MongoDB**: Local installation or MongoDB Atlas cloud instance
- **npm** or **yarn**: Package manager
- **Google Generative AI API Key**: For AI features (optional, fallbacks available)

### Environment Setup

#### Backend Configuration

1. Navigate to backend directory:
   ```bash
   cd backend
   ```

2. Create `.env` file from template:
   ```bash
   copy env.sample .env
   ```

3. Edit `.env` and configure variables:
   ```plaintext
   # Database Configuration
   MONGO_URI=mongodb://localhost:27017
   MONGO_DB=student_profile_tracer
   
   # JWT & Security
   JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
   
   # AI Integration (optional - has fallback)
   GEMINI_API_KEY=your_google_generative_ai_api_key
   
   # Admin Credentials
   ADMIN_USER=admin@skilltrack.com
   ADMIN_PASS=admin_password_change_this
   
   # CORS & Deployment
   FRONTEND_ORIGIN=http://localhost:5173
   
   # Server Port
   PORT=5000
   ```

#### Frontend Configuration

1. Navigate to frontend directory:
   ```bash
   cd frontend
   ```

2. Create `.env` file (optional):
   ```bash
   copy env.sample .env
   ```

3. Configure if using custom backend URLs:
   ```plaintext
   VITE_API_BASE=http://localhost:5000
   VITE_SOCKET_URL=http://localhost:5000
   ```

### Installation & Running

#### Backend Setup
```bash
cd backend
npm install

# Start development server with auto-reload
npm run dev

# OR for production
npm run start
```

**Backend will run on**: `http://localhost:5000`

#### Frontend Setup
```bash
cd frontend
npm install

# Start development server with hot reload
npm run dev
```

**Frontend will run on**: `http://localhost:5173`

### Build for Production

#### Backend
```bash
cd backend
npm run start  # Uses Node.js directly (no watch mode)
```

#### Frontend
```bash
cd frontend
npm run build    # Creates optimized production build in dist/
npm run preview  # Preview production build locally
```

## 📚 API Endpoints Reference

### Authentication (`/api/auth`)
- `POST /api/auth/student/signup` - Register new student (email, password, registration number, etc.)
- `POST /api/auth/student/login` - Student login (registrationNumber, password)
- `POST /api/auth/teacher/login` - Teacher login (teacherId, password)
- `POST /api/auth/admin/login` - Admin login (username, password)
- `GET /api/auth/me` - Get current logged-in user
- `POST /api/auth/logout` - Logout user (clears httpOnly cookie)

### Student Routes (`/api/students`)
- `GET /api/students/me` - Get current student profile
- `PUT /api/students/:id` - Update student profile
- `GET /api/students/:id/skills` - Get student's skill profile
- `GET /api/students/:id/assignments` - Get assigned assignments

### Teacher Routes (`/api/teachers`)
- `GET /api/teachers/:id` - Get teacher profile
- `GET /api/teachers/assignments` - Get all assignments created by teacher
- `POST /api/teachers/assignments` - Create new assignment

### Admin Routes (`/api/admin`)
- `GET /api/admin/students` - List all students
- `GET /api/admin/teachers` - List all teachers
- `PUT /api/admin/users/:id` - Update user
- `DELETE /api/admin/users/:id` - Delete user
- `GET /api/admin/stats` - Get system statistics

### Assignments (`/api/assignments`)
- `GET /api/assignments` - List assignments (filtered by user role)
- `POST /api/assignments` - Create new assignment (teacher only)
- `GET /api/assignments/:id` - Get assignment details
- `PUT /api/assignments/:id` - Update assignment (teacher)
- `POST /api/assignments/:id/submit` - Submit assignment (student)
- `GET /api/assignments/:id/submissions` - Get all submissions (teacher)
- `POST /api/assignments/:id/submissions/:subId/grade` - Grade submission (teacher)

### Chat (`/api/chat`)
- `GET /api/chat/:peerId` - Get chat history with specific user
- `POST /api/chat/:peerId/send` - Send message (via Socket.IO in real-time)

### Certificates (`/api/certificates`)
- `GET /api/certificates/:studentId` - Get student's certificates
- `POST /api/certificates/upload` - Upload certificate (image/PDF)
- `POST /api/certificates/:id/extract` - Extract text from certificate using AI
- `DELETE /api/certificates/:id` - Delete certificate

### Resume (`/api/resume`)
- `POST /api/resume/generate` - Generate PDF resume from skills (uses PDFKit)

### AI Mascot (`/api/mascot`)
- `POST /api/mascot/chat` - Chat with AI mascot for guidance and recommendations

### Directory (`/api/directory`)
- `GET /api/directory/search` - Search students/teachers by name

## 🔐 Authentication & Security

### Token Management
- **JWT Tokens**: Stored in httpOnly cookies (secure from XSS)
- **Frontend**: Never stores tokens in localStorage
- **Expiration**: Configure in backend (typically 7-14 days)

### Login Credentials
- **Student**: registrationNumber + password
- **Teacher**: teacherId + password
- **Admin**: Username + password (from .env `ADMIN_USER` & `ADMIN_PASS`)

### Security Features
- ✅ Password hashing with bcryptjs (10 salt rounds)
- ✅ JWT middleware validation on protected routes
- ✅ Helmet.js for HTTP headers security
- ✅ CORS configured for frontend origin only
- ✅ Rate limiting (1000 requests per 15 minutes)
- ✅ Input validation on server-side
- ✅ Role-based access control (RBAC)

## 📊 Database Models

### User
```javascript
{
  role: String (STUDENT | TEACHER | ADMIN),
  name: String,
  email: String (unique),
  phone: String,
  passwordHash: String,
  // Student fields
  registrationNumber: String (unique),
  course: String,
  branch: String (CSE|Civil|Mech|ACSE|BioTech|EEE|ECE),
  section: String,
  // Teacher fields
  teacherId: String (unique),
  subject: String,
  // Timestamps
  createdAt: Date,
  updatedAt: Date
}
```

### Assignment
```javascript
{
  title: String,
  description: String,
  createdBy: ObjectId (Teacher),
  deadline: Date,
  submissions: [ObjectId],
  createdAt: Date,
  updatedAt: Date
}
```

### Submission
```javascript
{
  assignmentId: ObjectId,
  studentId: ObjectId,
  fileUrl: String,
  grade: Number,
  feedback: String,
  submittedAt: Date,
  gradedAt: Date
}
```

### Certificate
```javascript
{
  studentId: ObjectId,
  title: String,
  fileUrl: String,
  issuedDate: Date,
  extractedText: String (AI-extracted),
  skills: [String]
}
```

### Chat
```javascript
{
  senderId: ObjectId,
  recipientId: ObjectId,
  message: String,
  createdAt: Date
}
```

### SkillProfile
```javascript
{
  studentId: ObjectId,
  skills: [{
    name: String,
    proficiency: String (Beginner|Intermediate|Advanced),
    endorsements: Number
  }]
}
```

## 🤖 AI Integration

### Powered by Google Generative AI (Gemini)

#### Features
- **Skill Extraction**: Analyze certificates and extract skills
- **Job Suggestions**: Recommend job roles based on skills
- **Personalized Guidance**: AI mascot provides learning recommendations
- **Resume Insights**: Suggest improvements to student profiles

#### Configuration
```env
GEMINI_API_KEY=your_api_key_here
```

#### Fallback Behavior
If `GEMINI_API_KEY` is missing:
- Basic skill extraction is used
- Generic job suggestions are provided
- All features gracefully degrade without errors

## 📁 File Upload & Storage

### Supported File Types
- **Images**: JPG, PNG, GIF (for certificates)
- **PDFs**: PDF format (for certificates and submissions)

### Storage Locations
- **Certificates**: `backend/backend/uploads/certificates/`
- **Submissions**: `backend/backend/uploads/submissions/`

### Upload Configuration
- **Max file size**: 10MB (configurable in app.js)
- **Multer middleware**: Handles file validation and storage

### File Processing
- **OCR**: Tesseract.js for text extraction from images
- **PDF Reading**: pdf-parse for extracting PDF content
- **PDF Generation**: PDFKit for creating resume PDFs

## 🔄 Real-time Features

### Socket.IO Integration
```javascript
// Client connects automatically in chat pages
import { io } from 'socket.io-client';
const socket = io(process.env.VITE_SOCKET_URL || 'http://localhost:5000');

// Events
socket.emit('chat:message', { recipientId, message });
socket.on('chat:receive', (data) => { /* handle message */ });
```

### Real-time Events
- **New Messages**: Instant delivery to recipient
- **Assignment Updates**: Notify students of new/updated assignments
- **Grade Notifications**: Instant notification when assignment is graded
- **Online Status**: See who's online

## 🐛 Error Handling

### Global Error Middleware
- Centralized error catching
- Descriptive error messages
- HTTP status codes compliance
- Logging with Morgan

### Common Error Responses
```javascript
{
  success: false,
  message: "Detailed error message",
  statusCode: 400
}
```

## 🎓 Usage Examples

### 1. Student Registration & Login
```bash
# 1. Go to http://localhost:5173
# 2. Click "Student Login"
# 3. Fill signup form with:
#    - Email, Password, Registration Number
#    - Course, Branch, Section
# 4. Access student dashboard
```

### 2. Teacher Creates Assignment
```bash
# 1. Login as teacher
# 2. Navigate to Assignments
# 3. Click "Create Assignment"
# 4. Fill details: title, description, deadline
# 5. Submit - students receive notifications
```

### 3. Student Submits Assignment
```bash
# 1. View "My Assignments"
# 2. Click on assignment
# 3. Upload file
# 4. Submit
# 5. Wait for teacher grading
```

### 4. Admin Views Analytics
```bash
# 1. Login with admin credentials
# 2. Admin Dashboard shows:
#    - Total students/teachers
#    - Recent submissions
#    - System health
```

## 📈 Performance Optimization

- **Frontend**: Vite for fast HMR (Hot Module Replacement)
- **Database**: Mongoose indexing on frequently queried fields
- **Caching**: Can be extended with Redis
- **Compression**: Gzip via Node.js
- **CDN Ready**: Build artifacts optimized for CDN

## 🤝 Contributing

### How to Contribute
1. **Fork** the repository
2. **Create feature branch**: `git checkout -b feature/amazing-feature`
3. **Make changes** and test locally
4. **Commit**: `git commit -m 'Add amazing feature'`
5. **Push**: `git push origin feature/amazing-feature`
6. **Open Pull Request** with description

### Coding Standards
- Use ES6+ JavaScript
- Follow existing code style
- Add comments for complex logic
- Test new features

## 📄 License

This project is licensed under the MIT License - see LICENSE file for details.

## 👨‍💻 Author

**Anusha2492005** - [GitHub Profile](https://github.com/Anusha2492005)

## 📧 Support & Issues

- 🐛 **Report Bugs**: Open an issue with detailed description
- ✨ **Feature Requests**: Open an issue with use case
- 💬 **Questions**: Discussions section in GitHub
- 📝 **Documentation**: See Wiki for advanced topics

## 🔗 Quick Links

- [GitHub Repository](https://github.com/Anusha2492005/Student-_Skill_-Tracker)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [Express.js Guide](https://expressjs.com/)
- [React Documentation](https://react.dev/)
- [Socket.IO Documentation](https://socket.io/docs/)
- [Google Generative AI](https://ai.google.dev/)

## 🎉 Acknowledgments

- Express.js community for excellent framework
- React team for amazing frontend library
- MongoDB for reliable database
- Google AI for Gemini API
- All contributors and users

---

**Happy Learning & Tracking! 🚀**

*Last Updated: November 2025*
