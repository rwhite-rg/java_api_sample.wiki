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

..to allow for an inversion of control pattern.  Then using @Autowired and @Qualifier, we can inject the Repositories into the Controller for use there.

## Formatter

I'd separate the formatting into its own class and inject that within the repos where they're needed.  We can then use separate types of formatters when needed in each repository.  We can switch between them using @Configuration objects.

Once again, we can use an interface:
FormatterInterface

...to use the inversion of control pattern, using a public method format() which would be common among all of the implementations.

Here's a quick photo of a sketch that I made illustrating a lot of these ideas (although the IoC pattern stuff isn't illustrated well because I was still thinking it up when I was doing this first draft).

[[/images/class_structure_jira_api.jpg|Class Structure For Jira API access]]