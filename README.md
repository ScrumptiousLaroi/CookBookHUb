# Recipe Sharing Platform

## Overview

This project is designed to provide users with a platform for sharing their recipe ideas. Users have the ability to view, create, edit, and delete recipes. Additionally, the platform supports searching for recipes posted by other users.

## Technologies Used

- **Spring Boot Framework** (v3.0.5)
- **Hibernate ORM Tool** (v6.1.7.Final)
- **MySQL Database** (v8.0.22)
- **Maven** (Build Tool)
- **Java 17**
- **DAO Pattern for Data Access**
- **Annotated POJOs and Controllers**

## Features

- **User Roles:**
  - **Admin:** Manages the entire website, including viewing user data, promoting users to admin, and deleting users.
  - **Registered User:** Can post, edit, and delete their own recipes after logging in. Can also favorite recipes.
  - **Guest User:** Can only view recipes and cannot post any recipe.

- **Recipe Management:**
  - Create, Read, Update, Delete (CRUD) operations for recipes
  - Add ingredients and categories to recipes
  - Search recipes by title or ingredients
  - Rate and review recipes
  - Favorite recipes

## Prerequisites

Before running this application, ensure you have the following installed:

1. **Java Development Kit (JDK) 17 or higher**
   - Download from: https://www.oracle.com/java/technologies/downloads/
   - Verify installation: `java -version`

2. **Apache Maven**
   - Download from: https://maven.apache.org/download.cgi
   - Verify installation: `mvn -version`

3. **MySQL Database Server**
   - Download from: https://dev.mysql.com/downloads/mysql/
   - Ensure MySQL is running on `localhost:3306`

## Setup Instructions

### Step 1: Database Configuration

1. **Install and Start MySQL Server**
   ```bash
   # On macOS with Homebrew
   brew install mysql
   brew services start mysql
   
   # Or start manually
   mysql.server start
   ```

2. **Configure Database Connection**
   
   The application is pre-configured to connect to MySQL with the following settings in `src/main/resources/hibernate.cfg.xml`:
   - **Database URL:** `jdbc:mysql://localhost:3306/recipe_db?createDatabaseIfNotExist=true`
   - **Username:** `root`
   - **Password:** `qwqw1212`
   
   **Important:** Update the password in `/src/resources/hibernate.cfg.xml` to match your MySQL root password:
   ```xml
   <property name="connection.password">YOUR_MYSQL_PASSWORD</property>
   ```

3. **The database will be created automatically** when you first run the application (due to `createDatabaseIfNotExist=true` parameter).

### Step 2: Build the Project

Navigate to the project root directory and build the project using Maven:

```bash
cd /path/to/recipe_sharing_platform
mvn clean install
```

This will:
- Download all required dependencies
- Compile the source code
- Run tests
- Create a JAR file in the `target/` directory

### Step 3: Run the Application

You have three options to run the application:

**Option 1: Using Maven Spring Boot Plugin (Recommended)**
```bash
mvn spring-boot:run
```

**Option 2: Using the Maven Wrapper (Unix/Mac)**
```bash
./mvnw spring-boot:run
```

**Option 3: Using the Maven Wrapper (Windows)**
```bash
mvnw.cmd spring-boot:run
```

**Option 4: Run the JAR file directly**
```bash
java -jar target/recipe-0.0.1-SNAPSHOT.jar
```

### Step 4: Verify Application is Running

Once the application starts successfully, you should see output similar to:
```
Started RecipeApplication in X.XXX seconds
```

The application will be running on: **http://localhost:8080**

## API Endpoints

The application exposes RESTful API endpoints under the `/api` prefix:

### User Management
- `POST /api/signup` - Register a new user
- `POST /api/login` - User login
- `POST /api/logout` - User logout
- `GET /api/current-user` - Get current logged-in user
- `GET /api/user` - Get all users (Admin only)
- `GET /api/user/{id}` - Get user by ID
- `PUT /api/user/{id}` - Update user
- `DELETE /api/user/{id}` - Delete user (Admin only)
- `POST /api/user/{userId}/promote` - Promote user to admin (Admin only)

### Recipe Management
- `GET /api/getAllRecipes` - Get all recipes
- `POST /api/recipe` - Create a new recipe
- `PUT /api/recipe/{id}` - Update a recipe
- `DELETE /api/recipe/{id}` - Delete a recipe
- `GET /api/recipes/search?q={query}` - Search recipes by title
- `GET /api/recipes/searchbyingredient?q={query}` - Search recipes by ingredient
- `GET /api/user/{userId}/recipes` - Get recipes by user
- `POST /api/user/{userId}/favorites/add` - Add recipe to favorites

### Category Management
- `GET /api/categories` - Get all categories
- `POST /api/category` - Create a new category
- `POST /api/recipe/addCategory` - Add category to recipe

## Testing the Application

### Using cURL

**Register a new user:**
```bash
curl -X POST http://localhost:8080/api/signup \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "email": "test@example.com",
    "password": "password123"
  }'
```

**Login:**
```bash
curl -X POST http://localhost:8080/api/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "password": "password123"
  }'
```

**Get all recipes:**
```bash
curl http://localhost:8080/api/getAllRecipes
```

### Using a REST Client

You can also use tools like:
- **Postman** - https://www.postman.com/
- **Insomnia** - https://insomnia.rest/
- **VS Code REST Client Extension**

## Troubleshooting

### Common Issues:

1. **Port 8080 already in use**
   - Change the port in `src/main/resources/application.properties`:
     ```properties
     server.port=8081
     ```

2. **Database connection failed**
   - Ensure MySQL is running: `mysql.server status`
   - Verify credentials in `hibernate.cfg.xml`
   - Check if port 3306 is accessible

3. **Build failed - dependencies not downloaded**
   - Clear Maven cache: `mvn clean`
   - Try building again: `mvn clean install -U`

4. **Java version mismatch**
   - Check Java version: `java -version`
   - Ensure JDK 17 or higher is installed

## Implementation Details

This project leverages modern Java enterprise technologies:

### Key Components:

- **Annotated POJOs and Controllers:** Simplify the development process with minimal configuration and dependency requirements.
- **Hibernate:** Manages the mapping between Java objects and relational database tables, offering transaction management and caching features.
- **DAO Pattern:** Facilitates easy changes in data sources when necessary by detaching business logic from data access logic.
- **Spring Security:** Handles authentication and session management.
- **RESTful API Design:** Clean and intuitive API endpoints following REST principles.

### Architecture:

- **Model Layer:** Contains entity classes (User, Recipe, Ingredient, Rating, Category)
- **DAO Layer:** Data Access Objects for database operations
- **Service Layer:** Business logic implementation
- **Controller Layer:** REST API endpoints and request handling

## Development

### Project Structure:
```
recipe_sharing_platform/
├── src/main/java/com/esd/recipe/
│   ├── RecipeApplication.java         # Main application entry point
│   ├── controller/                    # REST API controllers
│   ├── dao/                          # Data Access Objects
│   ├── model/                        # Entity classes
│   ├── service/                      # Business logic services
│   └── util/                         # Utility classes
├── src/main/resources/
│   ├── application.properties        # Spring Boot configuration
│   └── hibernate.cfg.xml            # Hibernate configuration
└── pom.xml                          # Maven dependencies
```

### Running Tests:
```bash
mvn test
```

## Contributors

Developed as part of ESD (Enterprise Software Development) course project.

## License

This project is developed for educational purposes.

