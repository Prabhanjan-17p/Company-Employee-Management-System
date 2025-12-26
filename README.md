# Company Employee Management System  
**Full Stack Management ⬩ React | Spring Boot | JWT | Role-Based Security**

A full-stack web application designed to manage company employees efficiently with secure authentication, authorization, and role-based access control. The application integrates a React frontend with a Spring Boot backend using JWT-based security.

🔗 **GitHub Repository:**  
https://github.com/Prabhanjan-17p/Company-Employee-Management-System

---
## 🚀 Features
- JWT-based Authentication & Authorization  
- Role-Based Access Control (ADMIN / USER)  
- Employee Management (CRUD Operations)  
- Secure REST APIs using Spring Security  
- React-based responsive frontend  
- Clean separation of frontend and backend  
---
## 🛠️ Tech Stack

### Frontend
- React.js  
- HTML5, CSS3  
- JavaScript (ES6+)  
- Axios  

### Backend
- Spring Boot  
- Spring Security  
- JWT (JSON Web Token)  
- Hibernate / JPA  
- RESTful APIs  

### Database
- MySQL  

### Tools
- Git & GitHub  
- Maven  
- Postman  
---

## 📂 Project Structure
```
Company-Employee-Management-System
│
├── backend/
│ ├── src/main/java/
│ │ └── com/nt/
│ │ ├── config/ # Application & Security configuration
│ │ ├── controller/ # REST Controllers
│ │ ├── entity/ # JPA Entities
│ │ ├── repository/ # Data Access Layer
│ │ ├── security/ # JWT & Spring Security
│ │ └── service/ # Business Logic
│ │
│ ├── src/main/resources/
│ │ ├── static/
│ │ ├── templates/
│ │ └── application.properties
│ │
│ ├── src/test/java/
│ ├── pom.xml
│ ├── mvnw
│ ├── mvnw.cmd
│ └── HELP.md
│
├── frontend/
│ ├── public/
│ │ ├── blackhole.webm
│ │ ├── instagram.png
│ │ ├── instagram2.png
│ │ ├── linkedin.svg
│ │ ├── mainicons.svg
│ │ ├── shiwanshSolutionsLogo.svg
│ │ ├── whatsapp.png
│ │ └── whatsapp2.png
│ │
│ ├── src/
│ │ ├── api/
│ │ │ └── axiosConfig.ts
│ │ │
│ │ ├── assets/
│ │ │ └── react.svg
│ │ │
│ │ ├── components/
│ │ │ ├── Layout.tsx
│ │ │ └── RequireAuth.tsx
│ │ │
│ │ ├── pages/
│ │ │ ├── Authentication.tsx
│ │ │ ├── Checkbox.tsx
│ │ │ ├── Country.tsx
│ │ │ ├── District.tsx
│ │ │ ├── ExportCSV.tsx
│ │ │ ├── ImageUpload.tsx
│ │ │ ├── LandingPage.tsx
│ │ │ ├── LandingPage.css
│ │ │ ├── Language.tsx
│ │ │ ├── Login.tsx
│ │ │ ├── MultiselectDropdown.tsx
│ │ │ ├── Pagination.tsx
│ │ │ ├── RadioButton.tsx
│ │ │ ├── Register.tsx
│ │ │ ├── Register.css
│ │ │ ├── Searching.tsx
│ │ │ ├── StarBackground.tsx
│ │ │ └── State.tsx
│ │ │
│ │ ├── App.tsx
│ │ ├── main.tsx
│ │ ├── vite-env.d.ts
│ │
│ ├── index.html
│ ├── package.json
│ ├── package-lock.json
│ ├── tsconfig.json
│ ├── tsconfig.app.json
│ ├── tsconfig.node.json
│ └── vite.config.ts
│
└── README.md
```

---

## 🔑 Roles & Permissions
| Role  | Access |
|------|--------|
| ADMIN | Add, Update, Delete Employees |
| USER  | View Employee Details, Add |
---
## ⚙️ Backend Setup (Spring Boot)

1. Clone the repository:
```bash
git clone https://github.com/Prabhanjan-17p/Company-Employee-Management-System.git
```
2. Open the backend folder in IntelliJ IDEA or Eclipse.
3. Configure MySQL in application.properties:
```
spring.datasource.url=jdbc:mysql://localhost:3306/company_db
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```
4. Run the backend:
```
mvn spring-boot:run
```
5. Backend runs at:
```
http://localhost:8080
```
---
## ⚙️ Frontend Setup (React)

1. Navigate to frontend directory:
```
cd frontend
```
2. Install dependencies:
```
npm install
```
3. Start React app:
```
npm start
```
4. Frontend runs at:
```
http://localhost:3000
```
---
## 🔐 JWT Authentication Flow
1. User logs in using credentials
2. Backend generates JWT token
3. Token is sent in Authorization header
4. Spring Security validates token
5. Access granted based on role
```
Authorization: Bearer <JWT_TOKEN>
```
---
## 🧪 API Testing
- Test APIs using Postman:
- POST /api/auth/login
- POST /api/auth/register
- GET /api/employees
- PUT /api/employees/{id}
- DELETE /api/employees/{id}
---
## 🎯 Future Enhancements
- Pagination and search functionality
- Refresh token support
- Docker deployment
- Email notifications
- Enhanced UI/UX
---
## 👨‍💻 Author
Prabhanjan Amanta
Full Stack Java Developer (Fresher)
MCA | NareshIT Hyderabad
  - 🔗 LinkedIn: https://www.linkedin.com/in/pravanjan-17p
  - 💻 GitHub: https://github.com/Prabhanjan-17p

⭐ Support
If you like this project, please ⭐ star the repository!
---









