# System Architecture - Library Management App

![Architecture Diagram](docs/images/library.drawio.png)

## 1. High-Level Design
This application is deployed in a secure and scalable architecture within a VPC, following a multi-tier design:

- Frontend: React + Vite  
- Backend: Node.js + Express + GraphQL on AWS EC2  
- Database: MongoDB Atlas  
- Static Assets: Optionally hosted on S3 + CloudFront  

---

## 2. Components

| Component | Description |
|-----------|-------------|
| Client (React) | Handles UI and communicates with GraphQL API |
| Server (Node/Express + GraphQL) | Serves API requests and business logic |
| MongoDB Atlas | Cloud-managed database |
| AWS EC2 | Hosts backend services |
| PM2 | Manages Node.js processes |
| Nginx | Reverse proxy for routing and SSL termination |

---

## 3. Network Design
- Public Subnet: Hosts future Load Balancer  
- Private Subnet: Hosts EC2 backend instances  
- Data Subnet: Database (MongoDB Atlas)  

Frontend communicates securely with backend via HTTPS. Backend communicates privately with the database.

---

## 4. High Availability & Scaling
- EC2 instances can be distributed across multiple Availability Zones (future ASG)  
- Load Balancer (planned) distributes traffic evenly  
- PM2 ensures automatic restart of backend processes  
- CPU-based scaling policies can be implemented in future  

---

## 5. Security
- Only frontend endpoints are publicly accessible  
- Backend EC2 instances are private  
- Database secured with IP whitelisting and credentials  
- Environment variables for sensitive data  

---

## 6. Future Enhancements
- Auto Scaling Group (ASG)  
- Elastic Load Balancer (ELB)  
- Frontend hosted on S3 + CloudFront with CDN  
- SSL/HTTPS for secure traffic  
- Monitoring and alerting with AWS CloudWatch  

---

## References
- Full Medium article: [Deploying a Production-Ready Library Management App on AWS](https://medium.com/@lamido361/deploying-a-production-ready-library-management-app-on-aws-c40282089973)  


---

## Author
Muhammad Lamido
