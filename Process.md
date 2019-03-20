# Synopsis

This article is designed to illustrate the design process that I'm using to complete this exercise.  It's meant to provide insight into the thought process I use to attack a problem like this.  I don't usually go into this much detail, but I'm doing this to provide a better experience for someone who may seek to interview me (or is interviewing me now!).  I do keep a rigorous set of notes on the development process for each ticket, though.

# Summary

## Work Style

Currently, I like to use Pomodoro to manage my time effectively.  Pomodoro is a set of time increments that allows me to avoid burnout and promote brainstorming and creative thinking.  I'm using a 25/5 set of intervals (25 minutes on, 5 minutes off)

References:

* [Pomodoro Wiki](https://en.wikipedia.org/wiki/Pomodoro_Technique)
* [Original Pomodoro Site](https://francescocirillo.com/pages/pomodoro-technique)

## Documentation

I write documentation concurrently with my development, to help organize my thoughts and provide insight into the feature that I'm detailing while I'm working on it.  Sometimes during coding, I'll get into a groove that I don't want to interrupt so I'll set up a blank link and fill it in later.  I typically write even my thought process out because it might help answer questions like:

* "What was his original intent?"
* "Why did he do it this way?"
* "What else did he try to accomplish the problem?"

# Details

## Basic Idea

So, what I need to do is create a Spring Boot application which has a single endpoint.  This endpoint will contact the JIRA API, which will return a response in a certain format.  Then taking this data and collating it, it'll be formatted to return a certain set of information to the calling application.  It dawns on me that there was some mention of using a queuing service (like RabbitMQ) to output this data into so that a worker can then take over and operate on the data.  Have to review the specs to make sure that's the case - it could be that the calling service grabs this JSON data and sets up the queue item itself.

Having reviewed the docs, I was right to revisit it:

"the result should be put into into SQS in the following format"

So, this isn't a strict RESTful implmentation of the problem, but more of an RPC implmentation, which makes the API endpoint make sense - I was trying to think of how the endpoint would be a sort of resource to be used in a RESTful manner (with GET, POST, UPDATE, DELETE, etc.) but it makes more sense if it's a remote procedure call instead.

Response from the API should be something like:

`
{
    "result": "success|failure"
    "message": "Success! | [exception message]"
}
`

I went over the specifications to pull out specific inputs, outputs and config settings:
* Inputs
    * /api/issue/sum endpoint
        * query
            * query params being passed into the JIRA API to get the ticketing information expected
        * name
            * name param used to pass to the SQS queue to identify it
    * <Jira Base URL>/rest/api/2/search?q={search_query}
        * q
            * query params passed into sum endpoint for JIRA REST call
* Outputs
    * From JIRA API
        * JSON array of objects, example:

`
[{
    "issueKey": "TEST-1",
    "fields": {
        "storyPoints": 1
    }
},{
    "issueKey": "TEST-2",
    "fields": {
        "storyPoints": 2
    }
}]
`

    * To SQS
        * JSON object, example:

`
{
    "name": "<descriptive name, from 'name' param in sum endpoint>",
    "totalPoints": "<total of storyPoints received from the JIRA REST call>"
}
`

    * From Spring Boot app endpoint
        * as described above:

`
{
    "result": "success|failure"
    "message": "Success! | [exception message]"
}
`

## Potential future for this code

The concept is relatively straight-forward - only 2 inputs, but has two different sources of output (to the GET call and to RabbitMQ).  If I was designing this from the ground-up, I'd also include some sort of DB interaction in order to track things like history (for debugging and for future reference).  However, now that I think about it a little more, I bet the same thing could be accomplished by adding another part to the worker watching the queue that this app is exposing the total points information to.  That worker would include the capability to expose this information to a different microservice that, I imagine, would track these kind of logs in a unified manner.  But that's getting ahead of myself (and this exercise...for now).

I'd probably discuss this with teammates/project managers to determine if that's being handled and make it a suggestion for a future project/tech debt ticket.

Also, I'd probably implement some sort of security (like JWTs to track users/permissions and a login route to grant those JWTs to authenticated users), but that's specifically outside the scope of the exercise too.  I implemented a version of JWTs in Laravel in my other code example (the amazing_sample repo) which is developed in PHP/Laravel.

## My Current Challenges

So I have to overcome a few issues that may cause me to either run long or not finish it the way I want:
* I had to install Java on my home developer laptop - it's set up for PHP (via Vagrant).  I have Java installed now locally and I'm working to set up Spring Boot via Docker container, which leads me to ...
* I had to install Docker.  I'm used to using Vagrant for my virtualization, but this wasn't too bad.  Have it installed now locally and ready to use.
* Install Gradle/Maven - finished that too on my local machine
* Set up VS Code for Java/Gradle/Maven.  Finished
* Install RabbitMQ (or set up a Docker container with it)
* A lot of the work I've done involved working in already existing Spring Boot systems - I'm investigating how to spin up a new one and get this going
* As I mentioned, I'm strongest in PHP, so Java is just a matter of learning syntax (and getting used to Spring's annotations - coding via comment is still new to me and it's weird to get used to)
* I'm not familiar with Montebank for setting up mocks for API calls - I'd normally write out the mock myself which I'd inject via the constructor of the class using this info, but Montebank is probably a better solution that I'm looking forward to learning.

I have a feeling that I'm going to run out of time - hence why I'm going to extra mile of documenting all of this.  I know that I can demonstrate the qualities needed to accomplish the job as well as show off the beginnings of my solution.  I hope it's enough to impress.  If given a few days, I could finish it all out, but I'm purposely time-boxing myself for 5 hours (plus the local environment setup time that I mentioned above - didn't count that towards it).

## Tasking

1. [[Design]] layers as I expect them to look in Spring Boot app (SBA)
1. Set up base Spring Boot instance
1. Set up route
1. Set up validation of inputs into route
1. Write layer code
1. Set up the JIRA call
1. Write translator for response from JIRA call
1. Implement parser
1. Write testing

Normally, after designing the classes that will be used and coming up with a scaffold for each, I'd write a test for each risky component of these classes first to provide a baseline for Definition of Done, but I don't have the time for that here.  In my experience, documentation and testing are the first to suffer when faced with close deadlines.