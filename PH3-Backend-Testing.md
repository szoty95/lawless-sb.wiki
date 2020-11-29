# Documentation for the Backend Tests

## Functional Testing

### 1.) Get User
Input:
> We call the getUserSafely() with an existing User's data. 

Expected output:
> We expect to get back the User we were looking for.

Result:
>We got the corresponding User.
>
>The test has **PASSED**.

### 2.) Get a non-existing User
Input:
> We call the getUserSafely() with an non-existing User's data. 

Expected output:
> We expect to get a LawlessException with the message "Cant fint user".

Result:
> We got the expected exception.
>
>The test has **PASSED**.

### 3.) Get a CAFF file
Input:
> We call the getCaffSafely() with an existing Caff Id. 

Expected output:
> We expect to get the Caff we were looking for.

Result:
> We got the expected Caff file.
>
>The test has **PASSED**.

### 4.) Get a faulty Caff file
Input:
> We call the getCaffSafely() with an non-existing Caff Id. 

Expected output:
> We expect to get a LawlessException with the message "Cant fint caff".

Result:
> We got the expected exception.
>
>The test has **PASSED**.

### 5.) Get OsName on Windows
Input:
> We call the getOsName() when running the program on Windows.
>
> After that we run the isWindows(). 

Expected output:
> We expect that the getOsName() returns with "Windows".
>
> We expect that the isWindows() returns with TRUE.

Result:
> We got the expected String and the expected TRUE value.
>
>The test has **PASSED**.

### 6.) Get OsName on Linux
Input:
> We call the getOsName() when running the program on Linux.
>
> After that we run the isWindows(). 

Expected output:
> We expect that the getOsName() returns with "Linux".
>
> We expect that the isWindows() returns with FALSE.

Result:
> We got the expected String and the expected FALSE value.
>
>The test has **PASSED**.

### 7.) Create a CreateCaffResponse
Input:
> We call the create() with existing data.
>
> `public CreateCaffResponse create(UserDetails userDetails, CreateCaffRequest request, MultipartFile caffFile)`

Expected output:
> We expect that the creation is successful.

Result:
> The creation was successful.
>
>The test has **PASSED**.

### 8.) Delete parsed files
Input:
> We call the deleteParsedFiles() with a non-existing User's data.


Expected output:
> We expect to get a LawlessException with the message "Cant fint user".

Result:
> We got the expected exception.
>
>The test has **PASSED**.

### 9.) Update Caff Response
Input:
> We call the getUserSafely() with an non-existing User's data. 

Expected output:
> We expect to get a LawlessException with the message "Cant fint user".

Result:
> We got the expected exception.
>
>The test has **PASSED**.

### 10.) Delete Caff Response
Input:
> We call the getUserSafely() with an non-existing User's data. 

Expected output:
> We expect to get a LawlessException with the message "Cant fint user".

Result:
> We got the expected exception.
>
>The test has **PASSED**.

### 11.) Get deatils of Caff Response
Input:
> We call the getUserSafely() with an non-existing User's data. 

Expected output:
> We expect to get a LawlessException with the message "Cant fint user".

Result:
> We got the expected exception.
>
>The test has **PASSED**.

### 12.) Get a preview picture
Input:
> We call the getUserSafely() with an non-existing User's data. 

Expected output:
> We expect to get a LawlessException with the message "Cant fint user".

Result:
> We got the expected exception.
>
>The test has **PASSED**.

### 13.) Get the List of Caffs
Input:
> We call the getUserSafely() with an non-existing User's data. 

Expected output:
> We expect to get a LawlessException with the message "Cant fint user".

Result:
> We got the expected exception.
>
>The test has **PASSED**.

### 14.) Read the bytes of a file
Input:
> We call the getUserSafely() with an non-existing User's data. 

Expected output:
> We expect to get a LawlessException with the message "Cant fint user".

Result:
> We got the expected exception.
>
>The test has **PASSED**.

### 15.) Save Caff file locally
Input:
> We call the getUserSafely() with an non-existing User's data. 

Expected output:
> We expect to get a LawlessException with the message "Cant fint user".

Result:
> We got the expected exception.
>
>The test has **PASSED**.

### 16.) Parse a Caff file
Input:
> We call the getUserSafely() with an non-existing User's data. 

Expected output:
> We expect to get a LawlessException with the message "Cant fint user".

Result:
> We got the expected exception.
>
>The test has **PASSED**.

### 17.) Parse a faulty Caff file
Input:
> We call the getUserSafely() with an non-existing User's data. 

Expected output:
> We expect to get a LawlessException with the message "Cant fint user".

Result:
> We got the expected exception.
>
>The test has **PASSED**.


***
