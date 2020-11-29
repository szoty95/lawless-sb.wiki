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

### Service Logic layer
We need to satisfy the requirements coming from the frontend, so we need interfaces to communicate. The requirements are mostly database search or insert, so we didn't implement another Business Logic layer. After login, the user gets a Token, which is valid for 30 mins. He needs it for managing Caffs.
There are two main services:
* Auth: Login, Register, Authorize users.
* CAFF manage: Upload, parse, download, modify, delete Caffs.

Endpoints for auth (Root: /api/auth):
* /register: Register new user. Request body: ( username, email, first name, Lastname, password). After successful registration, the user gets a Bearer Token.
* /login: Login user. Request body: (username, email, password).
* /me: Get the user details in the response. 

Endpoints for Caff manage (Root: /api/caff):
* /create: Uploading caff file and parsing, saving to DB.
* /update: For modifying Caff metadata.
* /delete: For deleting caff file.
* /details: For getting the metadata of the Caff file.
* /detailsAll: For getting the metadata of all the uploaded Caff files.
* /picture: For getting the Preview picture of the Caff file.
* /commentAdd: For adding a Comment to the Caff file.

# Security

The whole backend uses JWT security. We are giving expiring tokens for the users, and they need to give back for managing caff files. 
We are showing the "bare" minimum for endpoints, for example, the /me endpoint only gives back the userpublic details, and not the password.
The password is stored in hash in the DB. The user can only modify their owned caff file, but the Admin can modify all. 
We are storing the caff file only for the parsetime in the server, after we transfer to the DB.