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
> We call the deleteParsedFiles().

Expected output:
> We expect that the parsed files will be removed after the test.

Result:
> The file were deleted successfully.
>
>The test has **PASSED**.

### 9.) Update Caff Response
Input:
> We call the update() with the corresponding data.
>
> `public UpdateCaffResponse update(UserDetails userDetails, UpdateCaffRequest request)`

Expected output:
> We expect that the dedicated CaffResponse will be updated.

Result:
> The Caff was successfully updated.
>
>The test has **PASSED**.

### 10.) Delete Caff Response
Input:
> We call the delete() with the corresponding data.
>
> `public DeleteCaffResponse delete(UserDetails userDetails, Long id)`

Expected output:
> We expect that the dedicated CaffResponse will be removed.

Result:
> The CaffResponse was removed successfully.
>
>The test has **PASSED**.

### 11.) Get deatils of Caff Response
Input:
> We call the details() with an existing id.
>
> `public DetailsCaffResponse details(Long id)`

Expected output:
> We expect to get the details of the Caff response with the corresponding id.

Result:
> We got the informations of the right Caff response.
>
>The test has **PASSED**.

### 12.) Get a preview picture
Input:
> We call the getPicture() with an existing id.
>
> `public CaffPictureResponse getPicture(Long id)`

Expected output:
> We expect to get the picture with the corresponding id.

Result:
> We got the expected picture.
>
>The test has **PASSED**.

### 13.) Get the List of Caffs
Input:
> We call the detailsAll().
>
> `public DetailsAllCaffResponse detailsAll()`

Expected output:
> We expect to get the DetailsAllCaffResponse object with the right informations.

Result:
> We got the object with the corresponding attributes.
>
>The test has **PASSED**.

### 14.) Add comment
Input:
> We call the commentAdd() with the corresponding parameters.
>
> `public CommentAddCaffResponse commentAdd(UserDetails userDetails, CommentAddCaffRequest request)`

Expected output:
> We expect the comment to be added to the corresponding Caff file.

Result:
> The comment was added successfully.
>
>The test has **PASSED**.

### 15.) Read the bytes of a file
Input:
> We call the readBytesOfFile() with an existing File. 

Expected output:
> We expect to get the array of bytes that the file consists of.

Result:
> We got the expected array.
>
>The test has **PASSED**.

### 16.) Save Caff file location
Input:
> We call the saveCafftoLocal() with existing data.
>
> `private void saveCafftoLocal(MultipartFile multipartFileCaff)`

Expected output:
> We expect that the Caff file's path get added successfully.

Result:
> The rootDirectory was successfully updated.
>
>The test has **PASSED**.

### 17.) Parse a Caff file
Input:
> We call the parseCaff() with a normal Caff file.
>
> `private void parseCaff(Caff caff, MultipartFile multipartFileCaff)`

Expected output:
> We expect that the parse will be successful..

Result:
> The parsing was successfully made.
>
>The test has **PASSED**.

### 18.) Parse a faulty Caff file
Input:
> We call the parseCaff() with a faulty Caff file. 
>
> `private void parseCaff(Caff caff, MultipartFile multipartFileCaff)`

Expected output:
> We expect a LawlessException, because the file was faulty.

Result:
> We got the expected exception.
>
>The test has **PASSED**.


***

## Security Testing

### SpotBugs
We have run analysis on the whole backend system to find the potential leaks, bugs and injection vulnerabilities in our code.

Here is what we have found:

![image](https://user-images.githubusercontent.com/37378045/100551905-0243c600-3284-11eb-9cec-7ba40b9658c7.png)

### Potential vulnerabilities
* Database injection:  

Spring Data JPA uses bind parameters for all its features. There is very little String concatenation going on and that only with stuff that doesn't come from end-users. Therefore Spring Data JPA is secure against SQL injection. We only use JPA's.save() method, and we don't construct any queries by ourself.

Result:
>
>The vulnerability defence is **WORKING**.

* Stealing admin's rights:
Users can only register "User" role through API. Creating Admin user is only possible after modifying the database itself. So it is safe for registration. But if a user steals the logged in admin Token or password, then it is possible to get admin rights.

Result:
>
>The vulnerability is **OPEN**, but it is not likely.

* Not authenticated endpoints:
 
The following code shows, that we specified explicitly where we don't need the authentication data, for example, to get the Caff metadata or to register a user. Any else request needs to be authenticated before use. 

```java
    protected void configure(HttpSecurity http) throws Exception {
        http.cors().and().csrf().disable()
                .exceptionHandling().authenticationEntryPoint(unauthorizedHandler).and()
                .sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS).and()
                .authorizeRequests().antMatchers("/api/auth/login").permitAll()
                .antMatchers("/api/auth/register").permitAll()
                .antMatchers("/api/caff/details").permitAll()
                .antMatchers("/api/caff/picture").permitAll()
                .antMatchers("/api/caff/detailsAll").permitAll()
                .anyRequest().authenticated();

        http.addFilterBefore(authenticationJwtTokenFilter(), UsernamePasswordAuthenticationFilter.class);
    }
```


Result:
>
>The vulnerability defence is **WORKING**.

* Missing Data validation:

The requests are working through Spring's API. These request must have the proper information, the fields must be in the request otherwise the server gives back exception.

Result:
>
>The vulnerability defence is **WORKING**.
