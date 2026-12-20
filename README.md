# Multi-Environment Application Deployment

## 1. Project Overview

This project demonstrates the containerization and deployment of a Multi-Environment Ticket Management Application using Docker and Docker Compose.

The application contains:
- React frontend served using Nginx.
- Flask Development backend.
- Flask Production backend.
- MongoDB database for persistent storage.

Both backend environments use separate MongoDB databases to maintain environment isolation.

## 2. Technologies Used

- Docker
- Docker Compose
- Python 3.11
- Flask
- React
- Node.js 20
- Nginx Alpine
- MongoDB 7.0
- PowerShell

## 3. Project Structure

```text
MultienvApp/
│
├── backend/
│   ├── dev/
│   │   ├── app.py
│   │   ├── requirements.txt
│   │   └── Dockerfile
│   │
│   └── prod/
│       ├── app.py
│       ├── requirements.txt
│       └── Dockerfile
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── Dockerfile
│   └── nginx.conf
│
├── config/
│   ├── dev.env
│   └── prod.env
│
├── screenshots/
├── submission/
│   └── submission-info.txt
│
├── docker-compose.yml
├── README.md
└── LICENSE
```

## 4. Environment Configuration

Development configuration (`config/dev.env`):

```env
MONGO_URI=mongodb://mongodb:27017/dev_db
```

Production configuration (`config/prod.env`):

```env
MONGO_URI=mongodb://mongodb:27017/prod_db
```

Separate databases are configured for Development and Production.

MongoDB is accessed internally using the Docker Compose service name `mongodb`.

## 5. Docker Container Configuration

| Service | Technology | Host Port |
|---|---|---|
| Frontend | React + Nginx | 3000 |
| Development Backend | Flask | 3001 |
| Production Backend | Flask | 3002 |
| MongoDB | MongoDB 7.0 | Internal 27017 |

## 6. Docker Deployment

### Prerequisites

- Windows 10/11 or Linux
- Docker Desktop
- Docker Compose
- Git

### Build and Start Containers

Navigate to the project directory:

```powershell
cd C:\Users\DELL\Desktop\MultienvApp
```

Build images and start all services:

```powershell
docker compose up --build -d
```

### Verify Running Containers

```powershell
docker compose ps
```

### View Container Logs

```powershell
docker compose logs
```

### Stop the Application

```powershell
docker compose down
```

The MongoDB data volume is retained when containers are stopped using this command.

## 7. Frontend Access

Open the following URLs in a browser:

| Environment | URL |
|---|---|
| Main Homepage | http://localhost:3000 |
| Development | http://localhost:3000/dev |
| Production | http://localhost:3000/prod |

The React frontend is built using a multi-stage Docker build.

Node.js is used during the build stage, and Nginx Alpine serves the generated production files.

A custom Nginx configuration supports frontend routing.

## 8. Backend API Endpoints

Development API:

```text
http://localhost:3001/api/tickets
```

Production API:

```text
http://localhost:3002/api/tickets
```

Test the Development API:

```powershell
Invoke-RestMethod http://localhost:3001/api/tickets
```

Test the Production API:

```powershell
Invoke-RestMethod http://localhost:3002/api/tickets
```

The API responses identify the corresponding environment.

## 9. Database and Persistence

MongoDB runs as a separate Docker container.

A named Docker volume (`mongodb_data`) is configured to persist database data.

The Development and Production backends use separate databases:

- dev_db
- prod_db

The MongoDB health check verifies database availability before the backend services start.

## 10. Testing and Verification Results

The following tests were performed successfully:

| Test Case | Expected Result | Status |
|---|---|---|
| Docker image build | Images built successfully | PASS |
| MongoDB container | Healthy | PASS |
| Development backend | Running on port 3001 | PASS |
| Production backend | Running on port 3002 | PASS |
| Frontend container | Running on port 3000 | PASS |
| Homepage | Loads successfully | PASS |
| Development page | Loads successfully | PASS |
| Production page | Loads successfully | PASS |
| Development API | Returns Development environment | PASS |
| Production API | Returns Production environment | PASS |

Note: The API currently returns an empty task collection because no ticket records have been added.

## 11. Security Considerations

- Development and Production use separate database configurations.
- Use secure credentials for any externally accessible deployment.
- Do not commit database passwords, API keys, or other secrets.
- Use environment-specific configuration.
- Use production-grade settings and disable Flask debug mode for production deployment.

## 12. Conclusion

The Multi-Environment Application Deployment project successfully demonstrates containerization and orchestration of a React frontend, two Flask backend environments, and MongoDB using Docker Compose.

All four containers were started successfully, and frontend routing and both backend API endpoints were tested.

The project demonstrates Docker image creation, multi-stage builds, container networking, environment configuration, database persistence, and application deployment.