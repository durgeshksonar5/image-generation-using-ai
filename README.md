# ImagiGen AI - Advanced Text-to-Image Generation Platform

![ImagiGen AI Banner](https://img.shields.io/badge/AI-Image%20Generation-blueviolet?style=for-the-badge&logo=openai)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

**ImagiGen AI** is a state-of-the-art full-stack application that leverages powerful AI models to transform textual descriptions into stunning visual art. Built with a modern tech stack, it provides a seamless experience for artists, designers, and creators to bring their imagination to life.

## 🚀 Key Features

- **🎨 AI Image Generation:** Generate high-quality images using the `baidu/ERNIE-Image` model via Hugging Face Inference API.
- **🔐 Secure Authentication:** Multi-method login including Google OAuth 2.0 and traditional Email/Password authentication.
- **📜 Chat History:** Keep track of your creative process with a persistent chat history saved to your profile.
- **⭐ Saved Gallery:** Save your favorite generated images to a dedicated personal gallery for later viewing.
- **👤 User Profiles:** Manage your account details, track generation counts, and customize your experience.
- **🌓 Responsive Design:** A sleek, dark-themed UI built with React and Tailwind-inspired styling that works flawlessly on desktop and mobile.
- **⚡ Real-time Feedback:** Instant notifications and toast alerts for a smooth user experience.

---

## 🛠️ Tech Stack

### Frontend
- **Framework:** React 19 + Vite
- **Routing:** React Router DOM v7
- **Icons:** Lucide React
- **Notifications:** React Hot Toast
- **Auth:** Google OAuth (@react-oauth/google)
- **API Client:** Axios

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js (v5)
- **Database:** MongoDB with Mongoose ODM
- **AI Integration:** Hugging Face Inference SDK
- **Security:** JWT (JSON Web Tokens), Bcryptjs (Password Hashing)
- **Validation:** Google Auth Library

---

## 📂 Project Structure

```text
imageGenration/
├── frontend/               # React + Vite application
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/          # Application views (Login, NewChat, etc.)
│   │   ├── context/        # State management (Auth context)
│   │   └── assets/         # Static assets
├── backend/                # Node.js + Express server
│   ├── routes/             # API Endpoints (Auth, Image, User)
│   ├── models/             # Mongoose schemas
│   ├── middleware/         # Auth & validation middleware
│   └── controller/         # Business logic
└── README.md               # Project documentation
```

---

## ⚙️ Getting Started

### Prerequisites
- Node.js (v18+)
- MongoDB (Local or Atlas)
- Hugging Face API Key
- Google Cloud Client ID (for Google Login)

### Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file and add your credentials:
   ```env
   PORT=5000
   mongo_db=your_mongodb_uri
   JWT_SECRET=your_jwt_secret
   HF_API_KEY=your_huggingface_api_key
   GOOGLE_CLIENT_ID=your_google_client_id
   ```
4. Start the server:
   ```bash
   npm run dev
   ```

### Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file:
   ```env
   VITE_API_BASE_URL=http://localhost:5000/api
   VITE_GOOGLE_CLIENT_ID=your_google_client_id
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```

---

## 🛤️ API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/auth/signup` | Register a new user |
| `POST` | `/api/auth/login` | Login with email/password |
| `POST` | `/api/auth/google` | Login with Google OAuth |
| `POST` | `/api/generate-image` | Generate image from prompt |
| `GET` | `/api/saved-images` | Fetch user's saved images |
| `GET` | `/api/chat-history` | Fetch user's generation history |

---

## 🛡️ License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Developed By
**Durgesh** 
*Transforming text into art.*
