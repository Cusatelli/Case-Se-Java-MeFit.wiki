# Welcome to the Case-Se-Java-MeFit wiki!

### Table of Contents
1. [Build Docker Images](#build-docker-images)
2. [Deploy to Heroku](#deploy-to-heroku)
   1. [Prerequisites](#prerequisites)
   2. [Setup](#setup)
3. []()

## Build Docker Images

## Deploy to Heroku
### Prerequisites
* Download [Docker Desktop](https://www.docker.com/products/docker-desktop).
* Get the [Official Postgres Docker Image | 14-alpine](https://hub.docker.com/_/postgres).
  * See the [setup](#setup) section for a detailed installation guide.
* Heroku Account.
* IDE (We will be using **IntelliJ IDEA Ultimate Edition**).
* Java JDK 17
* Spring Boot 2.6.4
* Gradle  
  Maven works too, but this setup will be using Gradle for demonstration purposes.

### Setup
There are multiple steps required to deploy a Postgres database to Heroku using Docker & JPA Databases.  
The simplest way this far is to first get the [official Docker Image for Postgres | 14-alpine](https://hub.docker.com/_/postgres).

#### PostgreSQL & Docker
1. Open Command Prompt (Windows) & run:
   ```
   docker run -d --name MyPostgresName -e POSTGRES_PASSWORD=MyDatabasePassword -e POSTGRES_DB=MyDatabaseName -p 5432:5432 postgres:14-alpine
   ```
   Replace the **MyDatabasePassword** & **MyDatabaseName** with the corresponding values.  
   I.e POSTGRES_PASSWORD = Password to access database.

2. Open Docker Desktop & navigate to -> Containers / Apps.  
   Here you will see a database named MyPostgresName (Default).
   It should be "RUNNING" by default. But if it is not: Hover over the object & click the Play ▶️ icon to start the database image.

3. Now that the Postgres Docker Image is running in the background go to your IDE (We are using IntelliJ Ultimate) & link the database instance.
   This can be done in the "database" tab.
   1. Click 'Database'
   2. Click '➕' ('New') -> DataSource -> PostgreSQL.
   3. Now you will be prompted to fill in your database information (see Step 1).
   4. By default this will be:
   ```
   ┏──────────────────────────────────────────────────────┓
   ┃ Name: postgres@localhost                             ┃
   ┃ Comment:                                             ┃
   ┠═════════┯─────────┯─────────┯─────────┯──────────────┫
   ┃ General ┃ Options ┃ SSH/SSL ┃ Schemas ┃ Advanced     ┃
   ┠═════════┻─────────┻─────────┻─────────┻──────────────┫ 
   ┃ Connection type: default          Driver: PostgreSQL ┃
   ┃                                                      ┃
   ┃ Host localhost                    Port:   5432       ┃
   ┃ Authentication: User & Password                      ┃
   ┃                                                      ┃
   ┃ User: MyPostgresName                                 ┃
   ┃ Password: MyDatabasePassword      Save:   Forever    ┃
   ┃                                                      ┃
   ┃ Database: MyDatabaseName                             ┃
   ┃ URL: jdbc:postgresql://localhost:5432/MyPostgresName ┃
   ┗──────────────────────────────────────────────────────┛ 
   ```
   5. Click 'OK' when done.

4. Now that you have setup your Postgres Database in your IDE (IntelliJ) you can start adding data to it.  

5. Before we run our database as a SpringBoot application we need to do some more setup.
   In our `build.gradle` file we need the following:
   ```gradle
   plugins {
       id 'org.springframework.boot' version '2.6.4'
       id 'com.github.johnrengelman.processes' version '0.5.0'
       id 'org.springdoc.openapi-gradle-plugin' version '1.3.3'
       id 'io.spring.dependency-management' version '1.0.11.RELEASE'
       id 'java'
   }

   group = 'com.example' // Replace with your own package structure.
   version = '0.0.1-SNAPSHOT'
   sourceCompatibility = '17'
   
   repositories {
       mavenCentral()
   }

   dependencies {
       // Springboot
       implementation 'org.springframework.boot:spring-boot-starter-web'

       // Postgres
       implementation 'org.postgresql:postgresql:42.3.3'

       // Postgres -> Heroku
       implementation 'org.apache.commons:commons-dbcp2:2.8.0'
       implementation 'org.apache.commons:commons-csv:1.8'
   }
   ```
   Now that our `build.gradle` is ready we can refresh the gradle build to add our dependencies.

6. Next we need to fill in our `Dockerfile`:
   ```dockerfile
   FROM gradle:jdk17 AS gradle
   WORKDIR /app
   COPY . .
   RUN gradle bootJar

   FROM openjdk:17 as runtime
   WORKDIR /app
   ENV PORT 8080
   ENV SPRING_PROFILE production
   ENV DATABASE_URL ""
   ENV CLIENT_ID "client-id"
   ENV CLIENT_SECRET "client-secret"
   ENV DDL_AUTO "update"
   ENV APP_ORIGIN "http://localhost:3000"
   COPY --from=gradle /app/build/libs/*.jar /app/app.jar
   RUN chown -R 1000:1000 /app
   USER 1000:1000
   ENTRYPOINT ["java", "-jar", "app.jar"]
   ```

7. While we are at it we can fill out our `docker-compose.yml` file as well.
   ```yml
   # https://docs.docker.com/compose/
   version: "3"

   services:
     web:
       build: .
       environment:
         DATABASE_URL: jdbc:postgresql://postgres:5432/${POSTGRES_DB}?sslmode=prefer&user=MyPosgresName&password=${POSTGRES_PASSWORD}
         SPRING_PROFILE: development
       ports:
         - "8080:8080"

     MyPosgresName:
       image: postgres:14-alpine # https://hub.docker.com/_/MyPosgresName
       restart: always
       environment:
         POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
         POSTGRES_DB: ${POSTGRES_DB}
         PGDATA: /var/lib/postgresql/data/pgdata
       ports:
         - '127.0.0.1:5432:5432'
       volumes:
         - postgresdata:/var/lib/postgresql/data/pgdata

   volumes:
     postgresdata: {}
   ```

8. Now we need to fill in our `heroku.yml` so Heroku knows what to do with our Docker Image.
   ```yml
   setup:
     addons:
       - plan: heroku-postgresql
         as: DATABASE

   build:
     docker:
       web: Dockerfile
     config:
       RAILS_ENV: development
   run:
     web: bundle exec puma -C config/puma.rb
   ```

9. Almost done!  
   Before building and deploying our Postgres database to Heroku we need to make a Data Source Config file.  
   This file will be responsible for making our database compatible with Heroku built in tools.
   
   Create a file named `DataSourceConfig.java` (class name can be anything you like).
   ```java
   package com.noroff.example.config;

   import org.apache.commons.dbcp2.BasicDataSource;
   import org.springframework.beans.factory.annotation.Value;
   import org.springframework.context.annotation.Bean;
   import org.springframework.context.annotation.Configuration;
   import org.springframework.context.annotation.Profile;

   import java.net.URI;
   import java.net.URISyntaxException;

   @Configuration
   @Profile("production")
   public class DataSourceConfig {
       @Value("#{systemEnvironment['DATABASE_URL']}")
       String databaseUrl;

       @Bean
       public BasicDataSource dataSource() throws URISyntaxException {
           URI databaseUri = new URI(databaseUrl);
           String[] credentials = databaseUri.getUserInfo().split(":");
           String url = String.format("jdbc:postgresql://%s:%s%s?sslmode=require&user=%s&password=%s",
                   databaseUri.getHost(),
                   databaseUri.getPort(),
                   databaseUri.getPath(),
                   credentials[0],
                   credentials[1]);

           BasicDataSource source = new BasicDataSource();
           source.setUrl(url);

           return source;
       }
   }
   ```
10. Now all of our data is linked and Heroku can interpret our Docker Image containing our PostgreSQL database correctly.

#### Heroku
Now that we have setup all our data to be interpreted by Heroku correctly we need to actually create a Heroku App and tell it the information it needs to access the database.

1. Starting with logging in and creating a Heroku App
   1. Go to your Command Prompt (Windows) & type in:
   ```bash
   heroku container:login
   ```
   2. Once logged in you can create your heroku app:
   ```bash
   heroku create <your-name-here>
   ```
   **Note:** if you leave the `<your-name-here>` blank Heroku will generate a random name for you.  
   As seen below:
   ```bash
   heroku create
   Creating salty-fortress-4191... done, stack is heroku-20
   https://salty-fortress-4191.herokuapp.com/ | https://git.heroku.com/salty-fortress-4191.git
   ```
   
   3. Make sure you have built your gradle file before proceeding.
   ```bash
   ./gradlew build
   ```

   4. When Heroku is done & you have built your Gradle you can push your Docker Container to the web app.
   ```bash
   heroku container:push web
   ```
   This will take some time, so make sure you have something tasty ☕ to drink while waiting...

   5. Lastly you can run to "publish" your database to the web!
   ```bash
   heroku container:release web
   ```
   
   6. To see your magnificent database type in the Command Prompt
   ```bash
   heroku open
   ```
   We are using swagger so we will add /swagger-ui/index.html to see an autogenerated API documentation of our app.