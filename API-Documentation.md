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

## Guides & Tutorials
### Quick-Start Guide
#### GET
`endpoint` is the location after API_URL. Meaning, if you want to fetch an user with the ID 1 you would type `user/1` as your endpoint.

```javascript
const fetch = async (endpoint) => {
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

#### POST
```javascript
const createExercise = async (exercise, endpoint) => {
    try {
        // Url to POST to API with a response
        const response = await fetch(`${API_URL}/${endpoint}`, {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
            },
            body: JSON.stringify({
                ...exercise,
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

#### Create a user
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
        const response = await fetch(`${API_URL}/user`, options);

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

## Examples & Use Cases
## Endpoints
### Address
### Exercise
### Goal
### Profile
### Program
### Set
### User
### Workout
<div align="right">Work in Progress</div>
