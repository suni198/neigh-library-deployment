# Neighborhood Library App - Docker Compose Deployment

This repository contains the Docker Compose configuration to run the complete Neighborhood Library application.

## Repositories

This is a multi-repository project:
- **Backend**: https://github.com/suni198/neigh-library-BE
- **Frontend**: https://github.com/suni198/neigh-library-FE
- **Deployment**: This repository (docker-compose setup)

## Quick Start

### 1. Clone All Repositories

```bash
# Create a workspace directory
mkdir neighborhood-library-app
cd neighborhood-library-app

# Clone all three repositories
git clone https://github.com/suni198/neigh-library-BE.git
git clone https://github.com/suni198/neigh-library-FE.git
git clone https://github.com/suni198/neigh-library-deployment.git

# Your directory structure should be:
# neighborhood-library-app/
# ├── neigh-library-BE/
# ├── neigh-library-FE/
# └── neigh-library-deployment/
```

### 2. Copy Docker Compose File

```bash
# Copy docker-compose.yml to parent directory
cp neigh-library-deployment/docker-compose.yml .

# Your structure should now be:
# neighborhood-library-app/
# ├── docker-compose.yml      ⭐ Run from here
# ├── neigh-library-BE/
# ├── neigh-library-FE/
# └── neigh-library-deployment/
```

### 3. Start the Application

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f
```

### 4. Access the Application

- **Frontend**: http://localhost:3001
- **Backend API**: http://localhost:8001/docs
- **Database**: localhost:5433

**Default login credentials:**
- Username: `admin`
- Password: `admin123`

## Services

The application consists of three services:

### 1. Database (PostgreSQL)
- Port: 5433 (host) → 5432 (container)
- User: `library_user`
- Password: `library_pass`
- Database: `library_db`

### 2. Backend (FastAPI)
- Port: 8001 (host) → 8000 (container)
- API Documentation: http://localhost:8001/docs
- Technology: Python FastAPI, SQLAlchemy, JWT

### 3. Frontend (Next.js)
- Port: 3001 (host) → 3000 (container)
- Application: http://localhost:3001
- Technology: Next.js, React, TypeScript

## Directory Structure

```
your-workspace/
├── docker-compose.yml          ⭐ Run docker-compose from here
│
├── neigh-library-BE/           🔙 Backend Repository
│   ├── app/
│   │   ├── api/
│   │   ├── controllers/
│   │   ├── core/
│   │   ├── models/
│   │   └── schemas/
│   ├── db/
│   │   └── schema.sql
│   ├── tests/
│   ├── Dockerfile
│   └── requirements.txt
│
├── neigh-library-FE/           🎨 Frontend Repository
│   ├── src/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── types/
│   │   └── styles/
│   ├── tests/
│   ├── Dockerfile
│   └── package.json
│
└── neigh-library-deployment/   🚀 This Repository
    ├── README.md
    ├── docker-compose.yml
    └── docs/
```

## Common Commands

### Start Services
```bash
docker-compose up -d
```

### View Logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f db
```

### Stop Services
```bash
docker-compose down
```

### Restart a Service
```bash
docker-compose restart backend
docker-compose restart frontend
```

### Rebuild After Code Changes
```bash
docker-compose up -d --build
```

### Stop and Remove All Data
```bash
docker-compose down -v
```

## Environment Variables

You can customize the setup by creating a `.env` file:

```env
# Database
POSTGRES_USER=library_user
POSTGRES_PASSWORD=library_pass
POSTGRES_DB=library_db

# Backend
SECRET_KEY=your-secret-key-here
DATABASE_URL=postgresql://library_user:library_pass@db:5432/library_db

# Ports
POSTGRES_PORT=5433
BACKEND_PORT=8001
FRONTEND_PORT=3001
```

## Features

### Backend Features
- ✅ RESTful API with FastAPI
- ✅ JWT Authentication
- ✅ Full CRUD operations (Members, Books, Borrowings)
- ✅ PostgreSQL database with triggers
- ✅ Structured JSON logging
- ✅ Error handling with rollback
- ✅ 25+ unit tests
- ✅ OpenAPI documentation

### Frontend Features
- ✅ Next.js/React application
- ✅ Login with JWT authentication
- ✅ Full CRUD UI with modal forms
- ✅ Member management
- ✅ Book inventory management
- ✅ Borrowing/return workflow
- ✅ Responsive design
- ✅ Unit tests

## Troubleshooting

### Port Already in Use
```bash
# Check what's using the ports
lsof -i :5433  # Database
lsof -i :8001  # Backend
lsof -i :3001  # Frontend

# Kill the process or change ports in docker-compose.yml
```

### Database Connection Issues
```bash
# Check if database is ready
docker-compose logs db

# Restart database
docker-compose restart db
```

### Frontend Can't Connect to Backend
```bash
# Verify backend is running
curl http://localhost:8001/health

# Check backend logs
docker-compose logs backend
```

### Reset Everything
```bash
# Stop all containers and remove volumes
docker-compose down -v

# Remove images
docker-compose down --rmi all

# Start fresh
docker-compose up -d --build
```

## Development

### Running Tests

**Backend:**
```bash
cd neigh-library-BE
pip install -r requirements-test.txt
pytest
```

**Frontend:**
```bash
cd neigh-library-FE
npm install
npm test
```

### Making Changes

1. Make changes in the respective repository (BE or FE)
2. Rebuild the specific service:
   ```bash
   docker-compose up -d --build backend
   # or
   docker-compose up -d --build frontend
   ```

## Production Deployment

For production:
1. Use production-ready database (managed PostgreSQL)
2. Set secure `SECRET_KEY` in environment variables
3. Use environment-specific configurations
4. Enable HTTPS/TLS
5. Set up proper logging and monitoring
6. Use docker-compose production override file

## Documentation

- **Backend README**: See neigh-library-BE repository
- **Frontend README**: See neigh-library-FE repository
- **API Documentation**: http://localhost:8001/docs (after starting)

## Support

- **Backend Issues**: https://github.com/suni198/neigh-library-BE/issues
- **Frontend Issues**: https://github.com/suni198/neigh-library-FE/issues
- **Deployment Issues**: https://github.com/suni198/neigh-library-deployment/issues

## License

MIT License - See individual repositories for details.

## Author

Sunita Sahu ([@suni198](https://github.com/suni198))
