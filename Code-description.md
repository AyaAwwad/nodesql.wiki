

# We have in our code

##  **1. Middlewires**
* ### adminCheck.js
The adminCheck middleware ensures that only users with admin privileges can access certain routes or perform specific actions. It extracts the JWT token from the request header, verifies its validity, and checks if the user's role is 'admin'. If the user is not an admin or if the token is invalid, it returns an appropriate error response
* ### auth.js
This module provides middleware functions for authenticating JWT tokens and verifying admin privileges,This middleware verifies the JWT token provided in the request header and attaches the decoded user information to the request object.
Description: 
Verifies the JWT token and attaches user information to the request object.
Usage: 
Apply this middleware to routes that require authentication.
Errors: 
Returns 401 if no token is provided or 403 if the token is invalid.
Environment:
 Requires JWT_SECRET_KEY to be set in the environment variables.


## **2. models**


* ### Garden.js
This code defines a Garden class that interacts with a MySQL database to perform CRUD (Create, Read, Update, Delete) operations on the gardens table. It uses a database connection (db) to execute SQL queries and handle the results or errors through callbacks.
* ### CropPlan.js
The CropPlan class is part of the models in a app.js application designed to interact with a MySQL database. This class provides a structured way to perform CRUD (Create, Read, Update, Delete) operations on the crop_plans table. It uses a database connection (db) to execute SQL queries, ensuring that data management tasks are handled efficiently and effectively. Each method within this class is designed to interface with the database and process the results or errors via callback functions.
* ### Guide.js
The Guide model is part of the models in a app.js application that interacts with a MySQL database. This model provides a set of methods to perform CRUD (Create, Read, Update, Delete) operations on the guides table. The model utilizes a database connection  to execute SQL queries and manage the results or errors through callback functions.
* ### LocalPartner.js

The LocalPartner model is part of the models in a app.js application that interacts with a MySQL database. This model provides a set of methods to perform CRUD  operations on the guides table. The model utilizes a database connection  to execute SQL queries and manage the results or errors through callback functions.
* ### Resourse.js
The Resource class is a part of the models in a app.js application that interacts with a MySQL database. This model provides structured methods for performing CRUD operations on the resource table. By using a database connection (db), it executes SQL queries and manages the results or errors via callback functions, facilitating efficient data management within the application
* ### Volunteer .js
The Volunteer class, located in the models directory of a app.js application, provides structured methods for interacting with the volunteers table in a MySQL database. This class implements CRUD  operations using the database connection (db) to manage volunteer data, allowing for efficient and organized handling of volunteer-related information within the application.

##  **3.Controllers**

* ### gardenController.js
The gardenController is a controller module in a app.js application that provides a set of methods for handling HTTP requests related to garden resources. These methods utilize the Garden model to interact with the underlying database, performing CRUD  operations. The controller also incorporates input validation using the Joi library to ensure data integrity before interacting with the database.
* ### cropPlanController.js
The cropPlanController is a controller module in a app.js application designed to handle HTTP requests related to crop plan resources. This controller interfaces with the CropPlan model to perform CRUD  operations on crop plan data stored in a database. The module also incorporates input validation using the Joi library to ensure data integrity and consistency before it is processed by the database.
* ### guideController.js
The guideController is a controller module in a app.js application designed to handle HTTP requests related to guide resources. This controller interacts with the Guide model to perform CRUD operations on guide data stored in a database. The module also utilizes the Joi library for input validation to ensure the data integrity and consistency before processing the database operations.
* ### localPartnershipController.js
The localPartnershipController is a controller module in a app.js application designed to handle HTTP requests related to guide resources. This controller interacts with the Guide model to perform CRUD operations on guide data stored in a database. The module also utilizes the Joi library for input validation to ensure the data integrity and consistency before processing the database operations.
* ### resourceController.js
The resourceController is a controller module in a app.js application designed to handle HTTP requests related to guide resources. This controller interacts with the Guide model to perform CRUD operations on guide data stored in a database. The module also utilizes the Joi library for input validation to ensure the data integrity and consistency before processing the database operations.
* ### VolunteerController.js
The VolunteerController is a controller module in a app.js application designed to handle HTTP requests related to guide resources. This controller interacts with the Guide model to perform CRUD operations on guide data stored in a database. The module also utilizes the Joi library for input validation to ensure the data integrity and consistency before processing the database operations.

##  **4.routes**
Each route is implemented using Express's router functionality and is responsible for handling specific HTTP requests. Additionally, error handling is implemented using asyncHandler to catch and handle asynchronous errors properly.
* ### gardens.js
This module defines gardens routes for managing gardens through a RESTful API. It includes functionalities for retrieving, creating, updating, and deleting garden entries,The API provides basic CRUD operations for managing garden data with proper validation and authentication handled by the gardenController..or detailed implementation and usage instructions, please refer to the code documentation and controller functionalities
* ### cropPlanRoutes.js
his module defines routes for managing crop plans through a RESTful API. It allows for retrieving, creating, updating, and deleting crop plans,The API provides basic CRUD operations for managing crop plans data with proper validation and authentication handled by the cropPlanController.
* ### guideRoutes.js
his module defines routes for managing guide through a RESTful API. It allows for retrieving, creating, updating, and deleting guide,The API provides basic CRUD operations for managing guide  data with proper validation and authentication handled by the guideController.
* ### auth.js
This module defines routes for user registration, login, and management functionalities such as getting all users, getting a user by ID, and deleting a user. Authentication and authorization are implemented using JSON Web Tokens (JWT), and certain routes are restricted to admin users only.
* ### localPartnershipRoutes.js
his module defines routes for managing local Partner ship through a RESTful API. It allows for retrieving, creating, updating, and deleting local Partner ship,The API provides basic CRUD operations for managing guide  data with proper validation and authentication handled by the localPartnershipController.
* ### resourceRoutes.js
his module defines routes for managing resource through a RESTful API. It allows for retrieving, creating, updating, and deleting resource,The API provides basic CRUD operations for managing guide  data with proper validation and authentication handled by the resourceController.
* ### soil.js
Note:For External API 
his module defines routes for managing soil through a RESTful API. It allows for retrieving, creating, updating, and deleting soil.
* ### VolunteerRoutes.js
his module defines routes for managing Volunteer through a RESTful API. It allows for retrieving, creating, updating, and deleting Volunteer,The API provides basic CRUD operations for managing guide  data with proper validation and authentication handled by the VolunteerController.
* ### weather.js
Note:For External API 
his module defines routes for managing weather through a RESTful API.
## **5.services** 
Note -> This For External APIs
* ### geoService.js
This module provides a function to retrieve latitude and longitude coordinates for a given location using the OpenCage Geocoding API.
The getCoordinates function fetches the latitude and longitude coordinates for a specified location by making a request to the OpenCage Geocoding API.
* ### soilService.js
his module provides a function to fetch soil analysis data for a specific location using the ISRIC SoilGrids API.
The getSoilAnalysisData function retrieves soil analysis data for a given latitude and longitude coordinates by making a request to the ISRIC SoilGrids API.
* ### weatherService.js
This module provides a function to fetch weather data for a specific location using the OpenWeatherMap API.
The getWeatherData function retrieves current weather data for a given location by making a request to the OpenWeatherMap API.
## **6.Other files**
* ### database.js
This module exports a MySQL connection object configured to connect to the 'gardeen' database on the localhost server with the provided credentials. This connection can be used throughout the application to interact with the database.
* ### app.js
Overall, this code sets up an Express server with middleware, routes, database connection, and a route handler for making external API requests. It provides a foundation for building a web application with RESTful API endpoints.

* ### .env
This section lists the required environment variables for your application.
