# Spring Boot Application

This is a Spring Boot application that automatically calls a specified POST endpoint on startup and executes a SQL query based on the registration number.

## Project Structure

```
springboot-app
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com
│   │   │       └── example
│   │   │           └── springbootapp
│   │   │               ├── SpringbootAppApplication.java
│   │   │               ├── service
│   │   │               │   └── EndpointCallerService.java
│   │   │               ├── repository
│   │   │               │   └── RegistrationRepository.java
│   │   │               └── model
│   │   │                   └── Registration.java
│   │   └── resources
│   │       ├── application.properties
│   │       └── schema.sql
│   └── test
│       └── java
│           └── com
│               └── example
│                   └── springbootapp
│                       └── SpringbootAppApplicationTests.java
├── pom.xml
└── README.md
```

## Setup Instructions

1. **Clone the repository**:
   ```
   git clone <repository-url>
   cd springboot-app
   ```

2. **Build the project**:
   ```
   mvn clean install
   ```

3. **Configure the application**:
   Update the `src/main/resources/application.properties` file with your database connection settings.

4. **Run the application**:
   ```
   mvn spring-boot:run
   ```

## Usage

Upon startup, the application will automatically call the specified POST endpoint and execute a SQL query based on the registration number. Ensure that the endpoint is accessible and properly configured in the `EndpointCallerService`.

## Dependencies

This project uses Maven for dependency management. The required dependencies are specified in the `pom.xml` file.

## Testing

Unit tests are included in the `src/test/java/com/example/springbootapp/SpringbootAppApplicationTests.java` file to ensure the application context loads correctly and other functionalities work as expected. Run the tests using:
```
mvn test
```

## License

This project is licensed under the MIT License. See the LICENSE file for details.