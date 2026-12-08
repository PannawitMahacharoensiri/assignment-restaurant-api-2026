# Assignment 2: Spring Boot Secured Web Application

## Description
The project is a full-stack secure web application built with **Spring Boot** (`restaurant-api-2026`) and **React + Vite** (`restaurant-frontend`) with the intention of learning and practicing Software Development Security by hand. The project features a Spring Web API with Spring Data (JPA), Spring API Authentication with JWT, Authorization, Input Validation, Error Handling, Logging, Pagination, Database Encryption, Single Signon using Google OAuth and lastly, usage of GlobalExceptionHandler and authorization log.

This project is part of material from the course name Software Development Security 01219325 by the Faculty of Engineering, Department of Computer Engineering, Kasetsart University.

---
## Acknowledgments 
The authors thank **Aj. Usa Sammapun** for providing <br> the course material, lab instructions 
and starter code via this [github](https://github.com/ladyusa/restaurant-api-2026) repository.

---

## Visual Preview (`inapp-sample-picture/`)

sample screenshots for this project are also included in [`inapp-sample-picture/`](inapp-sample-picture/):

| Feature | Screenshot |
| --- | --- |
| Frontend Login Page (Username/Password + Google) | [`Login-Frontend.png`](inapp-sample-picture/Login-Frontend.png) |
| Main Page After Login | [`Mainpage-after-login.png`](inapp-sample-picture/Mainpage-after-login.png) |
| Sign Up via Postman | [`SighUp-via-Postman.png`](inapp-sample-picture/SighUp-via-Postman.png) |
| Login via Postman | [`Login-via-Postman.png`](inapp-sample-picture/Login-via-Postman.png) |
| Create Restaurant (`POST`) via Postman | [`Post-data-via-Postman.png`](inapp-sample-picture/Post-data-via-Postman.png) |
| Input Validation Error Handling | [`Input-validation.png`](inapp-sample-picture/Input-validation.png) |
| Access Control & Role Logging | [`Access-control-log-example.png`](inapp-sample-picture/Access-control-log-example.png) |
| H2 Database Console | [`H2-Console.png`](inapp-sample-picture/H2-Console.png) |

---

## How to Run Locally

### Prerequisites
- Java 25 (or compatible JDK for Maven Wrapper)
- Node.js & npm

### 1. Configure Environment Variables
1. **Backend:** Copy `restaurant-api-2026/src/main/resources/.env.example` to `restaurant-api-2026/src/main/resources/.env` and fill in your values.
   - Ensure `restaurant-api-2026/src/main/resources/keystore.p12` exists for HTTPS on port `8443`.
2. **Frontend:** Copy `restaurant-frontend/.env.example` to `restaurant-frontend/.env` and set `VITE_GOOGLE_CLIENT_ID`.

### 2. Start the Backend (`https://localhost:8443`)
```bash
cd restaurant-api-2026
./mvnw spring-boot:run
```
*(On Windows PowerShell, use `.\mvnw.cmd spring-boot:run`.)*

- H2 Console: `https://localhost:8443/h2-console/`
- Log file: `restaurant-api-2026/log/restaurant-api.log`

### 3. Start the Frontend (`https://localhost:3001`)
```bash
cd restaurant-frontend
npm install
npm run dev
```

### 4. Run Backend Tests
```bash
cd restaurant-api-2026
./mvnw test
```

