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


### **the weather :**
 [the website we used for the Weather external API](https://openweathermap.org/)   we enter the city name in postman code as an input and we get the weather and also some information on the postman as an output

### **the Soil:** 
We Use Two Link For This feature [First Link ](https://opencagedata.com/dashboard ) , [Second Link](https://rest.isric.org/soilgrids/v2.0/docs) , we enter the city name in postman code as an input and we get the Soil Type and also some information on the postman as an output.

### **important note:**
 to have access to any of these features you have to sign in first the enter the authontication code .
how we handle if a non registed user is trying to access one of our functions:
![cc](https://github.com/AyaAwwad/nodesql/assets/145589225/3172fbde-698d-40f9-ad26-fab8dd9c14ad)

the provided code offers a secure, flexible, and maintainable approach to authentication within an application. By leveraging JWTs, middleware architecture, environment variables, token expiry, and error handling mechanisms, developers can implement robust authentication solutions that meet modern security standards and best practices.

### an example from the code to show how we used the roles

![rrr](https://github.com/AyaAwwad/nodesql/assets/145589225/04304b2e-05bc-4612-b036-5ddc6e59bb0d)

![tttttt](https://github.com/AyaAwwad/nodesql/assets/145589225/3cefac45-5511-475d-b2ad-7543e2ec273f)
### another example --> Admain Only can delete User By Id 
![adm](https://github.com/AyaAwwad/nodesql/assets/145589225/61e5f0d3-520b-4faa-a3c4-840016d293af)

![adm2](https://github.com/AyaAwwad/nodesql/assets/145589225/367172b3-fd08-4296-b219-c140df4e6c1c)

### and we been carefull to seperate the application code into multi folders according to the characteristics ao it will be easier to maintain and more flixable .

![eeeeeeeeeeee](https://github.com/AyaAwwad/nodesql/assets/145589225/36dd9fe8-29b9-4895-a87a-299917a02f46)

### The Table On Database

![table](https://github.com/AyaAwwad/nodesql/assets/145589225/820c7e6f-afbc-4fd6-ab9a-279f425b79d1)

## Technical Details:
### architecture use:
We Use MVC (Model-View-Controller), architecture is preferred in projects because it offers a clear separation of concerns, making code more maintainable and scalable. This structure allows parallel development, where different teams can work on models, views, and controllers simultaneously, speeding up the process. Additionally, it enhances reusability and testing, ensuring a more reliable and efficient development workflow. Overall, MVC promotes organized and structured code, making it easier to manage and expand applications.

### Framework: Nodejs
The application is built using Nodejs as its runtime environment, providing a solid and scalable framework for server-side software development. Furthermore, a number of libraries improve the codebase's effectiveness and functionality:
* ### Express:
A web application framework for Nodejs that simplifies the process of building robust and scalable APIs.
* ### Joi:
A powerful validation library for JavaScript that ensures the integrity of data by validating input against predefined rules.
* ### Nodemon:
A utility that monitors for changes in the codebase and automatically restarts the server, streamlining the development process.
### Database:Mysql
The application stores its data in a MySQL database. MySQL is a relational database management system known for its reliability, performance, and robust features. Unlike NoSQL databases, MySQL follows a structured, tabular format, making it suitable for managing structured data with defined schemas.
### APIs: REST API.
The application's APls are designed in accordance with the Representational State Transfer (REST) principles. A standardized method of communication between various software systems is offered via RESTful APIs. Stateless client-server communication is emphasized in this architecture, which improves scalability and maintainability.
### External API
the application integrates external APl, Open Library Search API for The user searches for a book based on their skill, and they are provided with suggestions for books that discuss it.
### API Documentation
We Use tool Postman  

### Verstion Control: Git
Git is utilized as the version control system for the project. It enables effective tracking of changes made to the source code over time, streamlining collaboration among developers.Git is utilized as the version control system for the project. It enables effective tracking of changes made to the source code over time, streamlining collaboration among developers.
### Collaboration Tools: Github
GitHub serves as the collaboration platform for the development team. It leverages the Git version control system and provides additional features such as issue tracking, project management, and pull requests. GitHub enhances team coordination, allowing developers to work collaboratively, review code changes, and manage the project's lifecycle effectively.




