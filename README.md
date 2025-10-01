# Personal Vlog Website  

## Project Overview  
The Personal Vlog Website is a responsive and dynamic platform where a creator can upload and showcase their vlogs in an attractive way.  
It is built with MERN stack concepts and integrates Cloudinary for media storage.  
The aim of this project is to demonstrate how a personal portfolio/vlog portal can be developed from scratch with both frontend UI and backend APIs.  

---

## Features  

- Upload personal vlogs with title, description, and tags.  
- Each vlog displayed in a responsive card layout with image/video.  
- Search and filter vlogs by keywords or categories.  
- Fully responsive design for mobile, tablet, and desktop.  
- Authentication with JWT and password hashing using bcrypt.  
- Cloud storage for images/videos using Cloudinary.  
- Security with Helmet, CORS, and Rate Limiting.  

---

## Tech Stack  

**Frontend:**  
- React + Vite  
- TailwindCSS  

**Backend:**  
- Node.js + Express.js  
- MongoDB + Mongoose  
- Multer + Cloudinary  
- JWT + bcrypt  
- Helmet + Morgan  

---

## Installation & Setup  

### 1. Clone Repository  
```bash
git clone https://github.com/Mujeem8410/Personal_Blog.git
cd personal-vlog


2. Install Dependencies

For backend:

cd backend
npm install


For frontend:

cd frontend
npm install

3. Setup Environment Variables

Create a .env file inside the backend folder and add the following:

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLOUDINARY_CLOUD_NAME=xxxx
CLOUDINARY_API_KEY=xxxx
CLOUDINARY_API_SECRET=xxxx

4. Start Backend
cd backend
npm start

5. Start Frontend
cd frontend
npm run dev