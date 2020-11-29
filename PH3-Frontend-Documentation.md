# Documentation for the Frontend

The frontend code is written in React. We created the following features:
 
  * Login / Logout 
  * List animation
  * Details view of animation
  * Edit animation
  * Upload animation
  * Comments
  * Different view for Admin and User
  * Different view for logged in and logged out user


![image](https://user-images.githubusercontent.com/35693959/100551267-b55df080-327f-11eb-92ee-6272fe571f8c.png)
![image](https://user-images.githubusercontent.com/35693959/100551309-e76f5280-327f-11eb-8d62-3a742d981de4.png)
![image](https://user-images.githubusercontent.com/35693959/100551331-0c63c580-3280-11eb-9d22-82e85ac42a49.png)
![image](https://user-images.githubusercontent.com/35693959/100551363-3b7a3700-3280-11eb-956f-7bc2e5853f92.png)
![image](https://user-images.githubusercontent.com/35693959/100551504-46819700-3281-11eb-9020-a36052e84880.png)



## SonarQube
  The frontend code is tested with SonarQube. The SonarQube don't signal any vulnerabilities in the code base. The Sonar had indicated 3 code smell in our code, we fixed this warnings. Besides that SonarQube show 90 code smell in the swagger generated code. 

![image](https://user-images.githubusercontent.com/35693959/100550782-9ad64800-327c-11eb-8b0a-ba8f23153fd6.png)

## ESLint, Prettier

We created Airbnb coding style ESlint config to the frontend code base. Running ESlint on the code base show 0 error and 9 warnings. We investigated these warning but none of them seems potential vulnerability.

![image](https://user-images.githubusercontent.com/35693959/100551217-89db0600-327f-11eb-9ea8-a832e68d514a.png)

## Tests