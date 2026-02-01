# Multistage Docker Build Project

A hands-on project demonstrating Docker multi-stage builds to create smaller, optimized container images.

-----

## 🎯 What I Learned

- How to use multi-stage builds in Docker
- Reducing image size by separating build and runtime stages
- Writing efficient Dockerfiles
- Container optimization best practices

-----

## 🛠️ Technologies Used

![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

-----

## 📁 Project Structure

```
├── Dockerfile          # Multi-stage Dockerfile
├── src/                # Application source code
└── ...
```

-----

## 🚀 How to Run

```bash
# Build the image
docker build -t multistage-app .

# Run the container
docker run -p 3000:3000 multistage-app
```

-----

## 📚 Resources

This project was built as part of my training at **CoderTech Africa**.

-----

*Part of my DevOps learning journey* ☁️
