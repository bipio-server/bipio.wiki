Bips are ([AOP](http://en.wikipedia.org/wiki/Aspect-Oriented_Programming)) ephemeral endpoints which consume or emit messages to be transformed or relayed across many different services over a graph based pipeline called a (message) hub. They act as a thin layer between the outside world and channels enabled on an account, and orchestrate the interactions between different component services.

## Useful why? 

There are many reasons to use an ephemeral graph system, but here's a few highlights

- message delivery implementation, such as transform and fanout can be refactored trivially without changing anything on the client
- graph structures can be expanded indefinitely and model a wide range of complexity.
- vertices in the graphs have no other system concerns but the 'one thing they do well', given knowledge of immediately adjacent edges they have everything they need to scale horizontally and vertically.
- once a bip expires or is otherwised removed, replays are impossible.  On expiry, bips disappear forever. 
- temporal endpoints cannot be discovered or interrogated. for example : `/bip/http/abc123` may do abc, or 123, or xyz. Nothing about the endpoint is of semantic value.

