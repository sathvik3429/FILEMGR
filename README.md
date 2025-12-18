
DocFlow – End-to-End Document Processing System

DocFlow is a full-stack application that demonstrates an end-to-end document workflow using a React Native Android app and a Node.js + Express backend.

FEATURES
- Email & Password Authentication
- JWT-based secured APIs
- User → Organization → Project → Document hierarchy
- Multipart file upload
- Metadata extraction (mandatory)
- Text extraction for .txt and text/* files
- Local filesystem storage

TECH STACK
Backend:
- Node.js
- Express.js
- JWT
- Multer
- bcryptjs
- fs-extra

Mobile App:
- React Native (Android)
- AsyncStorage
- Document Picker
- REST APIs

PROJECT STRUCTURE
DocFlow/
 backend/
  routes/
  middleware/
  storage/
  db.js
  index.js
 mobile-app/
  src/
  App.js
 README.md

API ENDPOINTS
POST /auth/register
POST /auth/login
POST /orgs
GET /orgs
POST /orgs/:orgId/projects
GET /orgs/:orgId/projects
POST /projects/:projectId/documents
GET /projects/:projectId/documents
POST /documents/:documentId/extract

LOCAL STORAGE STRUCTURE
storage/<project_id>/<document_id>/
 meta.json
 extracted.json or extracted.txt
 original uploaded file (optional)

EXTRACTION RULES
- Text files: content extracted
- Other formats: metadata only

TESTED FLOW
1. Register
2. Login
3. Create Organization
4. Create Project
5. Upload Document
6. Trigger Extraction
7. View Output

AUTHORS
CJ, Sathvik R.