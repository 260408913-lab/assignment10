# Assignment 10 — Reading List (MongoDB + Mongoose + Authors)

A full-stack Reading List application built with **React (Vite)**, **Node.js + Express 5 (ES modules)**, **MongoDB 8 (Docker Compose)**, and **Mongoose**. Books and authors are stored in MongoDB, every book references an author via `ObjectId` with `populate`, tags are embedded in each book, and the API supports filtering, sorting, and paging with `X-Total-Count`.

*(If using MongoDB Atlas instead of Docker Desktop, state that here at the top.)*

---

## 1. How to Install and Run

### Prerequisites
- Node.js (current LTS)
- Docker Desktop (or a MongoDB Atlas cluster)

### Database (MongoDB via Docker Compose)
From the repository root:
```bash
docker compose up -d