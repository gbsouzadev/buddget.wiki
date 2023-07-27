Context:
```mermaid
graph LR
  A[Spring Boot Application] -- Serves --> B[SPA]
  A -- Provides APIs --> B
  A -- Access to --> C[Database]
  A -- Sends Emails -->D[Email Server]
```

Container:
```mermaid
graph LR
    A[Client: SPA]
    B[Spring Boot Application]
    C[Database]
    D[Email Server]

    subgraph "Spring Boot Application (Container)"
        E[JWT Authentication]
        F[APIs]
        G[Spring Security]
    end 

    A -->|Uses| F(APIs)
    F -->|Secured by| E[JWT Authentication]
    F -->|Secured by| G[Spring Security]
    E -->|Verifies tokens| B[Spring Boot Application]
    B -->|Sends Queries| C[Database]
    B -->|Sends Emails| D[Email Server]
```

Component:
```mermaid
graph TD
    A[Controller] -- Makes use of --> B[Service]
    B -- Makes use of --> C[Repository]
    C -- Makes use of --> D[Model]
    A -- Validated by --> E[DTO]
    C -- Accesses --> F[Database]
    B -- Optionally makes use of --> G[Helper / Utility classes]
    B -- Secured by --> H[Spring Security]
    A -- Makes use of --> I[Error handling]

    subgraph "Spring Boot API (Component)"
        A>Controller]
        B[Service]
        C[Repository]
        D[Model]
        E[DTO]
        F[Database]
        G[Helper / Utility classes]
        H[Spring Security]
        I[Error handling]
    end
```
Hight level **Code** diagram
```mermaid
classDiagram
    Application -- Controller
    Controller -- UserController
    Controller -- UserDTO
    Application -- Service
    Service -- UserService
    UserService -- UserRepository
    UserService -- UserModel
    UserService -- UtilityClasses
    UserModel -- Repository
    UserRepository -- Database
    UserModel -- Model
    Application -- DTO
    Application -- Helper
    UtilityClasses -- Helper
    Application -- Configuration
    Configuration -- SecurityConfiguration
    SecurityConfiguration -- SpringSecurity
    Configuration -- CustomExceptionHandler
    CustomExceptionHandler -- Exception

    class Application{
        +start()
    }
    class Controller{
    }
    class UserController{
        +getUser()
        +createUser()
        +updateUser()
        +deleteUser()
    }
    class UserDTO{
        -private data
        +validate()
    }
    class Service{
    }
    class UserService{
        +getAllUsers()
        +getUserById()
        +modifyUser()
        +removeUser()
    }
    class UserRepository{
        +find()
        +save()
        +update()
        +delete()
    }
    class UserModel{
        -id
        -name
        -email
    }
    class UtilityClasses{
    }
    class SecurityConfiguration{
        +configure()
    }
    class CustomExceptionHandler{
        +handleException()
    }
```