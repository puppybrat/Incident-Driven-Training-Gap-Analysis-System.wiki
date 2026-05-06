# Purpose

This wiki is attached to my capstone project: the Incident Driven Training Gap Analysis System.

It serves as a way for me to bring together everything I've learned in an easy to access location.

It is not easy for me to internalize without being immersed in something daily. As much as I would love to do that with programming, I currently don't have the opportunity to do so. For that reason, I've decided to document what I've learned on this wiki both as a tool to explain each feature and as a resource for my own reference in how things were accomplished.

Given the above, this wiki will strive for technical terminology, but will favor informal explanations and descriptions of the logic behind each feature. It will also include links to resources that I found helpful in learning how to implement each feature.

In short, it will reflect my understanding and takeaway from each concept and so may not be the most accurate or comprehensive explanation of each topic. It is meant to be a resource for me to reference and to explain my project to others, not a technical manual on how to implement each feature.

## Learning Highlights

### Why Constructors Are Useful
Constructors allow for the creation of objects with specific initial values. Specifically, required dependencies can be passed into the constructor to ensure that an object is created with all the necessary components it needs to function properly.

This is particularly important for classes that rely on other classes or resources, such as a `DatabaseManager` that relies on a database connection.

### Why Dependency Injection Is Useful
Dependency injection allows the test project to provide its own `DatabaseManager`. Major classes accepting a `DatabaseManager` meant testing could be made safer and easier by allowing the test project to provide a `DatabaseManager` that is connected to a test database.

This allows the test project to have control over the database interactions, allowing for more effective testing of the application logic without relying on the normal application database.

### Why the Repository Pattern Is Useful
Repositories provide a clear separation between the application logic and the data persistence logic. This allows the application to interact with the database through a well-defined interface, without needing to know how the database interactions are implemented.

Maintenance is also easier because all database interactions are centralized in the repository classes. If changes need to be made to how the application interacts with the database, those changes can be made in the repository classes without needing to modify the application logic.

### Why Domain Classes Are Useful
Domain classes provide a clear representation of the key entities in the application. They allow the application to work with these entities as objects, rather than as raw data.

This makes the application layer easier to understand and work with, as the domain classes provide a clear structure for the data and the relationships between different pieces of data. It also allows for better organization of the code, as related data and behavior can be encapsulated within the domain classes.

### Why Models Are Useful
Models allow related values to travel together as one object. Instead of passing many separate values between methods, the application can pass a single model that clearly describes what information belongs together.

Without models, the application would need to pass many separate values between methods. That can make method signatures harder to read and easier to misuse.

Without a model, a report generation method might need to receive many separate parameters:
`GenerateReport(lineId, shiftId, equipmentId, sopId, includeLine, includeShift, includeEquipment, includeSop, groupingType, outputType)`

With a model, these values can be organized into a single object that clearly indicates they belong together:
`GenerateReport(ReportRequest reportRequest)`