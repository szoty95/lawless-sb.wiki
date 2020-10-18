# Verification

## C++ Parser

### Functional testing:

**Google Test**: Unit tests for the modules. Test the function parameters, return values, class creation and member functions.

### Security testing

  **Valgrind**: Analyse memory patterns to find memory leaks, canaries and corrupted sections of memory.

   **afl**: Perform fuzz input testing in the native component. Analyze if the module crashes, when specific inputs given. 

**cppcheck**: Static analysis on the c++ code.

**Code review**: Search potential vulnerabilities by reading the code.

### Potential vulnerability

- Memory corruption

- Missing input validation

## Backend (Java- Spring Boot)

### Functional testing:

**JUnit**: Unit tests for the modules. Test the function parameters, return values, class creation and member functions.

### Security testing

**Spotbugs**: Run analysis on the whole backend system search for leaks, injection vulnerabilities and bugs in the code.

### Potential vulnerability

- Database injection

- Bugs in the authentication

- Not authorized endpoints or wrong authorization level on the endpoints

- Missing data validation

## Frontend

### Functional testing:

- **Snapshot testing**: Create a snapshot from the DOM tree and run test to see which part of the rendered DOM changes.
- **Unit test**: Test simple functions and components with unit tests. 

### Security testing:

- **SonarQube**: Run analysis on the whole frontend system search for security vulnerability and potential bugs
- **ESLint, Prettier**: Static analysis tools, help maintain the fronted codebase readability and secure coding style by linting.

### Potential vulnerability

- Inner HTML can cause XSS vulnerability
- Enabling Cross Origin Requests is unsafe
- Embedded frame, script tags are vulnerable
- Cookie handling
- Local or session storage
- HTTP communication should be avoided


## Application:
- Stress test
- Penetration test: 
  - Authentication 
  - Authorization
  - XSS
  - Database injections


## Key features to test

* Authentication 
* Authorization
* Logging (Auditing)
* Injections
* Memory corruption
