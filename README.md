# Library Management App

## Overview
Library Management App is a full-stack MERN application with GraphQL, designed to manage books and borrowing records efficiently. This project demonstrates production-ready architecture deployed on AWS EC2 with PM2 and Nginx, along with clear documentation.

The application includes:

- Backend: Node.js + Express + GraphQL  
- Frontend: React + Vite  
- Database: MongoDB Atlas  

It is fully documented and explained in a Medium article: [Deploying a Production-Ready Library Management App on AWS](https://medium.com/@lamido361/deploying-a-production-ready-library-management-app-on-aws-c40282089973)

---

## Tech Stack
- Frontend: React (Vite)  
- Backend: Node.js + Express + GraphQL  
- Database: MongoDB Atlas  
- Cloud: AWS EC2  
- Process Management: PM2  
- Web Server: Nginx  

---

## Features
- Add, update, and delete books  
- Borrowing and returning management  
- User authentication (Admin / Librarian)  
- GraphQL API for flexible queries  

---

## Deployment
- Backend deployed on AWS EC2  
- PM2 used for process management  
- Nginx configured as reverse proxy  
- Environment variables for sensitive data  
- Frontend built using Vite (dist folder can be hosted on S3 or CloudFront in future)

---

## Documentation
- Architecture details: [ARCHITECTURE.md](ARCHITECTURE.md)  
- Medium article: [Read the full post](https://medium.com/@lamido361/deploying-a-production-ready-library-management-app-on-aws-c40282089973)

---

## Future Improvements
- Add Auto Scaling Group (ASG) for backend  
- Integrate Elastic Load Balancer (ELB)  
- CI/CD pipeline for automated deployment  
- Enable HTTPS using SSL certificates  
- Monitoring with AWS CloudWatch or Prometheus  

---

## Author
Muhammad Lamido
