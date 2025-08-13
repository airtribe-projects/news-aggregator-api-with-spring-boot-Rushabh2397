# Personalized News API

A Spring Boot REST API for personalized news based on user preferences. This application allows users to register, log in, set their news preferences, and retrieve news articles tailored to their interests.

## Features

- User authentication using JWT tokens
- User registration and login
- Fetch personalized news based on user preferences
- Postgres DB

## API Endpoints

- `POST /api/auth/register`: Register a new user
- `POST /api/auth/login`: Log in a user and receive JWT token
- `Post /api/preferences`: add the news preferences for the logged-in user
- `GET /api/preferences`: Retrieve the news preferences for the logged-in user
- `PUT /api/preferences`: Update the news preferences for the logged-in user
- `GET /api/news`: Fetch news articles based on the logged-in user's preferences




## Testing the API

You can test the API using Postman or curl. Here are some examples:

### Register a new user

```bash
curl --location 'http://localhost:5000/api/auth/register' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email":"example@gmail.com",
    "password":"Qwerty@1234",
    "firstName":"Jhon",
    "lastName":"Doe",
    "phone":"9883007456"
}'
```


