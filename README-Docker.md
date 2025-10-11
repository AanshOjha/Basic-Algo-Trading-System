# AlgoTrade - Docker Compose Setup

This setup uses Docker Compose to run the frontend and backend as separate services with proper separation of concerns.

## Architecture

- **Frontend**: Vue.js app served by Nginx on port 3000
- **Backend**: FastAPI server on port 8000  
- **Nginx**: Handles static files and proxies API requests to backend

## Quick Start

```bash
# Build and start all services
docker-compose up --build

# Start in detached mode (background)
docker-compose up -d --build

# Stop all services
docker-compose down
```

## Access Points

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000 (or through frontend proxy)
- **API Documentation**: http://localhost:8000/docs

## Development

```bash
# View logs
docker-compose logs -f

# Rebuild specific service
docker-compose build backend
docker-compose build frontend

# Restart specific service
docker-compose restart backend
```

## Services

### Backend (FastAPI)
- Located in `./backend/`
- Runs on port 8000
- Includes hot-reload for development
- Pure API service (no static file serving)

### Frontend (Vue.js + Nginx)
- Located in `./frontend/`
- Built with Node.js and served with Nginx
- Runs on port 3000 (Nginx port 80 mapped to 3000)
- Handles SPA routing and API proxying

## Benefits of This Setup

1. **True Separation**: Frontend and backend are completely decoupled
2. **Production-Ready**: Uses Nginx for static file serving (much faster than FastAPI)
3. **Easy Development**: Single command to start everything
4. **Scalable**: Can easily scale frontend and backend independently
5. **Professional**: Mirrors real production deployments