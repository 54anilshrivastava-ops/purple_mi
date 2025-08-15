# Development Guide

## Quick Start

### Prerequisites
- Node.js (v16 or higher)
- PostgreSQL (v12 or higher)
- npm or yarn

### Setup Instructions

1. **Install all dependencies:**
   ```bash
   npm run install:all
   ```

2. **Setup Backend:**
   ```bash
   cd backend
   cp .env.example .env
   # Edit .env with your database credentials
   
   # Create database
   createdb purplemerit_db
   
   # Initialize schema
   psql -d purplemerit_db -f schema.sql
   
   # Load sample data
   node scripts/initDB.js
   ```

3. **Run Backend (Terminal 1):**
   ```bash
   npm run dev:backend
   ```
   Backend will be available at: http://localhost:5000

4. **Run Frontend (Terminal 2):**
   ```bash
   npm run dev:frontend
   ```
   Frontend will be available at: http://localhost:5173

## Development Workflow

### Backend Development
- **Location:** `backend/` directory
- **Start:** `npm run dev:backend` (from root) or `cd backend && npm run dev`
- **API Docs:** http://localhost:5000/api
- **Health Check:** http://localhost:5000/api/health

### Frontend Development
- **Location:** `frontend/` directory
- **Start:** `npm run dev:frontend` (from root) or `cd frontend && npm run dev`
- **Hot Reload:** Enabled by default with Vite
- **Build:** `cd frontend && npm run build`

### Database Operations
```bash
cd backend

# Reset database
psql -d purplemerit_db -f schema.sql

# Load sample data
node scripts/initDB.js

# Run tests
npm test
```

### API Testing
- **Postman Collection:** Available in `/docs` (if exists)
- **Health Check:** `curl http://localhost:5000/api/health`
- **Login Test:** 
  ```bash
  curl -X POST http://localhost:5000/api/auth/login \
    -H "Content-Type: application/json" \
    -d '{"username":"test","password":"test"}'
  ```

## Environment Configuration

### Backend (.env)
```env
DATABASE_URL=postgresql://username:password@localhost:5432/purplemerit_db
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=24h
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
```

### Frontend (.env)
```env
VITE_API_BASE_URL=http://localhost:5000/api
VITE_APP_NAME=Purple Merit Technologies
VITE_APP_VERSION=1.0.0
```

## Troubleshooting

### Common Issues

1. **Backend won't start:**
   - Check if PostgreSQL is running
   - Verify database credentials in `.env`
   - Ensure port 5000 is available

2. **Frontend can't connect to backend:**
   - Verify backend is running on port 5000
   - Check CORS configuration
   - Verify `VITE_API_BASE_URL` in frontend `.env`

3. **Database connection errors:**
   - Ensure PostgreSQL service is running
   - Check database exists: `psql -l | grep purplemerit`
   - Verify connection string in `.env`

### Port Configuration
- **Backend:** Port 5000 (configurable via PORT env var)
- **Frontend:** Port 5173 (Vite default, auto-increments if busy)

### Logs
- **Backend logs:** Console output in backend terminal
- **Frontend logs:** Browser console + terminal output
- **Database logs:** Check PostgreSQL logs if connection issues

## Testing

### Backend Tests
```bash
cd backend
npm test                # Run all tests
npm run test:watch      # Watch mode
npm run test:coverage   # With coverage
```

### API Testing
```bash
# Health check
curl http://localhost:5000/api/health

# Test authentication
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","email":"test@example.com","password":"password123"}'
```

## Production Build

### Backend
```bash
cd backend
npm start
```

### Frontend
```bash
cd frontend
npm run build
npm run preview  # Preview production build
```