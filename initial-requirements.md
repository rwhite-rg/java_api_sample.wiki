# Synopsis

This article is designed to inform the reader what the repo was initially designed to implement

# Summary

The API is designed to have a single API endpoint (api/issue/sum) which takes in 2 params:
* query
* name of sum task

The API will then take this information (specifically the query param) to send a GET request to a JIRA API, which will return a set of information, including story points.  This response will then be formatted and returned as a sum of all the story points returned, via JSON object.

# Details

Inputs:
* GET route
    * /api/issue/sum
* Params
    * query
        * search query involved
    * name
        * descriptive name that is given to the result set

Outputs:
* JSON object
    * format
        * name
            * descriptive name (from input)
            * totalPoints (totalled amounts from JIRA response)

