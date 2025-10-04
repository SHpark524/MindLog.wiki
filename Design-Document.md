# 1. Document Revision History
| Version | Date | Description |
| --- | --- | --- |
| Rev 1.0 | 2025-10-05 | Initial version |

# 2. System Design
## 2.1 System Architecture
### 2.1.1 high-level architecture
![High_Level_Architecture](https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/940a231b824f6fe2411d8c4525df94f6004d4233/docs/images/High_Level_Architecture.png?raw=true)

 The Frontend consists of native Android applications developed using Kotlin and leveraging Retrofit for robust API communication. The robust Backend is built with FastAPI for high performance, virtualized using Poetry for dependency management, and utilizes SQLAlchemy to interface with a managed MySQL database on AWS RDS. The entire backend service is containerized with Docker and deployed on AWS EC2 instances. For file management, AWS S3 is used for secure and scalable image uploads. A key feature is the integrated AI system: image generation utilizes Stable Diffusion running on a dedicated NVIDIA GPU server, while various generative tasks are handled via the OpenAI API.  

## 2.2 Class Diagrams and and Data Models
### 2.2.1 Frontend Class Diagram
![frontend_class_diagram](https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/4e46f942af7fd7e6c7795e166da22b30c372dfc3/docs/images/%5BSWPP%5D%20Class%20Diagram-android.drawio.png?raw=true)

### 2.2.2 Backend Class Diagram
![backend_class_diagram](https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/4e46f942af7fd7e6c7795e166da22b30c372dfc3/docs/images/%5BSWPP%5D%20Class%20Diagram-backend.drawio.png?raw=true)

### 2.2.3 DB Model
![er_diagram](https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/4e46f942af7fd7e6c7795e166da22b30c372dfc3/docs/images/mermaid-erdiagram.png?raw=true)

## 2.3 Implementation Details: Frontend
| **Class** | **Method** | **Parameters** | **return** | **Description** |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |

## 2.4 Implementation Details: Backend
### 2.4.1 API
| **Name** | **Domain** | **Method** | **URL** |
| --- | --- | --- | --- |
| Signup | Auth | POST | /auth/signup |
| Login | Auth | POST | /auth/login |
| Logout | Auth | POST | /auth/logout |
| Verify Access Token | Auth | POST | /auth/verify |
| Refresh Token | Auth | POST | /auth/refresh |
| Get my user information  | User | GET | /user/me |
- Auth
    - Signup
        - endpoint: `/auth/signup`
        - request
            
            ```json
            {
              "login_id": "string",
              "password": "string",
              "username": "string"
            }
            ```
            
        - response
            
            ```json
            {
              "ok": true,
              "data": {
                "access": "string",
                "refresh": "string"
              },
              "error": null
            }
            ```
            
    - Login
        - endpoint: `/auth/login`
        - request
            
            ```json
            {
              "login_id": "string",
              "password": "string"
            }
            ```
            
        - response
            
            ```json
            {
              "ok": true,
              "data": {
                "access": "string",
                "refresh": "string"
              },
              "error": null
            }
            ```
            
    - Logout
        - endpoint: `/auth/logout`
        - request
            
            ```json
            {
              "refresh": "string"
            }
            ```
            
        - response
            
            ```json
            {
              "ok": true,
              "data": {
            	  "status": "success"
            	}, 
              "error": null
            }
            ```
            
    - Verify Access Token
        - endpoint: `/auth/verify`
        - request
        - response
    - Refresh Token
        - endpoint: `/auth/refresh`
        - request
            
            ```json
            {
              "refresh": "string"
            }
            ```
            
        - response
            
            ```json
            {
              "ok": true,
              "data": {
                "access": "string",
                "refresh": "string"
              },
              "error": null
            }
            ```
            
- User
    - Get my user information
        - endpoint: `/user/me`
        - request
        - response
            
            ```json
            {
              "ok": true,
              "data": {
                "login_id": "string",
                "username": "string"
              },
              "error": null
            }
            ```

# 3. Testing Plan
## 3.1 Unit Testing & Integration Testing
TBD
## 3.2 Acceptance Testing
TBD