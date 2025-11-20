Student Profile Tracer (MERN)

Stack
- Backend: Node.js, Express.js, MongoDB (Mongoose), JWT (httpOnly cookies), Multer, Socket.io, PDFKit, @google/generative-ai
- Frontend: React + Vite, react-router-dom, socket.io-client

ENV (.env) for backend
- MONGO_URI=mongodb://localhost:27017
- MONGO_DB=student_profile_tracer
- JWT_SECRET=your_jwt_secret
- GEMINI_API_KEY=your_gemini_api_key (optional; fallback used if absent)
- ADMIN_USER=
- ADMIN_PASS=
- FRONTEND_ORIGIN=http://localhost:5173
- PORT=5000

Install & Run
1) Backend
   - cd backend
   - npm install
   - create a .env with variables above
   - npm run dev

2) Frontend
   - cd frontend
   - npm install
   - npm run dev

API Base URL
- Frontend expects backend at http://localhost:5000. You can override via VITE_API_BASE in frontend (create .env with VITE_API_BASE and VITE_SOCKET_URL if needed).

Project Structure
- backend/src
  - app.js, server.js, middleware, models, controllers, routes, services, sockets, utils
  - uploads/certificates and uploads/submissions auto-created at runtime
- frontend/src
  - pages for student/teacher/admin dashboards and auth
  - lib/api.js small fetch wrapper (credentials included)

Auth
- Tokens are set only in httpOnly cookies by backend. Frontend never stores tokens in localStorage.
- Student login: registrationNumber + password; Student signup includes all required fields.
- Teacher login: teacherId + password
- Admin login: ADMIN_USER + ADMIN_PASS from backend .env

Features
- Certificates: upload (PDF/images), list, delete
- AI: Gemini-powered skill extraction summary + job suggestions (fallback if no API key)
- Resume: PDF generated from AI content via backend endpoint
- Assignments: teachers create; students view; students submit; teachers grade
- Chat: WhatsApp-like basic chat stored in Mongo, real-time with socket.io

Routes (selected)
- /api/auth/student/signup, /api/auth/student/login, /api/auth/teacher/login, /api/auth/admin/login, /api/auth/me, /api/auth/logout
- /api/certificates [POST upload, GET list, DELETE/:id, POST /extract]
- /api/resume/generate [POST -> returns PDF]
- /api/teachers/assignments [POST create, GET list]
- /api/teachers/assignments/:id/submissions [GET]
- /api/teachers/submissions/:id/grade [POST]
- /api/students/me, /api/students/assignments, /api/students/skills
- /api/chat/:peerId [GET list, POST send]

Front-end URLs
- /auth/student/login, /auth/student/signup
- /auth/teacher/login
- /auth/admin/login
- /student, /teacher, /admin

Notes
- If GEMINI_API_KEY is missing, AI features use safe fallbacks.
- Ensure MongoDB is running. Update MONGO_URI if remote cluster.
- To use sockets from the browser, update VITE_SOCKET_URL if backend isn’t on localhost:5000.


