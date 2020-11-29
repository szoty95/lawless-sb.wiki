# Documentation for the Frontend

The frontend code is written in React. We created the following features:
 
  * Login / Logout 
  * List animations
  * Details view of animation
  * Edit animation
  * Upload animation
  * Comments
  * Different view for Admin and User
  * Different view for logged in and logged out user


![image](https://user-images.githubusercontent.com/35693959/100552399-45ebff00-3287-11eb-93f5-0e5dcb7c6461.png)

 The logo on the left side of the header redirect to the list animations page. If the user not logged in there is a login button on the right side of the header.

![image](https://user-images.githubusercontent.com/35693959/100551309-e76f5280-327f-11eb-8d62-3a742d981de4.png)

In the login page the user have to add the username or email address and the password. Frontend send the password hashed to the backend.

![image](https://user-images.githubusercontent.com/35693959/100552463-9bc0a700-3287-11eb-91ab-162d1f2bc6f3.png)

If the user is logged in, he can upload new animation and logged out with the buttons on the right side of the header.

![image](https://user-images.githubusercontent.com/35693959/100551267-b55df080-327f-11eb-92ee-6272fe571f8c.png)

This is the start page of the application. The user can browse the animations. The animation cards are clickable and redirect to the detail view of the animation.

![image](https://user-images.githubusercontent.com/35693959/100551363-3b7a3700-3280-11eb-956f-7bc2e5853f92.png)

In the details page the user see additional information about the animation. If the user logged in can comment to the animation.

![image](https://user-images.githubusercontent.com/35693959/100551504-46819700-3281-11eb-9020-a36052e84880.png)

The user can edit or delete own uploaded animation. The admin able to edit and delete all of the animations.

![image](https://user-images.githubusercontent.com/35693959/100551331-0c63c580-3280-11eb-9d22-82e85ac42a49.png)

This is the upload animation modal. The uploaded file field is validated. The form only accept caff file under 50 Mb.



## SonarQube
  The frontend code is tested with SonarQube. The SonarQube don't signal any vulnerabilities in the code base. The Sonar had indicated 3 code smell in our code, we fixed this warnings. Besides that SonarQube show 90 code smell in the swagger generated code. 

![image](https://user-images.githubusercontent.com/35693959/100550782-9ad64800-327c-11eb-8b0a-ba8f23153fd6.png)

## ESLint, Prettier

We created Airbnb coding style ESlint config to the frontend code base. Running ESlint on the code base show 0 error and 9 warnings. We investigated these warning but none of them seems potential vulnerability.

![image](https://user-images.githubusercontent.com/35693959/100551217-89db0600-327f-11eb-9ea8-a832e68d514a.png)

## Sentry

We use Sentry to monitoring our application. It is very useful tool to diagnose, fix, and optimize the performance of code.

## Tests

We use jest test tool for test shallow rendering of the forms.

In the LoginForm we tested the username and password input fields. These are the test cases:
  * Test LoginForm rendering
  * Test user input form working
  * Username input change
  * Password change
  * Submit login form

We are tested the the RegistrationForm too:

  * Test RegisterForm rendering
  * Test user input form working
  * Username input change
  * Password1 change
  * Password2 change
  * Last Name change
  * First Name change
  * Email change

