# API Design
This page is for laying out what the API will do and how it will be done.

## RESTful API

RESTful API stands for Representational State Transfer, a standard for how web services should communicate, usually over HTTP.

The API exposes resources to the client via URL & HTTP methods (GET, POST, PUT, DELETE).

**For Example: (Using the GET HTTP method)**
* /users - returns all the users
* /users/12A - returns the user with the ID of "12A"
* /users/12A/posts - returns the posts of the user with ID of "12A"

The client MUST provide ALL needed information so the server to understand the request. 

The resource requested can be represented in different formats such as JSON, YAML & XML.

## HTTP Status Codes

The server that the client accesses can return a status code, indicating the result of the request:

* 200 - OK
* 201 - CREATED
* 204 - NO CONTENT
* 400 - BAD REQUEST
* 401 - UNAUTHORIZED
* 404 - NOT FOUND
* 500 - SERVER ERROR

## Design Best Practices
1. Use nouns for resource names
> * /posts/12 NOT /getPosts
2. Use plural nouns for collections
3. Use HTTP Methods CORRECTLY
4. Use consistent naming
5. Return the correct HTTP Method
6. Support filtering, pagination & sorting