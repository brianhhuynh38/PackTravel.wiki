## Introduction

With our iteration, we modified the `User` model in order to be able to store and track any rides they have been approved for previously. This was done in order to achieve Iteration 1's goal of creating a Ride History functionality.

## Previous Model

```json
{
    "User": {
        "username": "string",
        "unityid": "string",
        "fname": "string",
        "lname": "string",
        "email": "string",
        "password": "string",
        "phone": "string"
    }
}
```

## New Model

```json
{
    "User": {
        "username": "string",
        "unityid": "string",
        "fname": "string",
        "lname": "string",
        "email": "string",
        "password": "string",
        "phone": "string",
        "ride_history": "array[JSON]"
    }
}
```
