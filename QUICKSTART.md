# Quick Start Guide

Get AI Studio running in 5 minutes!

## Prerequisites

- Node.js (v14+)
- npm or yarn
- Git

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/sujalpeswani98-rgb/SUJAL.git
cd SUJAL
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create environment file
cp ../.env.example .env

# Edit .env with your configuration
# IMPORTANT: Add your API keys and database URL

# Start the server
npm run dev
```

The backend will be available at `http://localhost:5000`

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm start
```

The frontend will open at `http://localhost:3000`

## Usage

### 1. Create Account

- Click on "Sign Up"
- Enter your email and password
- Click "Sign Up" button
- You'll be logged in automatically

### 2. Generate Content

- Select content type from sidebar (Image, Video, etc.)
- Enter a detailed description in the prompt box
- Click "Generate"
- Wait for content generation
- View preview in the grid below

### 3. Manage Content

- **Download**: Click download button to save content
- **Delete**: Click delete to remove from library
- **History**: View all generations in History section
- **Filter**: Filter history by content type

## Project Structure

```
SUJAL/
├── frontend/          # React application
│   ├── src/
│   ├── public/
│   └── package.json
├── backend/           # Node.js API server
│   ├── routes/
│   ├── server.js
│   └── package.json
├── README.md
├── DEVELOPMENT.md
├── CONTRIBUTING.md
└── .env.example
```

## Common Issues

### Backend won't start
```bash
# Check if port 5000 is in use
lsof -i :5000

# Use different port
PORT=5001 npm run dev
```

### Frontend won't connect to API
- Verify backend is running
- Check `.env` has correct API URL
- Check CORS is enabled in backend

### Database connection error
- Install MongoDB locally or use MongoDB Atlas
- Update MONGODB_URI in `.env`
- Ensure connection string is correct

## Configuration

Edit `.env` files to customize:

**Backend (.env)**
- Server port
- Database connection
- JWT secret
- API keys for AI services
- CORS origins

**Frontend (.env)**
- API server URL
- Environment type

## Next Steps

1. Read [DEVELOPMENT.md](./DEVELOPMENT.md) for detailed setup
2. Check [CONTRIBUTING.md](./CONTRIBUTING.md) to contribute
3. Review [API documentation](#api-endpoints) 
4. Explore component structure in `frontend/src`

## API Endpoints

```
Authentication:
  POST /api/auth/login
  POST /api/auth/signup
  POST /api/auth/logout

Generation:
  POST /api/generate/image
  POST /api/generate/video
  POST /api/generate/graphics
  POST /api/generate/3d

Content:
  GET /api/content
  DELETE /api/content/:id

User:
  GET /api/user/profile
  PUT /api/user/profile
```

## Support

- 📖 Check documentation files
- 🐛 Report issues on GitHub
- 💬 Discuss in GitHub discussions
- 📧 Contact maintainers

## Features

✨ Modern dark theme UI
🔐 Secure authentication
🖼️ Image generation
🎬 Video generation
✏️ 2D graphics creation
🎲 3D model generation
💬 AI chat
📜 Generation history
⬇️ Easy downloads
📱 Mobile responsive

## Technologies

**Frontend**: React, CSS3, Axios, React Router
**Backend**: Node.js, Express, MongoDB, JWT

## License

MIT - See LICENSE file for details

## Contributors

- Sujal Peswani ([@sujalpeswani98-rgb](https://github.com/sujalpeswani98-rgb))

---

Happy coding! 🚀
