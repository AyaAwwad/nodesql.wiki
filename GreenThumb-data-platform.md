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

`(routes/resouceRoutes)'

const { authenticateToken, authenticateAdmin } = require('../middlewares/auth');
router.post("/",authenticateAdmin, gardenController.createGarden);
(middlewares/auth.js)

const authenticateAdmin = (req, res, next) => {

    authenticateToken(req, res, () => {
        if (req.user.role !== 'admin') {
            return res.status(403).json({ message: "Access denied: Admins only" });
        }
        next();
    });
};
module.exports = {
    authenticateToken,
    authenticateAdmin
};`


