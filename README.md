# Student Performance Analytics System

## Overview
A comprehensive web-based system for analyzing student academic performance, tracking attendance, and generating performance reports with predictive insights.

## Features
- **Student Management**: Add, update, delete, and view student records
- **Performance Tracking**: Track marks, grades, and academic progress
- **Attendance Management**: Monitor and analyze student attendance patterns
- **Analytics Dashboard**: Visual representations of performance metrics
- **Report Generation**: Automated report generation with insights
- **Predictive Analysis**: ML-based performance prediction and recommendations

## Technologies Used
- **Backend**: Java 17, Spring Boot 3.1
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap 5
- **Database**: MySQL 8.0
- **Build Tool**: Maven
- **Version Control**: Git
- **Testing**: JUnit 5, Mockito
- **Additional**: Chart.js for visualizations

## System Requirements
- Java 17 or higher
- MySQL 8.0 or higher
- Maven 3.8+
- 4GB RAM minimum
- Modern web browser (Chrome, Firefox, Edge)

## Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/student-performance-analytics.git
cd student-performance-analytics
```

### 2. Database Setup
```sql
CREATE DATABASE student_analytics;
USE student_analytics;
```

Run the schema.sql file located in `src/main/resources/db/`

### 3. Configure Database Connection
Edit `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_analytics
spring.datasource.username=your_username
spring.datasource.password=your_password
```

### 4. Build the Project
```bash
mvn clean install
```

### 5. Run the Application
```bash
mvn spring-boot:run
```

### 6. Access the Application
Open browser and navigate to: `http://localhost:8080`

## Testing

### Run All Tests
```bash
mvn test
```

### Run Specific Test Class
```bash
mvn test -Dtest=StudentServiceTest
```

## Project Structure
```
student-performance-analytics/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/vit/analytics/
│   │   │       ├── controller/
│   │   │       ├── model/
│   │   │       ├── repository/
│   │   │       ├── service/
│   │   │       └── util/
│   │   └── resources/
│   │       ├── static/
│   │       ├── templates/
│   │       └── application.properties
│   └── test/
│       └── java/
├── docs/
│   ├── diagrams/
│   └── screenshots/
├── pom.xml
└── README.md
```

## Screenshots
![Dashboard](docs/screenshots/dashboard.png)
![Student List](docs/screenshots/student-list.png)
![Analytics](docs/screenshots/analytics.png)

## API Endpoints

### Student Management
- `GET /api/students` - Get all students
- `GET /api/students/{id}` - Get student by ID
- `POST /api/students` - Create new student
- `PUT /api/students/{id}` - Update student
- `DELETE /api/students/{id}` - Delete student

### Performance Management
- `GET /api/performance/{studentId}` - Get student performance
- `POST /api/performance` - Add performance record
- `GET /api/performance/analytics` - Get performance analytics

### Attendance Management
- `POST /api/attendance` - Mark attendance
- `GET /api/attendance/{studentId}` - Get attendance records
- `GET /api/attendance/report` - Generate attendance report

## Contributing
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License
This project is licensed under the MIT License - see the LICENSE file for details.

## Contact
Your Name - your.email@vitstudent.ac.in
Project Link: https://github.com/yourusername/student-performance-analytics
