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

TO BE CONTONDERED