## API Documentation 🚀 
Just getting started?  
Check out our [Quick-Start Guide](#quick-start-guide)

Base URL
```bash
https://case-se-java-mefit.herokuapp.com/api
```

## Reference
The MeFit API is organized around [REST](https://en.wikipedia.org/wiki/Representational_state_transfer). Our API has easy to understand and predicitible resource-oriented URLs, accepts request bodies, returns JSON-encoded responses, and uses standard HTTPS response codes, authentication and verbs.

Login to get access to the API with your token-key [here]().

<div align="right">Work in Progress</div>

## Endpoints
For a more detailed and always up to date version of the endpoints please refer to our [Swagger OpenAPI Documentation](http://case-se-java-mefit.herokuapp.com/swagger-ui/index.html)
### Address
#### General
Header method: `GET | POST`
```
http://case-se-java-mefit.herokuapp.com/api/address
```

#### By ID
replace `{id}` with your numerical id value.  
Header method: `GET`
```
http://case-se-java-mefit.herokuapp.com/api/address/{id}
```

### Exercise
#### General
Header method: `GET | POST`
```
http://case-se-java-mefit.herokuapp.com/api/exercise
```

#### By ID
replace `{id}` with your numerical id value.  
Header method: `GET`
```
http://case-se-java-mefit.herokuapp.com/api/exercise/{id}
```

### Goal
#### General
Header method: `GET | POST`
```
http://case-se-java-mefit.herokuapp.com/api/goal
```

#### By ID
replace `{id}` with your numerical id value.  
Header method: `GET`
```
http://case-se-java-mefit.herokuapp.com/api/goal/{id}
```

### Profile
#### Get all Profiles
Header method: `GET`
```
http://case-se-java-mefit.herokuapp.com/api/profile
```

#### Get Profile By Id
Replace `{id}` with your numerical id value.  
Header method: `GET`
```
http://case-se-java-mefit.herokuapp.com/api/profile/{id}
```

#### Update Profile data
Replace `{id}` with your numerical id value & `{data}` with your object type i.e Exercise, Program etc.  
Header method: `PATCH`
```
http://case-se-java-mefit.herokuapp.com/api/profile/{id}/{data}
```

#### Update Workouts relations in Profile
Replace `{id}` with your numerical id value.  
Body takes a list of Workouts.  
Header method: `PATCH`  
```
http://case-se-java-mefit.herokuapp.com/api/profile/{id}/workouts
```

#### Update Programs relations in Profile
Replace `{id}` with your numerical id value.  
Body takes a list of Programs.  
Header method: `PATCH`  
```
http://case-se-java-mefit.herokuapp.com/api/profile/{id}/programs
```

#### Delete a Workout relation in Profile
Replace `{id}` with your numerical id value.  
Header method: `DELETE`  
```
http://case-se-java-mefit.herokuapp.com/api/profile/{profile_id}/workout/{workout_id}
```

#### Delete a Program relation in Profile
Replace `{id}` with your numerical id value.  
Header method: `DELETE`  
```
http://case-se-java-mefit.herokuapp.com/api/profile/{profile_id}/program/{program_id}
```

### Program
#### General
Header method: `GET | POST`
```
http://case-se-java-mefit.herokuapp.com/api/program
```

#### By ID
Replace `{id}` with your numerical id value.  
Header method: `GET | PATCH | DELETE`
```
http://case-se-java-mefit.herokuapp.com/api/program/{id}
```

### Set
#### General
Header method: `GET | POST`
```
http://case-se-java-mefit.herokuapp.com/api/set
```

#### By ID
Replace `{id}` with your numerical id value.  
Header method: `GET | PATCH | DELETE`
```
http://case-se-java-mefit.herokuapp.com/api/set/{id}
```

### User
#### General
Replace `{id}` with your string id value (KeyCloak).  
Header method: `GET | POST | PATCH | DELETE`
```
http://case-se-java-mefit.herokuapp.com/api/user/{id}
```
```
http://case-se-java-mefit.herokuapp.com/api/user
```

#### Get all
Header method: `GET`
```
http://case-se-java-mefit.herokuapp.com/api/user
```

### Workout
#### General
Header method: `GET | POST`
```
http://case-se-java-mefit.herokuapp.com/api/workout
```
#### By ID
Replace `{id}` with your numerical id value.  
Header method: `GET | PATCH | DELETE`
```
http://case-se-java-mefit.herokuapp.com/api/workout/{id}
```

## How to use
### GET
`endpoint` is the location after `API_URL`. Meaning, if you want to get an user with the ID `1` you would type `"user/1"` as your endpoint.

```javascript
const get = async (endpoint) => {
    try {
        // Url to GET from API with a response
        const response = await fetch(`${API_URL}/${endpoint}`);

        // If you do not get a 200 response back from the API
        if(!response.ok) {
            // error message
            return new Error(`Could not fetch ${endpoint}.`);
        }

        // Extract data from response
        const data = await response.json();

        // on success
        return [null, data];
    } catch(error) {
        // on failure
        return [error.message, null];
    }
}
```

### POST
`object` is the data you wish to send to the database. For example an Exercise.<br>
 `endpoint` is the location after `API_URL`.<br>
 So, if you want to create an exercise you would type `"exercise"` as your endpoint and pass in the `exercise object` as the data you want to create.

```javascript
const post = async (object, endpoint) => {
    try {
        // Url to POST to API with a response
        const response = await fetch(`${API_URL}/${endpoint}`, {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
            },
            body: JSON.stringify({
                ...object,
            }),
        });

        // If you do not get a 200 response back from the API
        if(!response.ok) {
            // error message
            return new Error(`Could not POST ${endpoint}.`);
        }

        // Extract data from response
        const data = await response.json();

        // on success
        return [null, data];
    } catch(error) {
        // on failure
        return [error.message, null];
    }
}
```

### PATCH
`id` is the data objects identification token in the database. This must match the object you wish to modify.<br>
`object` is the data you wish to send to the database. For example an Exercise.<br>
 `endpoint` is the location after `API_URL`.<br>
 Thus, if you want to update an exercise you would type (for example) `1` as the ID, the `exercise object` you modified & `"exercise"` as your endpoint.

```javascript
const patch = async (id, object, endpoint) => {
    try {
        // Url to PATCH in API by ID with a response
        const response = await fetch(`${API_URL}/${endpoint}/${id}`, {
            method: "PATCH",
            headers: {
                "Content-Type": "application/json",
            },
            body: JSON.stringify({
                ...object,
            }),
        });

        // If you do not get a 200 response back from the API
        if(!response.ok) {
            // error message
            return new Error(`Could not PATCH ${endpoint}.`);
        }

        // Extract data from response
        const data = await response.json();

        // on success
        return [null, data];
    } catch(error) {
        // on failure
        return [error.message, null];
    }
};

```

### DELETE
`id` is the data objects identification token in the database. This must match the object you wish to delete.<br>
 `endpoint` is the location after `API_URL`.<br>
 Thus, if you want to delete an exercise you would type (for example) `1` as the ID & `"exercise"` as your endpoint.

```javascript
const delete = async (id, endpoint) => {
    try {
        // Url to DELETE from API by ID with a response
        const response = await fetch(`${API_URL}/${endpoint}/${id}`, {
            method: "DELETE",
        });

        // If you do not get a 200 response back from the API
        if(!response.ok) {
            // error message
            return new Error(`Could not DELETE ${endpoint}.`);
        }

        // Extract data from response
        const data = await response.json();

        // on success
        return [null, data];
    } catch(error) {
        // on failure
        return [error.message, null];
    }
}
```

## Examples & Use Cases
<div align="right"><b>Work in Progress</b></div>

### Quick-Start Guide
Lets start with creating an user before we continue.
A typical user object might look something like this:
```javascript
const user = {
    id: null,
    firstName: "John",
    lastName: "Doe",
    password: "123SecretPassword",
    isContributor: false,
    isAdmin: false
}
```
Note that the user ID is not set to anything yet. This is because KeyCloak will generate a new userId for us behind the scenes.

This ID will look something like this:
```javascript
"jdaw7921-79da-982s-sk89-789da89wa8sa"
```

<div align="right"><b>Work in Progress</b></div>

#### Create an user with KeyCloak in JavaScript
```javascript
async function registerUser(keycloak, user) { 
    // Options - Set method (GET, POST, PATCH etc)
    const options = {
        method: 'POST',
        headers: {
            "Authorization": `Bearer ${keycloak.token}`,
            "Content-Type": "application/json",
            "Access-Control-Allow-Origin": `${API_URL}`,
            "Access-Control-Allow-Credentials": "true"
        },
        body: await JSON.stringify(user)
    };

    try {
        // Url to fetch from API with a response
        const response = await fetch(`${API_URL}/user`, {
            method: 'POST',
            headers: {
                "Authorization": `Bearer ${keycloak.token}`,
                "Content-Type": "application/json",
                "Access-Control-Allow-Origin": `${API_URL}`,
                "Access-Control-Allow-Credentials": "true"
            },
            body: await JSON.stringify(user)
        });

        // Extract data from response
        const data = await response.json();

        // on success
        return [null, data];
    } catch(error) {
        // on failure
        return [error.message, null];
    }
}
```

Once the user has been created the Backend will have created a userprofile for us automatically. If we want to see our profile and edit it we would simply get our user by the ID and look at the profile json output.
```javascript
const getProfile = async () => {
    try {
        // Url to GET from API with a response
        const response = await fetch(`${API_URL}/user/jdaw7921-79da-982s-sk89-789da89wa8sa`);

        // If you do not get a 200 response back from the API
        if(!response.ok) {
            // error message
            return new Error(`Could not fetch ${endpoint}.`);
        }

        // Extract data from response
        const data = await response.json();

        // on success
        return [null, data];
    } catch(error) {
        // on failure
        return [error.message, null];
    }
}
```

<div align="right">Work in Progress</div>
