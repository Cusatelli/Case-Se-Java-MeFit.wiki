## Introduction
The purpose of this case study is to work together as a team and develop an MVP (Most viable product) application following the guidelines and requirements outlined in (Requirements.PDF)[] & (CaseGuide.PDF)[]. We are to create & implement an API, Security, Website & Database management as well as Performance Testing. Together we are a team of four developers, two in Växjö & two in Stockholm working remote to complete this case study.

## Stakeholders
End-User  
Project Developers  
Project Managers  
Project Owners  
User

## Requirement Elicitation
In this section, we initialize the requirements, requirement identifier and types. The Initial requirements are due to be changed and will be reflected in the [Changes to Requirements](#changes-to-requirements) section. In future sections the Requirement Identifier will be referenced.

### Front-End Requirements
| Identifier | Requirement | Type |
| :--------- | :---------- | :--- |
| FE-01: Login | <ul><li>Users who do not have an authenticated user session should be presented with the login screen.</li><li>Users should not be able to navigate past the login screen without successfully authenticating.</li><li>The login screen MUST have a registration option.</li><li>Users of the system can have one or more of the following roles: <ul><li>Regular User - Can set and manage exercise goals for a week</li><li>Administrator - Can manage users</li><li>Contributor - Can add/edit exercises, programs and workouts</li></ul></li></ul> | Functional |
| FE-02: Application Frame | The general layout of the application refers to the frame that surrounds the active fragment of the application. In this instance the frame should contain the following components:<ul><li>An indicator of the currently logged in user.</li><li>A logout button.</li><li>A navigator with links to access the different components of the application.<ul><li>One such link to the “contributors area” should be visible to Contributors only.</li></ul></li> | Functional |
| FE-03: Goal Dashboard | A dashboard is a common “main fragment” or entry point into many web applications. Typically a dashboard gives a broad overview or report on the status of the system at that point in time. In this instance, the dashboard should have the following features: <ul><li>A large component, displaying an indication of progress towards achieving the weeks goals.<ul><li>A calendar showing the current day</li><li>All users should be able to set goals for the week</li><li>All users should be able to see the days left in the week to achieve their goals</li><li>All users should be able to see their progress towards their goals.</li><li>The progress component should allow the user to view their goal’s in further detail</li></ul></li></ul> | Functional |
| FE-04: View or Set Goals | This view should show the full detail pertaining to a goal (weekly workouts). The following detail should be present: <ul><li>The period and status of the current goal</li><li>All workouts for the goal, completed and pending</li><li>The reference to the users previously achieved goals</li><li>A interaction to allow the user to log completed workouts for the current goal</li></ul>If a goal has not been set for the week then the following should be present. <ul><li>A list of programs (collections of workouts) which can be set as a goal</li><li>A list of workouts which can be added to the goal<li>A list of exercises which can be compiled into a custom workout to be added to the goal</li><li>Program and or workout suggestions based on ”fitness evaluation”</li><li>A warning if the goal is unrealistic based on the users initial evaluation information</li><li>A button to set the goal for the week</li><li>An option to set the starting date to a day other than the present day</li></ul> | Functional |
| FE-05: View Program/s | The following view should display details of the programs available and therefore should:<ul><li>Display a list of all currently registered programs</li><li>Should allow the user the option to view programs arranged by category</li><li>Allow the user to view the details of the workouts within the program</li></ul> | Functional |
| FE-06: View Workout/s | The following view should display details of the workouts available and therefore should:<ul><li>Display list of all currently registered workouts</li><li>Display details of an individually selected workout</li><li>Should allow the user the option to view workouts arranged by type</li><li>Allow the user to view the details of the exercise within the workout</li></ul> | Functional |
| FE-07: View Exercise/s | The following view should display details of the exercises available and therefore should:<ul><li>Display a list of all currently registered exercises</li><li>Display details of an individually selected exercise</li><li>Should allow the user the option to view exercises arranged by target muscle group</li></ul> | Functional |
| FE-08: Contributor’s Area - Add and Edit Programs | The following view should display details of the programs that were previously added by the contributor and allow the contributor to:<ul><li>Add a new program which includes:<ul><li>A form to allow the details to be inserted</li><li>A list of workouts which can be used to make up the program</li></ul></li></ul> | Functional |
| FE-09: Contributor’s Area - Add and Edit Workouts | The following view should display details of the workouts that were previously added by the contributor and allow the contributor to:<ul><li>Add a new workout which includes:<ul><li>A form to allow the details to be inserted</li><li>A list of exercise and editable sets thereof which can be used to make up the workout</li></ul></li></ul> | Functional |
| FE-10: Contributor’s Area - Add and Edit Exercises | The following view should display details of the exercises that were previously added by the contributor and allow the contributor to:<ul><li>Add a new exercise which includes:<ul><li>A form to allow the details to be inserted</li></ul></li></ul> | Functional |  
| FE-11: User Profile | A user must be able to create a profile. A user must have a profile to use the system. Therefore, a user who logs in without a profile must be directed to a profile creation form which includes.<ul><li>Insertion of relevant details.</li><li>A fitness level evaluation based on these details which will be used to limit goals.</li><li>Allow the option of submitting a request to be a contributor</li></ul>Users must be able to update their profile.<ul><li>Change email address.</li><li>Change profile picture.</li><li>Change password.</li><li>Change fitness attributes (weight, height etc)</li><li>Allow the option of submitting a request to be a contributor</li><li>Add [Second Factor Authentication.](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/identity-enable-qrcodes?view=aspnetcore-2.2)</li></ul> | Functional |

### API Requirements
| Identifier | Requirement | Type |
| :--------- | :---------- | :--- |
| API-01: No Query Parameters | The API must not use query parameters at all. Endpoints should use either Headers or Body (application/json). The only exception to this is that query parameters may be used to provide input to a search operation. | Non-Functional |
| API-02: Login | `POST /login`<br/>Authenticates a user. Accepts appropriate parameters in the request body as application/json.<br/><br/>A failed authentication attempt should prompt a 401 Unauthorized response. This endpoint should also be subject to a rate limiting policy where if authentication is attempted too many times (unsuccessfully) then requests from the corresponding address should be temporarily ignored. Candidates should decide on an appropriate threshold for rate limiting. | Functional |
| API-03: User | `GET /user`<br/>Returns 303 See Other with the location header set to the URL of the currently authenticated user’s profile; for example:<br/>`HTTP/1.1 303 See Other`<br/>`Location: 'https://example.com/user/:own_user_id'`<br/>This endpoint is effectively a shortcut to allow the currently authenticated user to be fetched without the client being aware of the `user_id` beforehand.<br/><br/>`POST /user`<br>Register a new user. Accepts appropriate parameters in the request body as application/json.<br/><br/>`GET /user/:user_id`<br/>Returns information pertaining to the referenced user.<br/><br/>`PATCH /user/:user_id`<br/>Makes a partial update to the user object with the options that have been supplied. Accepts appropriate parameters in the request body as application/json.<br/><br/>If an attempt is made to update the password or password hash then the server should return 400 Bad Request. Updating users’ passwords should instead be done using the `update_password` endpoint described below. Only administrators may modify users’ isAdmin property. All unauthorized attempts to do so should make no changes to the user’s record and respond with 403 Forbidden.<br/><br/>`DELETE /user/:user_id`<br/>Deletes (cascading) a user. Self and admin only.<br/><br/>`POST /user/:user_id/update_password`<br/>Update a user’s password. Accepts appropriate parameters in the request body as application/json. Self only admin. | Functional |
| API-04: Profile | `GET /profile/profile_id`<br/>Returns detail about current state of the users profile.<br/><br/>`POST /profile`<br/>Creates a new profile. Accepts appropriate parameters in the profile body as application/json.<br/><br/>`PATCH /profile/profile_id`<br/>Executes a partial update of the corresponding `profile_id`. Accepts appropriate parameters in the request body as application/json.<br/><br/>`DELETE /profile/profile_id`<br/>Deletes a profile. User only. | Functional |
| API-05: Goals | `GET /goal/goal_id`<br/>Returns detail about current state of the users current goal. Must be able to see the current progress. I.E. Completed workouts assigned to a goal.<br/><br/>`POST /goal`<br/>Creates a new goal. Accepts appropriate parameters in the request body as application/json.<br/><br/>`PATCH /goal/goal_id`<br/>Executes a partial update of the corresponding `goal_id`. Accepts appropriate parameters in the request body as application/json.<br/><br/>`DELETE /goal/goal_id`<br/>This should delete a goal of the corresponding `goal_id` | Functional |
| API-06: Workout | `GET /workout/workout_id`<br/>Returns details of a workout<br/><br/>`POST /workout`<br/>Creates a new workout. Accepts appropriate parameters in the request body as application/json.<br/><p align="right">_Contributor only._</p><br/>`PATCH /workout/workout_id`<br/>Executes a partial update of the workout corresponding to the provided `workout_id`. Accepts appropriate parameters in the request body as application/json.<br/><p align="right">_Contributor only._</p><br/>If an unauthorized person attempts to update a workout then the server should respond with 403 Forbidden.<br/><br/>`DELETE /workout/workout_id`<br/>Deletes a workout. Accepts appropriate parameters in the request body as application/json.<br/><p align="right">_Contributor only._</p><br/>Deleting a workout may only be done by a contributor and can only delete workouts that they have contributed. If an unauthorized person attempts to delete a workout then the server should respond with 403 Forbidden. | Functional |
| API-07: Exercise | `GET /exercises`<br/>Returns a list of currently available exercises arranged alphabetically by Target muscle group.<br/><br/>`GET /exercises/exercise_id`<br/>Returns a single exercise corresponding to the provided `exercise_id`.<br/><br/>`POST /exercise`<br/>Creates a new exercise. Accepts appropriate parameters in the ineligible body as application/json.<br/><p align="right">_Contributor only._</p><br/><br/>`PATCH /exercise/:exercise_id`<br/>Executes a partial update of the exercise corresponding to the provided `exercise_id`. Accepts appropriate parameters in the exercise body as application/json.<br/><p align="right">_Contributor only._</p><br/>`DELETE /exercise/:exercise_id`<br/>Deletes an exercise.<br/><p align="right">_Contributor only._</p> | Functional |
| API-08: Default Application Responses | The application server should have reasonable responses where the preceding specifications are incomplete:<ul><li>Most successful requests should return either 200 OK, 201 Created or 204 No Content.</li><li>All instances where a database record is created should return 201 Created, with the location of the created resource.</li><li>All instances where the input validation fails or malformed data is passed to an endpoint should return 400 Bad Request.</li><li>All instances where an unauthenticated user is attempting to access endpoints that are strictly authorized (i.e. anything to do with contributor only requests) should return 401 Unauthorized, even if the requested resources don’t exist.</li><li>All instances where the user is authenticated but not authorized to view a particular resource should return 403 Forbidden.</li><li>All instances where requests are made to unknown endpoints should return 404 Not Found.</li><li>Any request where the server enters an error state should fail immediately, without exiting the server process, and return 500 Internal Server Error. While in development, error messages may be included in the response but once deployed the response should not contain any further information. In both cases, the error should also be written to the application log for later debug and analysis.</li><li>Other HTTP response codes may be used where applicable.</li></ul> | Functional |

### Database Requirements
| Identifier | Requirement | Type |
| :--------- | :---------- | :--- |
| DB-01: Complete Storage Solution | All data used by the application must be stored in the database and access to the database must be appropriately controlled. | Non-Functional |
| DB-02: Backups | The database must have a complete backup at least once per day. Backups should be kept for at least seven days. | Non-Functional |
| DB-03: Database Design | While a partial ERD is supplied in Appendix A, it is incomplete and is provided to the candidates as a suggestion. Candidates must alter, or design from scratch, and document a database schema for use by this solution. | Non-Functional |

### Security Requirements
| Identifier | Requirement | Type |
| :--------- | :---------- | :--- |
| SEC-01: User Authentication | Users should be authenticated appropriately before being allowed to interact with the system. All API endpoints (unless otherwise marked) should require an appropriate bearer token to be supplied in the Authorization header of the request. [2FA](https://authy.com/what-is-2fa/) should be enforced.<br/><br/>It is recommended to use an external authentication provider (such as Microsoft, Google, or Gitlab) and the OpenID Connect [Auth Code Flow](https://openid.net/specs/openid-connect-core-1_0.html). If desired, a self-hosted identity provider can be quickly deployed using [Docker](https://hub.docker.com/r/jboss/keycloak/) and [Keycloak](https://www.keycloak.org/).<br/><br/>Failed authentication attempts should prompt a 401 Unauthorized response. Authentication related endpoints should also be subject to a rate limiting policy where, if authentication is attempted too many times (unsuccessfully), then requests from the corresponding address should be temporarily ignored. Candidates should decide on an appropriate threshold for rate limiting. | Functional |
| SEC-02: Input Sanitation | All endpoints that accept input from users must ensure that the provided data is appropriately sanitized or escaped so that it cannot be used in an XSS or injection | Non-Functional |
| SEC-03: Credential Storage | Care should be taken to ensure that administrative credentials (i.e. database credentials) are not hard coded into the application and are instead provided to the application using environment variables. | Non-Functional |
| SEC-04: HTTPS | The final, public facing deployment of the application should enforce communication only over HTTPS. | Non-Functional |

### Performance Requirements
| Identifier | Requirement | Type |
| :--------- | :---------- | :--- |
| PRF-01: Loading Time | The system is expected to be responsive at all times and not ‘hang’ or take excessive time to perform actions. | Non-Functional |
| PRF-02: Error Messages | In the event of an error case, the user should be shown a meaningful error message describing what they have done wrong without being confusing. While error messages should be comprehensive, care should be taken not to expose sensitive information that could compromise the security of the application. | Non-Functional |

### Documentation Requirements
| Identifier | Requirement | Type |
| :--------- | :---------- | :--- |
| DOC-01: User Manual | Candidates should submit a user manual containing instructions for how to perform each action within the system with accompanying screenshots. | Non-Functional |
| DOC-02: API Documentation | Candidates should submit a detailed listing of each API endpoint they create with the following information:<ol><li>Endpoint method.</li><li>Endpoint path.</li><li>Required and accepted headers.</li><li>Accepted parameters</li><li>Expected changes to the data.</li><li>Possible responses and their meanings.</li><li>Possible error cases with explanations.</li></ol> | Non-Functional |
| DOC-03: README.md | Candidates should provide a README file with the following information:<ol><li>A name for the project</li><li>A list of team members and project participants</li><li>Detailed installation instructions to run the service from scratch.</li></ol>The previously mentioned API documentation MAY also be included in the README as opposed to being a separate document.<br/><br/>The user manual MAY NOT be included as part of the README and must be a separate document. | Non-Functional |
| DOC-04: Requirements Specification |||
| DOC-05: Design Document |||

### Other / Miscellaneous Requirements
| Identifier | Requirement | Type |
| :--------- | :---------- | :--- |
| MISC-01: Deliverables | The candidates are expected to deliver the following artifacts:<ol><li>A Git repository containing all code and inline documentation.</li><li>Any and all project documentation, including plans, database schema and instructional material (such as the user manual).</li><li>A live, functional deployment of the completed product.</li><li>A presentation of their product.</li></ol> | Non-Functional |
| MISC-02: Presentation | Candidates must produce a 30 minute presentation which introduces the team, and discuss their product in two parts:<br/><br/>**Development (10 min)**. Candidates must discuss the choices made during development, the difficulties they faced and how they overcame them.<br/><br/>**Feature Demonstration (10 min)**. Candidates must produce a brief overview of the functionality of their final product.<br/><br/>**Questions (10 min)**. Sufficient time should remain for the audience to ask the candidates questions. Candidates should be prepared to defend decisions made throught the development process to the satisfaction of those present. Candidates should create a ‘walk-through’ of the core functions of the system. This should include highlighting how the system behaves differently for different user types, and how each user type can achieve their individual goals within the system. | Non-Functional |

## Requirement Analysis Keywords
Specify keywords used in analysis section.
| Keyword | Description |
| :--- | :--- |
| KeyCloak | Authentication Service used to handle Login Requests |

### Analysis of Requirements
#### API-02: Login
We have opted to use KeyCloak as our Authentication Service & as KeyCloak  serves the same purpose as `API-02: Login` which then renders the requirement useless in our case study. This means we will not be handling `API-02: Login` requirement according to the specification.  
What KeyCloak  handles for us:
* Authenticates a user. Accepts appropriate parameters in the request body as application/json.
* A failed authentication attempt should prompt a 401 Unauthorized response.
* This endpoint should also be subject to a rate limiting policy where if authentication is attempted too many times (unsuccessfully) then requests from the corresponding address should be temporarily ignored.
* Adjustable threshold for rate limiting.

#### DOC-04: Requirements Specification
There is not an official requirement specification document requirement because we have received this resource as course-material. However, this means we do not have the correct document to add our analysis & changes of the requirements.

#### DOC-05: Design Document
Similarly to [DOC-04: Requirements Specification](doc-04-requirements-specification) there is a need for Design Documentation explaining certain decisions made along the way of the case study.

#### DB-02: Backups
We decided that we would use Heroku built in backup system as it will hold up to 5 concurrent backups at one time, giving us plenty of time to download each one locally in case of emergencies. Each backup is created in a 24h (daily) interval, meaning we can have a full work-week of backups in the cloud for free.

#### DB-03: Database Design
Even though the requirements specified that the database design schematic in Appendix A was not complete and needed to be redesigned we decided that it did not need any redesign & that if any additions were to be made they would follow the same pattern as described in Appendix A.

### Changes to Requirements
#### API-02: Login
```json
- Authenticates a user. Accepts appropriate parameters in the request body as application/json.
- A failed authentication attempt should prompt a 401 Unauthorized response.
  This endpoint should also be subject to a rate limiting policy where if authentication is
  attempted too many times (unsuccessfully) then requests from the corresponding address should
  be temporarily ignored. Candidates should decide on an appropriate threshold for rate limiting.
```
```markdown
+ Implement KeyCloak into back-end and front-end of application.  
+ Use an authentication tokens to send/retrieve data to the API.
```

#### DOC-04: Requirements Specification
```json
-
```
```markdown
+  Candidates should provide a document specifying all the requirements needed to fulfill MVP.

   Analyzition of requirements and adjustments made.
   As well as use/test-cases for the critical points in the project.
```

#### DOC-05: Design Document
```json
-
```
```markdown
+ Candidates should provide a document describing the design process of the:
+ • Requirement specifications
+ • Requirements
+ • Issues
+ • Performance
+ • Component Implementation
```

## Final Requirements
### Final Login Requirements
| Identifier | Requirement | Type |
| :--------- | :---------- | :--- |
| API-02: Login | Implement KeyCloak into back-end and front-end of application.<ul><li>Use an authentication tokens to send/retrieve data to the API.</li></ul> | Functional |

### Final Documentation Requirements
| Identifier | Requirement | Type |
| :--------- | :---------- | :--- |
| DOC-04: Requirements Specification | Candidates should provide a document specifying all the requirements needed to fulfill [MVP](https://en.wikipedia.org/wiki/Minimum_viable_product).<br/><br/>Analyzition of requirements and adjustments made.<br/><br/>As well as use/test-cases for the critical points in the project. | Non-Functional |
| DOC-05: Design Document | Candidates should provide a document describing the design process of the:<ul><li>Requirement specifications</li><li>Requirements</li><li>Issues</li><li>Performance</li><li>Component Implementation</li></ol> | Non-Functional |

## MVP
Most Viable Product
| Identifier | Requirement | Status |
| :--------- | :---------- | :----: |
| FE-01 | Login | ✔️ |
| FE-02 | Create Application Frame | ✔️ |
| FE-03 | Create Goal Dashboard | ⚡ |
| FE-05 | View Program/s | ✔️ |
| FE-06 | View Workout/s | ✔️ |
| FE-07 | View Exercise/s | ✔️ |
| FE-08 | Contributor’s Area - Add and Edit Program/s | ✔️ |
| FE-09 | Contributor’s Area - Add and Edit Workout/s | ✔️ |
| FE-10 | Contributor’s Area - Add and Edit  Exercise/s | ✔️ |
| FE-11 | User Profile | ✔️ |
| API-03 | User | ✔️ |
| API-04 | Profile | ✔️ |
| API-05 | Goal | ✔️ |
| API-06 | Workout | ✔️ |
| API-07 | Exercise | ✔️ |
| API-08 | Default Application Responses | ✔️ |
| SEC-01 | User Authentication | ✔️ |
| DB-02 | Backups | ✔️ |
| DOC-01 | User Manual | ✔️ |
| DOC-02 | API Documentation | ✔️ |
| DOC-03 | README.md | ✔️ |
| MISC-01 | Deliverables | ✔️ |
| MISC-02 | Presentation | ✔️ |

### Reasoning behind this MVP
During our discussion we decided that even though we considered certain requirements essential for a production build, that they were not essential for a mock / demo presentation. This is why we have dropped a few features which may sound questionable. We will go into further detail below.

Starting in order of `MeFit Case` requirements:  

| Identifier | Requirement | Reasoning | Status | 
| :--------- | :---------- | :-------- | :----: |
| FE-04 | View / Set Goals | Having goals is important to complete a difficult or monotone task, however, in the grand scheme of our application it does not make sense to focus on an aspect which can be demonstrated elsewhere in the application. We would like to implement Goals at a later date, however, they are not essential to make the application work as intended. | ⚡ |
| API-01 | No Query Parameters | We anticipate that we will complete this requirement per automatically, however, we do not consider this something that we should put energy into as by using Hibernate in Springboot with Repository Design Pattern allows us to modify our endpoints quite freely. | ⚡ |
| API-02 | Login | As we decided in our planning phase that we were going to implement KeyCloak Services to handle our authentication we did not need to handle authentication in our back-end. | ❌ |
| DB-03 | Database Design | By inspecting the MeFit Case document we decided that with only a few minor alterations we can get an MVP out in time without needing to redesign the whole database design. | ❌ |
| SEC-02 | Input Sanitation | Since we are using Hibernate, Springboot & Spring Security with KeyCloak we are quite confident that our database will be secure enough during our mock & final case presentation to Noroff & Experis Academy. Input Sanitation is an important step before production, so we would like to spend time on proper input sanitation if we have time. | ❌ |
| SEC-03 | Credential Storage | Since we are using KeyCloak this step is handled for us by their services. Any user related authentication is stored on their services behind a string ID which we will encrypt in our database. | ❌ |
| SEC-04 | HTTPS | HTTP Security is important, however, due to timeconstraints and limited knowledge on how to work with CORS and HTTPS overall we decided that server communication could also allow HTTP. We would however work towards only allowing HTTPS eventually. | ⚡ |
| PRF-01 | Loading Time | During our previous projects at Noroff we all felt that Loading times were not really an issue we had encountered. Though we strive for good performance, it is not crucial for an MVP application to have optimal loading times. | ⚡ |
| PRF-02 | Error Messages | As we are the only ones using the application with access to developer tools we also did not anticipate Error Messages to the end-user to be a crucial moment in the development process | ✔️ |
| DOC-04 | Requirement Specification | We've added Requirement Specification document where we will track our current progress status on each requirement (besides Github Issues). As it is an addition it is not included in the MVP. | ⚡ |
| DOC-05 | Design Document | Similarly to Requirements Specification we've added Design Documentation as a requirement. And as this is also an addition to the requirements it is not included in MVP. | ⚡ |

Excluded requirements
| Identifier | Requirement | Status | 
| :--------- | :---------- | :----: |

## Validation of Requirements
| Icon | Description |
| :--: | :---------- |
| ✔️ | Completed |
| ⚡ | In Progress |
| ❌ | Not Started |

| Identifier | Status | Issues |
| :--------- | :----: | :-------- |
|  |
| <h3>Front-End</h3> |
|  |
| FE-01: Login | ⚡ | [#23](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/23), [#24](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/24), |
| FE-02: Application Frame | ✔️ | [#7](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/7) |
| FE-03: Goal Dashboard | ⚡ | [#8](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/8) |
| FE-04: View or Set Goals | ⚡ | [#8](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/8), [#9](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/9), [#10](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/10), [#11](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/11), [#11](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/11), [#12](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/12) |
| FE-05: View Program/s | ✔️ | [#13](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/13) |
| FE-06: View Workout/s | ✔️ | [#20](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/20) |
| FE-07: View Exercise/s | ✔️ | [#21](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/21) |
| FE-08: Contributor’s Area - Add and Edit Programs | ✔️ | [#72](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/72) |
| FE-09: Contributor’s Area - Add and Edit Workouts | ⚡ | [#72](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/72) |
| FE-10: Contributor’s Area - Add and Edit Exercises | ✔️ | [#72](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/72) |
| FE-11: User Profile | ✔️ | [#16](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/16), [#17](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/17), [#18](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/18) |
|  |
| <h3>API</h3> |
|  |
| API-01: No Query Parameters | ⚡ | |
| API-02: Login | ❌ | [#22](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/22) |
| API-03: User | ✔️ | [#25](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/25) |
| API-04: Profile | ✔️ | [#43](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/43), [#49](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/49) |
| API-05: Goals	| ✔️ | [#44](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/44) |
| API-06: Workout | ✔️ | [#26](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/26) |
| API-07: Exercise | ✔️ | [#27](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/27) |
| API-08: Default Application Responses	| ✔️ | [#67](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/67) |
|  |
| <h3>Database</h3> |
|  |
| DB-01: Complete Storage Solution | ✔️ | |
| DB-02: Backups | ✔️ | |
| DB-03: Database Design | ❌ | |
|  |
| <h3>Security</h3> |
|  |
| SEC-01: User Authentication | ✔️ | [#39](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/39) |
| SEC-02: Input Sanitation | ❌ | [#68](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/68) |
| SEC-03: Credential Storage | ❌ | [#69](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/69) |
| SEC-04: HTTPS | ❌ | [#70](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/70) |
|  |
| <h3>Performance</h3> |
|  |
| PRF-01: Loading Time | ⚡ | [#14](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/14) |
| PRF-02: Error Messages | ✔️ | [#71](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/71) |
|  |
| <h3>Documentation</h3> |
|  |
| DOC-01: User Manual | ✔️ | [#28](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/28) |
| DOC-02: API Documentation | ✔️ | [#19](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/19) |
| DOC-03: README.md | ✔️ | [#15](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/15) |
| DOC-04: Requirements Specification | ⚡ | [#64](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/64) |
| DOC-05: Design Document | ⚡ | [#66](https://github.com/Cusatelli/Case-Se-Java-MeFit/issues/66) |
|  |
| <h3>Misc</h3> |
|  |
| MISC-01: Deliverables | ✔️ | |
| MISC-02: Presentation | ✔️ | |
