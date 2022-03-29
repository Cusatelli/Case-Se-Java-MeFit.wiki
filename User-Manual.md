# Getting Started
Some introductory text...

## 📚 Documentation
Additional information about the documentation.

### 🔑 Authentication
A detailed instruction on how to authenticate yourself to get access to certain features of the MeFit application & how to set up your account.

<hr/>

## User
Since an Admin is also a Contributor and User these steps apply to creating an Admin profile account as well. Similarily, a Contributor is also a User, but not an Admin.

### 🔒 Account Setup
#### Create Account
**Prerequisites**
1. Not logged in as a user.
2. Not registered on the platform.

**Steps**  
1. Go to the [webpage home](https://java-se-mefit-frontend-develop.herokuapp.com)
2. Click on `login` to register as a new user.
3. You will be redirected to KeyCloak to login as user.
4. Click on `New user? Register` to register as a new user.
5. You will be redirected to KeyCloak to register a new user.
6. Fill in the form with your credentials:
   1. First name
   2. Last name
   3. Email
   4. Username
   5. Password
   6. Confirm Password
7. Click `Register`
8. You will now be redirected to the Dashboard already logged in to your account.

**Example**
```bash
First name
┌──────────────────────┐
│ John                 │
└──────────────────────┘
Last name
┌──────────────────────┐
│ Doe                  │
└──────────────────────┘
Email
┌──────────────────────┐
│ johndoe@email.com    │
└──────────────────────┘
Username
┌──────────────────────┐
│ johndoe              │
└──────────────────────┘
Password
┌──────────────────────┐
│ 123Password          │
└──────────────────────┘
Confirm Password
┌──────────────────────┐
│ 123Password          │
└──────────────────────┘
```

<hr/>

#### Login to Account
**Prerequisites**
1. Not logged in as a user.
2. Registered on the platform.

**Steps**  
1. Go to the [webpage home](https://java-se-mefit-frontend-develop.herokuapp.com)
2. Click on `login`.
3. You will be redirected to KeyCloak to login as user.
4. Fill in the form with your credentials:
   1. Username or email
   2. Password
7. Click `Sign In`
8. You will now be redirected to the Dashboard logged in to your account.

**Example**
```bash
Username or email
┌──────────────────────┐
│ johndoe              │
└──────────────────────┘
Password
┌──────────────────────┐
│ 123Password          │
└──────────────────────┘
```

<hr/>

#### Fill in your information
**Prerequisites**
1. Logged in as a registered user.

**Steps**  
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

**Example**
```
Address Line 1
┌──────────────────────┐
│ Tongass Ave          │
└──────────────────────┘
Address Line 2
┌──────────────────────┐
│ 2417                 │
└──────────────────────┘
Address Line 3
┌──────────────────────┐
│ #111                 │
└──────────────────────┘
Postal Code
┌──────────────────────┐
│ 99901                │
└──────────────────────┘
City
┌──────────────────────┐
│ Ketchikan            │
└──────────────────────┘
Country
┌──────────────────────┐
│ USA                  │
└──────────────────────┘
```

<hr/>

#### Edit personal details
**Prerequisites**
1. Logged in as a registered User, Contributor or Admin

**Steps**
1. Click on your name, i.e `John Doe`.
2. Click `Edit profile`.
3. Here you can edit your personal details, such as 
   1. Weight
   2. Height
   3. Medical condition
   4. Disabilities.
6. Click `Submit Query`.

**Example**
```bash
Weight (in kg)
┌──────────────────────┐
│ 80                   │
└──────────────────────┘
Height (in meters)
┌──────────────────────┐
│ 1.87                 │
└──────────────────────┘
Medical Condition
┌──────────────────────┐
│ Arthritis, High BP   │
└──────────────────────┘
Disabilities
┌──────────────────────┐
│ No thumbs, Crooked   |
| Feet                 │
└──────────────────────┘
```

#### Edit account details
**Prerequisites**
1. Logged in as a registered User, Contributor or Admin

**Steps**
1. Click on your name, i.e `John Doe`.
2. Click `Edit profile`.
4. You can edit your account details by clicking `Edit account`. You will be redirected to KeyCloak Account page.
5. Click `Personal Info`.
6. Edit the details you wish to change.
   1. Email
   2. First name
   3. Last name
7. Click save to verify.

**Example**  
```bash
Username <--- Can not be changed
┌──────────────────────┐
│ johndoe              │
└──────────────────────┘
Email
┌──────────────────────┐
│ johndoe@email.com    │
└──────────────────────┘
First name
┌──────────────────────┐
│ John                 │
└──────────────────────┘
Last name
┌──────────────────────┐
│ Doe                  │
└──────────────────────┘
```

#### Edit account password
**Prerequisites**
1. Logged in as a registered User, Contributor or Admin

**Steps**
1. Click on your name, i.e `John Doe`.
2. Click `Edit profile`.
4. You can edit your account details by clicking `Edit account`. You will be redirected to KeyCloak Account page.
5. Click `Signing in` to change password.
6. Click `Update` in Password.
7. Verify that it is you by entering your login credentials again.
   1. Username or email
   2. Password
8. Update password.
   1. New Password
   2. Confirm password
9. Submit

**Example**  
```bash
# Verify your identity
Username or email
┌──────────────────────┐
│ johndoe              │
└──────────────────────┘
Password
┌──────────────────────┐
│ 123Password          │
└──────────────────────┘
```
```bash
# Update Password
New Password
┌──────────────────────┐
│ SuperSecretPassword2 │
└──────────────────────┘
Confirm password
┌──────────────────────┐
│ SuperSecretPassword2 │
└──────────────────────┘
```

#### Delete account
**Prerequisites**
1. Logged in as a registered User, Contributor or Admin

**Steps**
1. Click on your name, i.e `John Doe`.
2. Click `Edit profile`.
4. You can edit your account details by clicking `Edit account`. You will be redirected to KeyCloak Account page.
5. Click `Personal Info`.
6. Click `Delete Account`.
7. Confirm by clicking `Delete`.
8. Verify your identity.
   1. Username or email
   2. Password
   3. `Confirm`
9. Click `Confirm deletion` to delete or `Cancel` to cancel.

**Example**  
```bash
# Verify your identity
Username or email
┌──────────────────────┐
│ johndoe              │
└──────────────────────┘
Password
┌──────────────────────┐
│ 123Password          │
└──────────────────────┘
```

### 🔍 View
#### View existing Exercises
**Prerequisites**
1. Logged in as a registered User, Contributor or Admin

**Steps**
1. Go to [`Dashboard`](https://java-se-mefit-frontend-develop.herokuapp.com/dashboard).
2. Click [`Exercises`](https://java-se-mefit-frontend-develop.herokuapp.com/dashboard/exercise).

#### View existing Workout
**Prerequisites**
1. Logged in as a registered User, Contributor or Admin

**Steps**
1. Go to [`Dashboard`](https://java-se-mefit-frontend-develop.herokuapp.com/dashboard).
2. Click [`Workouts`](https://java-se-mefit-frontend-develop.herokuapp.com/dashboard/workout).

#### View existing Program
**Prerequisites**
1. Logged in as a registered User, Contributor or Admin

**Steps**
1. Go to [`Dashboard`](https://java-se-mefit-frontend-develop.herokuapp.com/dashboard).
2. Click [`Programs`](https://java-se-mefit-frontend-develop.herokuapp.com/dashboard/program).

### 🏫 Register
#### Register to a Program
**Prerequisites**
1. Logged in as a registered User.

**Steps**  
1. Go to [`Dashboard`](https://java-se-mefit-frontend-develop.herokuapp.com/dashboard)
2. Navigate down to `Available Programs`.
4. Click `Add`.
5. You can now see your active Program in the Dashboard under `Your programs!` at the top.

<hr/>

## Contributor
Previous steps in [User](#user) applies to a Contributor as well.

### 🔨 Create
#### Create a new Exercise
**Prerequisites**
1. Contributor access  
   (admin has contributor access!).

**Steps**  
1. Go to [`Contributor Area`](https://java-se-mefit-frontend-develop.herokuapp.com/contributor/)
2. Click [`Exercises`](https://java-se-mefit-frontend-develop.herokuapp.com/contributor/exercise), you will now see `Manage exercises`.
2. Click `+` under the title to add a new exercise.
3. Fill in the Create Exercise form:
   1. Name
   2. Targeted Muscle Group (*Seperate by comma ( `,` )*)
   3. Descripion
   4. Image url
   5. Video Link
4. Click `Save` to create your new Exercise.
5. You can now see the newly created Exercise in [`Exercises`](https://java-se-mefit-frontend-develop.herokuapp.com/contributor/exercise)

**Example**  
```bash 
Name
┌──────────────────────┐
│ Push Ups             │
└──────────────────────┘
Targeted Muscle Group
┌──────────────────────┐
│ Chest, Shoulder,     │
│ Core, Back, Legs,    │
│ Arms                 │
└──────────────────────┘
Description
┌──────────────────────┐
│ The abdominal        │
│ muscles used to hold │
│ the body rigid       │
│ during the push-up   │
│ are the rectus       │
│ abdominis and the    │
│ internal and         │
│ external obliques.   │
└──────────────────────┘
Image URL
┌──────────────────────┐
│ https://external-    │
│ content.duckduckgo.  │
│ com/iu/?u=https%3A%2 │
│ F%2Fstatic2.theriche │
│ stimages.com%2Fword  │
│ press%2Fwp-content%2 │
│ Fuploads%2F2019%2F02 │
│ %2FPush-Up.jpg&f=1&n │
│ ofb=1                │
└──────────────────────┘
Video Link
┌──────────────────────┐
│ https://www.youtube. │
│ com/watch?v=eFOSh8vp │
│ d6I                  │
└──────────────────────┘
```

<hr/>

#### Create a new Workout
**Prerequisites**
1. Contributor access  
   (admin has contributor access!).

**Steps**  
1. Go to [`Contributor Area`](https://java-se-mefit-frontend-develop.herokuapp.com/contributor/)
2. Click [`Workouts`](https://java-se-mefit-frontend-develop.herokuapp.com/contributor/workout), you will now see `Manage workouts`.
2. Click `+` under the title to add a new workout.
3. Fill in the Create Workout form:
   1. Name
   2. Type
   3. Select exercise from the list of available exercises.
   4. For each exercise add the number of repetitions you wish to do for each set.
   5. Add as many exercises as you want.
4. Click `Save` to create your workout.
5. You can now see the newly created Workout in [`Workouts`](https://java-se-mefit-frontend-develop.herokuapp.com/contributor/workout)

**Example**  
```bash 
Name
┌──────────────────────┐
│ Bodybuilding         │
└──────────────────────┘
Type
┌──────────────────────┐
│ Strength             │
└──────────────────────┘
Selected Exercises
┌──────────────────────┐
│ Squats  (10 reps)    │
└──────────────────────┘
┌──────────────────────┐
│ Squats  (5 reps)     │
└──────────────────────┘
┌──────────────────────┐
│ Squats  (3 reps)     │
└──────────────────────┘
┌──────────────────────┐
│ Push-Up (20 reps)    │
└──────────────────────┘
```

<hr/>

#### Create a new Program
**Prerequisites**
1. Contributor access  
   (admin has contributor access!).

**Steps**  
1. Go to [`Contributor Area`](https://java-se-mefit-frontend-develop.herokuapp.com/contributor/)
2. Click [`Programs`](https://java-se-mefit-frontend-develop.herokuapp.com/contributor/program), you will now see `Manage programs`.
2. Click `+` under the title to add a new program.
3. Fill in the Create Program form:
   1. Name
   2. Category
   3. Select workouts from the list of available workouts (Add as many as you wish).
4. Click `Save` to create your program.
5. You can now see the newly created Program in [`Programs`](https://java-se-mefit-frontend-develop.herokuapp.com/contributor/program)


**Example**
```bash 
Name
┌──────────────────────┐
│ Bodybuilders Dream   │
└──────────────────────┘
Category
┌──────────────────────┐
│ Strength             │
└──────────────────────┘
Selected Workouts
┌──────────────────────┐
│ Bodybuilding         │
└──────────────────────┘
┌──────────────────────┐
│ Legs                 │
└──────────────────────┘
┌──────────────────────┐
│ Abdominal            │
└──────────────────────┘
```

<hr/>

**Note**: The recomended workflow is as follows: Create Exercises -> Workouts -> Program

### 🚧 Edit
#### Edit Exercise
#### Edit Workout
#### Edit Program

## Admin
Currently Admin does not have any special privelages above Contributor status.

<hr/>

<!-- 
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
``` -->
