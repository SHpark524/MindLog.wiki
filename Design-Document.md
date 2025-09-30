# 1. Document Revision History
| Version | Date | Description |
| --- | --- | --- |
| Rev 1.0 | 2025-09-23 | Initial version |

# 2. System Design
## 2.1 System Architecture
### 2.1.1 high-level architecture
![High_Level_Architecture](https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/940a231b824f6fe2411d8c4525df94f6004d4233/docs/images/High_Level_Architecture.png?raw=true)

 The Frontend consists of native Android applications developed using Kotlin and leveraging Retrofit for robust API communication. The robust Backend is built with FastAPI for high performance, virtualized using Poetry for dependency management, and utilizes SQLAlchemy to interface with a managed MySQL database on AWS RDS. The entire backend service is containerized with Docker and deployed on AWS EC2 instances. For file management, AWS S3 is used for secure and scalable image uploads. A key feature is the integrated AI system: image generation utilizes Stable Diffusion running on a dedicated NVIDIA GPU server, while various generative tasks are handled via the OpenAI API.  

### 2.1.2 MVC Diagram

## 2.2 Class Diagrams and and Data Models
### 2.2.1 Frontend Class Diagram

### 2.2.2 Backend Class Diagram

### 2.2.3 DB Model

## 2.3 Implementation Details: Frontend

## 2.4 Implementation Details: Backend
### 2.4.1 API


# 3. Testing Plan
## 3.1 Unit Testing & Integration Testing

## 3.2 Acceptance Testing