# General Application Structure #

![](https://raw.githubusercontent.com/wiki/YannikG/hermes-project-manager/assets/diagrams/exports/hermes-project-manager-diagrams.jpg)

# Data Access Layer #
I have implemented a data access layer that manages interactions between the application and the database, providing a separation of concerns and a layer of abstraction. By separating the business logic from the data access layer, the application is made more modular and maintainable. The data access layer uses the repository pattern, which provides a standardized interface for querying and updating the database.

The data access layer is responsible for handling all database interactions, such as querying the database, updating records, and managing transactions. By separating this logic from the business logic, the application becomes easier to modify and maintain over time. The data access layer is a critical component of my software architecture, providing a clean separation of concerns and improving the modularity and maintainability of the application.

## Entity Framework ##
Using Entity Framework as an ORM framework allows for the management of the interactions between the application and the database. This framework provides a simple and straightforward approach to handling database interactions and removes the complexities of database queries. It also includes features for change tracking and performance optimizations, which can be valuable components of the software architecture.

### Entity Framework Class Diagram ###

![](https://raw.githubusercontent.com/wiki/YannikG/hermes-project-manager/assets/diagrams/exports/hermes-project-manager-diagrams-EF_Core_Entities.jpg)

### Database ###
I've chosen to use SQLite as the database for this project because of its ease of use and the fact that it doesn't require any special setup. SQLite is a lightweight, serverless database that stores data in a single file, making it easy to deploy and manage. Because it's a self-contained database engine, there's no need to install and configure a separate database server, which makes development and deployment simpler and faster.

In addition, for the size and time budget of this project, using a more complex database engine would be overkill. SQLite is well-suited for small to medium-sized applications, making it a good fit for my needs. While it may not offer the same level of scalability and performance as some of the more advanced database engines, it provides enough functionality to meet my requirements and can be easily replaced if needed in the future.

Overall, I've chosen SQLite as the database engine for its ease of use, simplicity, and suitability for this project.

# Business Logic Layer #
The business logic layer in my application is handled by services for each entity. Services are responsible for implementing the business logic specific to each entity, such as validating user input, performing complex calculations, and enforcing business rules. By separating the business logic into services, I am able to keep the code modular and maintainable, while also reducing the complexity of the controllers.

Each service is responsible for handling a specific entity, and implements the necessary methods for creating, reading, updating, and deleting data from the database. By encapsulating the business logic in services, I am able to ensure that the application logic is consistent and reusable across the different layers of the application. Services also enable me to implement business-specific functionality without impacting the overall architecture of the application.

# Entities & Models #
In this application, I use entities to facilitate communication between the data access layer, business logic, and the controller. Entities are objects that represent the data stored in the database, allowing me to abstract away the database complexity from the rest of the application. By using entities for internal communication, I can ensure that the data access layer and business logic interact in a standardized way, making the application more modular and maintainable.

To facilitate external communication over the REST API, I use models to abstract away the internal logic. Models are objects that represent the data exchanged between the client and server over the REST API, allowing me to encapsulate the details of the internal logic. By using models for external communication, I ensure that the API is standardized and easy to use for external clients, without exposing the complexity of the internal logic.

Overall, the application uses entities for internal communication and models for external communication, providing a clear separation of concerns and making it easier to modify and maintain the application over time.

### Note to the implementation ###
It is important to note that, while the use of models for external communication is recommended, it may not always be practical or necessary for all cases. In this particular project, due to its time scope and heavy data requirements, I have decided against using models for basic GET methods.

Since there are no plans to extend the project in the future, the benefits of using models for these basic methods may not outweigh the additional time and effort required to implement them. However, it is still important to maintain a standardized and modular approach to the application's architecture, using entities for internal communication and models for external communication when it makes sense to do so.

While the use of models for all external communication is recommended in general, it is important to consider the specific requirements and constraints of each project to determine the most appropriate approach. In cases where time or resource constraints make it impractical to fully implement all recommended practices, it is important to prioritize those that provide the greatest benefit to the project's functionality and maintainability.

# REST Controllers #
## Access Control ##
As a self-hosted project with no intention of being made publicly available for multi-user usage, the REST API controllers in my application are not currently covered by access control. Since my application is not intended for multi-user access, I do not have to worry about users having access to sensitive data or functionality they should not have.
## Swagger UI ##
In my application, I am using Swagger UI to interact with the REST API controllers, which makes debugging and testing much easier. Swagger UI is an open-source tool that generates an interactive API documentation for developers, allowing them to test and explore the API endpoints directly from the browser. This helps to reduce the time and effort required for testing and debugging, as developers can easily make requests to the API and view the responses in real-time. By using Swagger UI, I am able to improve the efficiency of my development process and ensure the quality of my application's REST API.

## Create & Update Models ##
Models for create and update operations are used for each entity in the REST API controllers. These models allow us to differentiate between the two types of operations and apply validation rules specific to each case. For example, when creating a new entity, we may require certain fields to be present and not allow certain fields to be modified. On the other hand, when updating an existing entity, we may allow some fields to be modified while others remain read-only.

Using separate models for create and update operations ensures that the data being sent to the server is properly validated and that the appropriate actions are taken based on the type of operation being performed. This helps to maintain the integrity of our data and improve the functionality of our application.

As this is a self-hosted project with no intention of being made publicly available for multi-user usage, security is not a major concern. However, using create and update models can still help to prevent errors and ensure the accuracy of the data being processed.

# Frontend (VueJS) #
![](https://raw.githubusercontent.com/wiki/YannikG/hermes-project-manager/assets/img/screenshots/home_screenshot_with_projects.jpg)

The frontend of the application is built using Vue.js, a widely adopted JavaScript framework for developing user interfaces. To enhance the visual design and layout, the application utilizes Picocss, a classless CSS framework known for its beautiful design and simplicity.

## Key Features ##
* Vue.js Framework: Vue.js is leveraged for its intuitive syntax, reactivity, and component-based architecture, enabling the creation of dynamic and responsive user interfaces.
* Pinia Store: The Pinia Store serves as the centralized state management solution, providing a reactive store pattern for efficient data sharing and synchronization across components.
* Integration with Existing API: The Vue.js frontend seamlessly integrates with the pre-built REST API, facilitating data retrieval and updates through asynchronous API requests.
* Component-based Development: Following Vue.js best practices, the frontend is developed using reusable and modular components, promoting code reusability, maintainability, and scalability.
* Routing: Vue Router is employed for managing application routing, allowing for the definition of different routes and their corresponding components.
* Picocss: The frontend utilizes Picocss, a classless CSS framework known for its beautiful design and simplicity. Picocss provides a range of pre-styled components and layouts that enhance the visual appeal of the application.
