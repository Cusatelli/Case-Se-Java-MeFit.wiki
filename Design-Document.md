## Purpose
We are designing the whole system from Back-End to Front-End which will each be described in their sections.

### Frontend
The front-end of the application includes the domain components:
* Login
* Goal Dashboard
* Program
* Workout
* Exercise
* Profile
* Contributor's Area

These components will be responsible for providing our system functionalities. Each role is connected through the profile & contributor's area which gets the user data from the API provided by the back-end.

The Login is handled by KeyCloak which is a third-party service, which provides logic for handling incomming and outgoing traffic with access tokens. This allows us to focus on implementation of our own systems rather than spending time re-inventing another wheel.

```
... TBA
```

### Backend
* Database
* HTTP Requests to API
* Authentication

The back-end of the application provides us with our database logic and API, as well as authentication through KeyCloak.

To host our services we are using Herokus Free tier which is generous enough for the scope of this case. We are running double setups, one of which is running our back-end database API with Docker Images and PostgreSQL.

```
... TBA
```

## Reference to requirements
### Profile
### Database
#### Backups
Source: [https://devcenter.heroku.com/articles/heroku-postgres-backups](https://devcenter.heroku.com/articles/heroku-postgres-backups)

Schedule backup at 00:00 Swedish time:
```bash
heroku pg:backups:schedule DATABASE_URL --at "08:00 America/Los_Angeles" --app <heroku-app-name-here>
```

View Scheduled backups:
```bash
heroku pg:backups:schedules --app <heroku-app-name-here>
```

Cancel Scheduled backup:
```bash
heroku pg:backups:unschedule DATABASE_URL --app <heroku-app-name-here>
```

### Authentication
<br/><hr>

## Priorities
### Security
We want to prioritise high security to make sure we do not have any unwanted access to our database and in turn corrupting/deleting our/users data.

### Simplicity
The goal is to keep the application as simple and readable as possible for future upgrades / changes. The less complex our system is now, the easier it will be in the future to maintain.

### Reliability
The fewer third-party services we need the better our application will survive through time without low maintainance needs. However, since we can not make everything ourself we have chosen the most necessary third-party services.

### Reusability
We want our components to be reusable as much as possible, due to the desired simplicity of our application this means we can have very few methods which controls large quantities of functions.

## High-level Description
Why did we make these choices?

### Repository Pattern
We believe that the Repository Design Pattern is our best option when working with a database connected to a hosting service which will serve as our API.

The reasoning is that the Repository Design Pattern isolates the domain objects from details of the database, between domain and data mapping layers, to minimize repeated queries. The repository pattern is extra useful in a large project where there are many domain classes and queries left and right.

With this pattern we can utilize CRUD operations in an uniform layer of data repositories.

> Repositories are classes or components that encapsulate the logic required to access data sources. They centralize common data access functionality, providing better maintainability and decoupling the infrastructure or technology used to access databases from the domain model layer.
<div align="right" >
    <a href="https://docs.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-design">- Microsoft Documentation</a>
</div>

## Design Issues
It is not easy to create an application. There are many moving parts, but before you can even begin you have to do extensive research on which architecture, design patter, language, frameworks, platforms, services etc. are best suited for your project & needs. 

We had to make a choice and here is why:

### Design pattern
We have decided to use the Repository design pattern as it is a pattern which was recommended over the simpler DAO design pattern previously commonly used.

The reasons for choosing the Repository design pattern over any other pattern is it centralises the handling of domain objects, abstraction of domain layers and is much more scaleable than many other design patterns which allows developers to develop and maintain a larger codebase with a better overview and more readable code.

The repository pattern is based on CRUD (Create, Read, Update, Delete) & has a generic abstract overview of how the application works without needing to sift through implementations to understand the application.

The main concern with using the Repository design pattern over something like DAO is that it adds a layer of complexity to the developer during developement to keep all the chains up to date with the latest changes. For instance if you want the User ID to use a String type instead of an Integer half way through development there are many more files and methods than needs to be refactored before the application will respond again.

This however, can also makes the system more prone to bugs due to missed refactors.

On the other end you could argue it makes the system more reliable as you will detect any incorrect input values earlier in development.

### Hosting
We are hosting our Backend, Frontend and Authentication through [Heroku](https://heroku.com) which is a free hosting platform (it also offers paid tiers!) that are generous and fulfills our needs for this case perfectly.

Though as it is a service with paid tiers, certain limitations are imposed on the free tier users. Such as limited amount of deploys per month for instance. This means that we have to be careful on how often we deploy our application to the web before we would eventually run out of deploys during our 1 month case.

### Database
We went with PostgreSQL and Hibernate for our database and database handling. PostgreSQL has a lot of capability. It is built using an object-relational model which supports complex data structures and a breadth of built-in user defined data types.

Hibernate reduces the need for more code by suppling us with annotations which will map itself. It relieves us from manually needing to handle persistance of data, which saves a lot of time!

### Programming Language
This was an easy choice as it was decided by the case-study specifications.  
Java 17 with SpringBoot.

### Authentication Service
As we have access to course material from Noroff accellerated learning program it made sense to use KeyCloak as our authentication service. This service was utilized during lectures and contains hours of video from recordings on how to implement, as well as a GitLab repository with examples.  
<br/><hr>

## Software Architecture
### Reference architecture pattern
## Components
### Model
### View
## UML Component Diagram of the Architecture
## Performance Modelling