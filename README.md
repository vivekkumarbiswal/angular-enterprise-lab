# Angular Enterprise Lab (Angular 11, 13, 15)

This repository contains **three separate Angular applications** running on  
**Angular 11, Angular 13, and Angular 15**, each fully isolated using Docker.

The goal of this repo is to:
- Learn Angular deeply across versions
- Compare features and patterns between versions
- Avoid local Node / Angular version conflicts
- Follow enterprise-grade best practices

---

## 📁 Repository Structure

angular-enterprise-lab/
│
├── angular11/
│ └── enterprise-manager-11/ # Angular 11 application
│
├── angular13/
│ └── enterprise-manager-13/ # Angular 13 application
│
├── angular15/
│ └── enterprise-manager-15/ # Angular 15 application
│
├── .gitignore
└── README.md


Each Angular version:
- Has its **own source code**
- Uses its **own Docker image**
- Runs on its **own port**
- Is completely isolated from the others

---

## 🐳 Docker Images Used

The Angular runtime environments are provided via Docker images  
(published separately to Docker Hub).

| Angular Version | Docker Image | Node Version | Browser URL |
|-----------------|--------------|--------------|-------------|
| Angular 11 | `angular11` | Node 16 | http://localhost:4211 |
| Angular 13 | `angular13` | Node 16 | http://localhost:4213 |
| Angular 15 | `angular15` | Node 18 | http://localhost:4215 |

> Docker images contain **only tools/runtime**,  
> source code lives **only in Git**.

---

## ✅ Prerequisites

- Docker Desktop installed and running
- Git installed
- No local Angular or Node installation required

Verify Docker:
```bash
docker version
