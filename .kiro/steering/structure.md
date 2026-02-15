# Project Structure

## Repository Organization

```
NeuroPlay/
├── autism-backend/          # Backend API server
└── autism-dashboard/        # Frontend React application
```

## Backend Structure (autism-backend)

```
autism-backend/
├── models/                  # Mongoose schemas
│   ├── User.js             # User accounts (parent/therapist/admin)
│   ├── Child.js            # Child profiles linked to parents
│   ├── GameSession.js      # Game session records
│   ├── Progress.js         # Progress tracking data
│   ├── FaceCapture.js      # Facial recognition data
│   └── GazeTracking.js     # Eye tracking data
├── routes/                  # Express route handlers
│   ├── auth.js             # Authentication endpoints
│   ├── dashboard.js        # Dashboard data endpoints
│   ├── analytics.js        # Analytics and progress endpoints
│   ├── faceCaptureRoutes.js
│   ├── videoEyeTracking.js
│   └── therapist.js
├── middleware/              # Express middleware
│   ├── auth.js             # JWT authentication
│   └── validation.js       # Request validation
├── utils/                   # Utility functions
│   └── videoAnalyzer.js    # Video analysis utilities
├── scripts/                 # Maintenance scripts
│   └── cleanupFaceData.js
├── uploads/                 # User-uploaded content
│   ├── face_data/          # Facial recognition images
│   └── videos/             # Session recordings
├── server.js               # Application entry point
└── .env                    # Environment variables
```

## Frontend Structure (autism-dashboard)

```
autism-dashboard/
├── public/
│   ├── models/             # AI model files (REQUIRED for AI games)
│   └── emotions/           # Emotion images for games
├── src/
│   ├── components/         # Reusable React components
│   ├── services/           # API service layer
│   ├── utils/              # Helper functions
│   ├── config/             # Configuration files
│   ├── App.jsx             # Main application component
│   ├── AuthContext.jsx     # Authentication context provider
│   ├── ProtectedRoute.jsx  # Route guard component
│   ├── Login.jsx           # Authentication pages
│   ├── Signup.jsx
│   ├── ForgotPassword.jsx
│   ├── ResetPassword.jsx
│   ├── UserDashboard.jsx   # Main user interface
│   ├── ParentDashboard.jsx # Parent monitoring interface
│   ├── TherapistDashboard.jsx
│   ├── AdminDashboard.jsx
│   ├── AutisticCameraGame.jsx  # Face Mimic game
│   ├── ImitationGame.jsx       # Pose detection game
│   ├── EmotionMatchGame.jsx    # Memory card game
│   ├── SoundScapeGame.jsx      # Audio game
│   ├── ExpressionQuest.jsx     # Additional games
│   ├── FaceJumpGame.jsx
│   ├── SonicSimonGame.jsx
│   ├── EyeGazeTracker.jsx      # Eye tracking component
│   └── index.jsx           # Application entry point
└── index.html
```

## Key Architectural Patterns

### Backend
- **MVC Pattern**: Models (Mongoose schemas), Routes (controllers), Middleware
- **RESTful API**: Standard HTTP methods with `/api` prefix
- **Authentication**: JWT-based with protected routes using auth middleware
- **Database**: MongoDB with Mongoose ODM for schema validation
- **CORS**: Configured to allow frontend on localhost:3000

### Frontend
- **Component-Based**: React functional components with hooks
- **Context API**: AuthContext for global authentication state
- **Protected Routes**: ProtectedRoute wrapper for authenticated pages
- **Role-Based Views**: Separate dashboards for users, parents, therapists, admins
- **Game Components**: Self-contained game components with AI integration
- **Service Layer**: Centralized API calls in services directory

## File Naming Conventions

- **Backend**: camelCase for files (e.g., `faceCaptureRoutes.js`)
- **Frontend**: PascalCase for React components (e.g., `UserDashboard.jsx`)
- **Models**: PascalCase singular (e.g., `User.js`, `Child.js`)
- **Routes**: lowercase with hyphens or camelCase (e.g., `auth.js`, `faceCaptureRoutes.js`)

## Data Flow

1. User interacts with React components
2. Components call service layer functions
3. Services make HTTP requests to backend API
4. Backend routes validate requests via middleware
5. Routes interact with Mongoose models
6. MongoDB stores/retrieves data
7. Response flows back through the stack
