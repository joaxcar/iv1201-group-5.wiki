# Architectural decisions for project

## Document description

This document is intended to contain all architectural decision made in relation to the recruitment system application. It is to be considered a living document and might at any time be revisited. Any decision described here should be considered taken. 

## Decision process
Steps that should be taken prior to a decision

* Define the scope and boundary of the subject
* Research alternatives
* Weight pros and cons
* Make a decision in consensus with the whole group
* Document the decisions taken in this document
    * What does it solve
    * How is it solved
    * Arguments
    * Instructions

## Decisions

### Documents and documentation

We keep all documentation directly concerning the project in the project GitHub project. Either in the codebase or in the project Wiki. The goal is to keep all relevant information in the same place to ease transfer of the project to other developers. The current group will store temporary documents in a Google Drive folder. Drive makes it easier to collaborate (in parallel) and is a known and previously used tool for all group members.

### Language

Everything in the GitHub repo should be in English. Code, PRs, reviews, discussions and documentation. This is to stay with praxis in the field as well as ease of transfer or integration with other teams. Communication, meetings, discussions and temporary documents are allowed to use other languages suited for the concerned parties.

### Communication

__Text:__ Discord is used for day to day communication. It is known by all members of the group. It also helps with storing chat logs between meetings. Chat logs are not to be considered an asset directly connected to the project and are not needed to store for future reference. The chat application used by the group can thus easily be changed.

__Video:__ Video meetings are held in Discord with Zoom as backup.

### Technology

__Frontend:__ The framework used is React.js using regular JavaScript. React is well documented and "battle proven". It also has a large community and a lot of the questions and problems that may arise during development have been solved before us. This is also the framework that the group has most existing knowledge in.

__Backend:__ 

* The framework used is Spring boot webMVC  because the groups existing knowledge, and it being a proven reliable technology. The database is a h2 in memory database for development and a Azure SQL for production.
* Spring data JPA is used to connect the Spring app to the database, because of the groups existing knowledge of the library.
* The Lombok libraries are used to reduce boilerplate code in creation of DTOs and entities.
* Eclipse is used as IDE because it's open source and free, it's got official tools for the spring framework and the groups existing knowledge.
* Maven is used as build tool because it's ease of use and the groups existing knowledge.

__Deployment:__

The app will is deployed on Azure cloud platform. This is because Azure is an established cloud service provider with generous free options(through GitHub education you get $100 to spend in a year) and the groups existing knowledge. We use

* Azure Web Application for Docker Containers - for application deployment
* Azure SQL Databse - for data storage
* Azure Container Repository - for container image storage
* GitHub - for source code storage and version control
* GitHub Acitons - for building testing and packaging as docker image, which is also sent of to our Azure repo

### Program Architecture
__Monolithic:__ The application will be created and deployed as a "monolith". This decision is based on the previous knowledge level of the group members and a focus on delivering a sound architecture. The scope of the application and the anticipated load does not suggest to us that a microservice architecture would give us sufficient improvements over a monolith in comparison to other improvements to the old system. 

__Client side rendering(CSR):__ The app will be built using CSR. This is because the groups prior knowledge, and to get a more responsive site while browsing applications. It is also to reduce load on the cloud service, because of the low capacity of the free options we use.

__REST API:__ The backend serves data to/from the database through a REST-API. This opens up for multiple frontends to be created and makes the application easier to expand. We have also taken in consideration prior knowledge in the group, and also because it gives higher credit on the course.

### Code

#### Storage
We keep the source code on GitHub. It is well a known tool and also known by all members of the group. It is part of the course description.

#### Testing
All layers of the frontend should be automatically tested with JUnit.
All layers of the backend must be tested. The tests should be written with JUnit. The tests should also be extensive and cover both the cases where an operation fails and where it succeeds.

Any changes to the frontend should always be tested in at least the following browsers:

- Edge version 88
- Chrome version 88
- Safari version 14
- Firefox version 86

### CI/CD
We are deploying the application to Azure Web App for Containers. The build process is automatic triggered by GitHub Actions when code is merged into the main branch. The application is deployed as a docker container to a Container registry which is automatically pulled and spun up as a Web App.

There are also an Action handling pull requests into the dev branch. This action runs the unit tests, builds the project and runs a static analyzation through SonarCloud.

### Input validation

#### Client side
Client side validation of user input should be done with the validation library React Hook Form and yup should be used as schema builder. There are many other alternatives to form validation libraries, but this combination is chosen for it's perceived ease of use.

#### Backend
Backend validation happens in the controller("view") and integration layer. The validation is done through Java's validation annotations e.g. @NotNull, @NotEmpty and @Validated. Fields in classes representing request mapping objects and database entities are validated.

### Frontend

#### Stateful components
We will use hooks to build stateful components in the React frontend. It is recommended from the creators of React to use hooks instead of classes in new components. We are building the whole application from scratch.

#### Component library
We use the component library Material-UI for building the React frontend. It comes with a CSS reset that helps with cross-browser compatibility and the components are also cross-browser compatible. It is well documented and easy to use.

### Backend

#### Logging
We use Sentry to handle and persist our error logs from the application running in production. Although Sentry registers a few "breadcrumbs" leading up to the error, we do not explicitly store any logs at a level lower than ERROR. Logging at lower levels such as DEBUG and TRACE can be written to standard out during development. We use Spring Boots default logging setup and Lombok's @Slf4j annotation to inject a logger to the classes where it is needed.

#### Transactions
Transactions should begin in the service layer and end in the service layer, right after the method invocations in the integration layer has returned successfully. Any exception thrown during the transaction should roll it back. Spring Boot transaction management with the @Transactional annotation provides a default propagation behavior, where nested method invocations are all rolled back at errors. [Spring transaction REQUIRED vs REQUIRES_NEW : Rollback Transaction](https://stackoverflow.com/questions/13051204/spring-transaction-required-vs-requires-new-rollback-transaction)

#### Exception handling
Exceptions are handled in a class using the @ControllerAdvice annotation. The methods for handling specific exceptions use the @ExceptionHandler annotation. All exceptions handled are logged. Exceptions that the client needs to know about gets their custom handler method and response e.g. controller layer validation errors. All other exceptions thrown are caught and return a 500 error to the client. 

#### Testing
Testing should be done with in-container testing with an in memory database. The Junit 5 framework is used for testing. Tests should test sending mocked requests all the way down to the database and validate that the response is correct. These test should happen for all possible functions in the controller, service and integration layer. A minimum of 80% code coverage must be achieved by the tests.

### Data migration
We use Azure SQL database for our data storage. The old database is imported into a schema by a dump and load script. The data is then migrated to a new schema by a SQL transaction script. In this script we also handle missing or malformed data.