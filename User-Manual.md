# Getting Started
Some introductory text...

## 📚 Documentation
Additional information about the documentation.

### 🔑 Authentication
A detailed instruction on how to authenticate yourself to get access to certain features of the MeFit application & how to set up your account.

### Create Account
1. Go to the [webpage home](https://java-se-mefit-frontend-develop.herokuapp.com)
2. Click on `register` to register as a new user.
3. You will be redirected to KeyCloak to register a new user.
4. Fill in the form with your credentials:
   1. First name
   2. Last name
   3. Email address
   4. Username
   5. Password
   6. Confirm Password
5. Click `Register`
6. You will now be redirected to the Dashboard already logged in to your account.

### Fill in your information
1. Go to [`Dashboard`](https://java-se-mefit-frontend-develop.herokuapp.com/dashboard)
2. Click `Address`
3. Fill in your information:
   1. Address Line 1
   2. Address Line 2
   3. Address Line 3
   4. Postal Code
   5. City
   6. Country
4. Click `Save` to update your information.

### Register to a Program
1. Go to [`Programs`](https://java-se-mefit-frontend-develop.herokuapp.com/dashboard/program)
2. Click on the program you wish to enlist.
3. Set a goal
   1. How long of a duration you wish to attend the program.
4. Click `Enlist`
5. You can now see your active Program in the Dashboard.

### Register a new Program
**Prerequisites**
1. Admin access.
2. Contributor access.

**Steps**  
1. Go to [`Programs`](https://java-se-mefit-frontend-develop.herokuapp.com/dashboard/program)
2. Click `Create new Program`
3. Fill in the form:
   1. Program name
   2. ...

#### Login
How to login to your account

#### Token
Short description about a token.
* Retrieve
  * Some text about how to retrieve the access token granted on successful token request.
* Use
  * Some text about how to use the token to get access to the API-Endpoints

### 📬 Requests
How to make requests to the API.

#### 🔍 Find
```java
public void findById(Long id) {
    // TODO: Find user by ID code goes here
}
```

#### 🔨 Create
```java
public User create(User user) {
    // TODO: Create user code goes here
}
```

#### 🩹 Update
```java
public void update(Long id, User user) {
    // TODO: Update user code goes here
}
```

#### ⚠️ Remove
```java
public void remove(Long id) {
    // TODO: Remove user code goes here
}
```
