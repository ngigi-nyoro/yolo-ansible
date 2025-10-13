# Yolo E-Commerce — Dockerized Full-Stack Application

This repository contains the **Yolo E-Commerce** project containerized using Docker.  
It includes a React frontend, Node.js/Express backend, and MongoDB database, all orchestrated with Docker Compose.

---

## Project Structure

```
yolo/
├── backend/        # Node.js + Express API
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── client/         # React frontend
│   ├── Dockerfile
│   ├── package.json
│   └── src/
├── docker-compose.yml
└── README.md
```

---

## Prerequisites

- [Docker](https://www.docker.com/get-started) installed
- [Docker Compose](https://docs.docker.com/compose/install/) installed
- Clone this repository to your local environment

---

## Setup & Configuration

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/yolo.git
cd yolo
```

### 2. Environment Variables

Create a `.env` file in the **backend** directory with the following content:

```env
MONGODB_URI=mongodb://yolo-mongo:27017/yolomy
```

---

## Docker Compose Setup

To run all services together:

```bash
docker compose up --build
```

Then open:
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- MongoDB: runs internally on port 27017

---

## Stopping and Cleaning Up

```bash
docker compose down
```

To remove all volumes (erases MongoDB data):
```bash
docker compose down -v
```

---

## Development Notes

- The backend waits for MongoDB before starting
- Both containers share a custom Docker network `yolo-network`
- Logs can be viewed via:
  ```bash
  docker compose logs -f
  ```