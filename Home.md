# Getting Started With MyApplication
This guide provides an outline on how to use `MyApplication` with the provided source code. Whether you're a developer or a user, this guide will help you understand how to interact with `MyApplication`.

## Prerequisites
The following are required to use this application:
```
- Java 8 or above
- Maven 3.6.0 or above
- An IDE like IntelliJ IDEA or Eclipse
```

## Setup
1. **Clone the repository**
 Use `git clone` to pull the code from this repository to your local machine.
 ```
 git clone https://github.com/username/MyApplication.git
 ```

2. **Running the Application**
 - From Maven:
 Navigate to the root directory of the project and run:
 ```
 mvn spring-boot:run
 ```
 - From Executable Jar:
 You can also build a standalone executable .jar file and run that:
 ```
 mvn clean install
 java -jar target/MyApplication-0.0.1-SNAPSHOT.jar
 ```
 
## Interacting with the Application
Once you have the application running, you can interact with it using either a web browser or an API testing client like cURL, Postman etc.

**Example API Calls:**

* Getting all items
 ```
 GET /api/items
 ```
* Getting a specific item by Id
 ```
 GET /api/items/{id}
 ```
* Create a new item
 ```
 POST /api/items
 Content-Type: application/json
 Request body: { "name": "new item", "category": "new category" }
 ```
* Update an existing item
 ```
 PUT /api/items/{id}
 Content-Type: application/json
 Request body: { "name": "new item name", "category": "new category name" }
 ```
* Delete an item
 ```
 DELETE /api/items/{id}
 ```
**Note: Replace {id} with the actual id of an item.**

## Testing
You can test the application by running the following command in the root directory of the project.
```
mvn test
```

## Contributing
If you wish to contribute to the code, we welcome pull requests. Please make sure that your PRs follow our code style and are well-documented.

That's it! If you have any questions, please feel free to open an issue on this repository.
