https://www.javainuse.com/spring/boot-jwt

![image](https://user-images.githubusercontent.com/45788272/157853574-fa79727e-88eb-4b08-b930-0aa2d59c508e.png)


![image](https://user-images.githubusercontent.com/45788272/157853233-6b50bf2b-03c0-4929-89fa-c274f5cc702b.png)


# Generating JWT
![image](https://user-images.githubusercontent.com/45788272/157853319-75161e36-6b56-4199-a9e5-9efd6362030f.png)


![image](https://user-images.githubusercontent.com/45788272/157853353-8f4a5f85-93d1-4b59-901f-f3abb8e7117d.png)


## Validating JWT
![image](https://user-images.githubusercontent.com/45788272/157853713-13c58fe0-9fec-4145-ab9b-e8a9dda68030.png)


# Start the Spring Boot Application
## Generate a JSON Web Token -
Create a POST request with url localhost:8080/authenticate. Body should have valid username and password. In our case username is javainuse and password is password.
![image](https://user-images.githubusercontent.com/45788272/157856268-7e11f540-4110-449d-b47f-727911d0a256.png)

Respone : 
![image](https://user-images.githubusercontent.com/45788272/157856529-bbc130dd-64cd-476f-9f78-d6fc61d4c3a7.png)

## Validate the JSON Web Token
 Try accessing the url localhost:8080/hello using the above generated token in the header as follows
![image](https://user-images.githubusercontent.com/45788272/157856598-f3f98daf-0a44-4024-be66-f8f26c0c48dc.png)

![image](https://user-images.githubusercontent.com/45788272/157856617-a8e9a27d-d8d3-414c-b697-c4ab86f245e7.png)











