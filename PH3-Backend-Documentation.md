# Typical functions to be provided by the backend
The backend is a software layer in a full-stack application, what the frontend calls for functions. Our backend has written in a popular framework, the Spring. This framework provides an easy to install approach with well-supported community and well-maintained software repository for updates.
The backend provides these functions:
* User registration
* User login
* CAFF file upload
* CAFF file download 
* CAFF file search
* CAFF file delete for owner user
* Comment CAFF file
* Admins can modify every CAFF file metadata
* Admins can delete every CAFF file
* CAFF parsing (check Cpp CAFF parser)

# Environment
The backend uses Spring Boot v2.4.0, which is multiplatform. The code is in Java with Spring annotations. The Database is a PostgreSQL.

# Implementation
The application has a multilayer logic and implementation. In this section, we write down the main concepts and explain how the functions are implemented.

## Architecture

### DB layer
Check DB wiki page.

### DataAccess layer
We are using DAOs for easy database access, witch JPARepository. This provides a wide interface, with nearly zero additional or deep-implementation work.  
There are four DAOs:
* CaffRepository: Manages Caffs, searching, uploading, downloading, modifying...
* CommentRepository: Manages user comments
* RoleRepository: Manages user roles (User or Admin).
* UserRepository: Manages users, register, login, delete.

### Business Logic layer


### API layer
