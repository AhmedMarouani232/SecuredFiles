# SecuredFiles

A secure file management Spring Boot application with user authentication and authorization capabilities.

## Key Features

- **User Management**: Complete user registration, authentication, and role-based access control
- **File Operations**: Secure file upload/download with 200MB file size limit
- **Email Integration**: SMTP-based email notifications using Gmail
- **RESTful APIs**: All endpoints under `/api/v1` context path
- **Scheduled Tasks**: Background processing capabilities
- **Error Handling**: Custom error pages and exception handling
- **API Documentation**: Swagger/OpenAPI integration for easy testing

## Core Architecture

- **Framework**: Spring Boot 3.0.3 with Java 17
- **Database**: MySQL with JPA/Hibernate ORM
- **Security**: JWT-based authentication with Spring Security
- **File Storage**: Local file system with configurable upload directory
- **Build Tool**: Maven

## Technologies Used

- **Spring Boot**: Application framework
- **Spring Security**: Authentication and authorization
- **Spring Data JPA**: Database operations
- **JWT**: Token-based authentication
- **MySQL**: Primary database
- **Spring Mail**: Email notifications
- **Swagger**: API documentation
- **Lombok**: Code generation for boilerplate reduction

## Getting Started

1. Ensure MySQL is running on localhost:3306
2. Configure database credentials in `application.properties`
3. Run the application using `mvn spring-boot:run`
4. Access Swagger UI at `http://localhost:8080/api/v1/swagger-ui/`

## Configuration

- **Database**: Update `spring.datasource.url`, `username`, and `password` in `application.properties`
- **Email**: Configure SMTP settings in `application.properties`
- **File Storage**: Set `file.upload-dir` for file storage location
