# GreenThumb - Empowering Urban Gardening and Sustainable Living
## **Objective:**
GreenThumb is a platform designed to promote urban gardening, sustainable living, and community-driven food production. It serves as a hub for individuals, communities, and organizations to collaborate, share knowledge, and access resources related to urban gardening and sustainable living practices. This project focuses on creating a robust backend API using Node.js, Express, MySQL, and other necessary libraries.

## **Key Features:**
we have 9 main features in our project: user- admin  API's,  Soil ( as external API),weather ( as external API),gardens ,guides,resource,crop-plans,volunteers,local-partners
We limited the access according to the role ( admin or user) : If the role is user then he is able to reach these CURD operations:
( login and /register) . 

If the role is Admain then he is able to reach these CURD operations:
( login and /register/get all user/get user by id /delete user) .  

if the admin logged in: He can do(Create /Update /delete/Get all / Get by Id) for all the features mentioned before besides these features .
If the user is the one who logs in, He can do (Get all / Get by Id) For All features.

the weather : [the website we used for the Weather external API](https://openweathermap.org/)   we enter the city name in vs code as an input and we get the weather on the postman as an output