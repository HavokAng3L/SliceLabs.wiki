# What is an API
An API is an application programming interface. It is like a set of rules for how software can talk with each other.
For example, a web application usually has a front-end and a back-end. The front-end and back-end communicate via an API to get data from the front-end to the back-end and vise versa.

The front-end makes a request to the back-end (a server) via an HTTP request. Then, the back-end processes the request & sends the front-end a response.

## RESTful APIs
RESTful API stands for Representational State Transfer API and is a set of rules that dictate how software systems can communicate. 
You can read more about RESTful APIs here: https://konghq.com/blog/learning-center/what-is-restful-api

We will be covering HTTP Methods as they are used for RESTful API communication.
* GET - Retrieve data from a source
* POST - Create data for a source to store
* PUT - Replace existing data from a source
* PATCH - Update some data from a source
* DELETE - Remove data from a source

## Request & Response
At the foundation of HTTP communication, and other forms of API communication, a request sent to one device is followed by a response back to the sending device.

A request in HTTP can contain a payload, or the information that needs processing, called the body. This also goes for the response.
**NOTE**: Not all HTTP Methods will contain a request or response body. For example, in a GET request, a request Body is not required.