# Synopsis

This article is designed to inform the reader of the planned architecture for the Spring Boot sample.

# Details

I'm finding myself running out of time, so I'm going to put down my thoughts on the design of the service and that will have to do, unfortunately.  It's not what I wanted to convey, but I'm trying to stay in the essence of the exercise.

I would design the application with 3 layers:

* Controller - obviously, the place to store business logic
* Repository - a place to store the data logic layer
* Model - direct access to stores, which I might repurpose to access the Jira API (if Spring Boot allows for that, that is...in which case, I'd work through the Repository layer)

## Controller

I'd use a route to describe the sum endpoint with access to this Controller layer.  It'd be very simple, calling for the Jira API call in the Repository layer and then sending the job to the RabbitMQ queue.  The way I've accessed a queue in RabbitMQ is using a POST to the server containing the RabbitMQ queue and setting up queues there (with a dead letter queue) to listen for POSTs.

## Repository

I'd define 2 Repositories - one for the access to Jira and another for the access to RabbitMQ (unless I'm able to repurpose the Model layer for that behavior, which I think would be a better architectural concept).

If this was PHP, I'd use a library like Guzzle to manage GET/POST CURL requests to servers, which would be the basis of the call to Jira and RabbitMQ.  I'm sure Java has a similar type of library (or open up a stream to the URL directly...I'm so rusty on my Java knowledge).

I'd define Repositories via interface:

RepositoryInterface

...and implement that interface to ....

TO BE CONTONDERED