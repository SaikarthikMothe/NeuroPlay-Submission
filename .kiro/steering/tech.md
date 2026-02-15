# Technology Stack

## Architecture

Full-stack JavaScript application with separate frontend and backend services.

## Frontend (autism-dashboard)

- **Framework**: React 18.2 with Vite build system
- **UI Libraries**: React-Bootstrap, Framer Motion (animations)
- **Routing**: React Router DOM v6
- **Data Visualization**: Recharts, Chart.js with react-chartjs-2
- **AI/ML Models**:
  - @vladmandic/face-api (facial recognition & emotion detection)
  - @tensorflow-models/pose-detection (body pose estimation)
  - TensorFlow.js with WebGPU backend
- **Hardware Integration**: react-webcam for camera access
- **Audio**: Web Speech API (voice synthesis), Web Audio API (spatial sound)
- **3D Graphics**: Three.js with @react-three/fiber and @react-three/drei
- **Utilities**: axios (HTTP), lodash, date-fns, uuid

## Backend (autism-backend)

- **Runtime**: Node.js with Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (jsonwebtoken) with bcrypt for password hashing
- **Email**: Nodemailer
- **Middleware**: CORS, express.json
- **Development**: Nodemon for hot-reloading

## Common Commands

### Frontend (autism-dashboard)
```bash
cd NeuroPlay/autism-dashboard
npm install              # Install dependencies
npm start                # Start dev server on port 3000
npm run build            # Production build
npm run preview          # Preview production build
```

### Backend (autism-backend)
```bash
cd NeuroPlay/autism-backend
npm install              # Install dependencies
npm start                # Start production server
npm run dev              # Start with nodemon (hot-reload)
```

## Environment Configuration

Both frontend and backend require `.env` files:
- Backend: `MONGO_URI`, `PORT`, JWT secrets, email credentials
- Frontend: API endpoint configuration

## AI Models Setup

Critical: Face-api models must be placed in `public/models/` directory before running AI-powered games (Face Mimic, Imitation Game).
