System Design

1. One Server: One request, one round trip.
2. More users: Load Balancers, index and cache, replicas and shards, and object storage and CDN.
3. Error handling: message queue, idempotency, rate limiting, and timeouts, backoff, breaker, and monitoring.

The phone as client and server is the computer that answers. The code runs on the server. The phone sends an HTTPN Request over the internet to the server. The server keeps a list of requests it knows how to answer and the list is called it's API.
API is just the menu of things the API can do. 

GET asks for something and POST sends something new. The database stores the data on disk and finds the request fast. The servers save the incoming request as a row in the table and sends back a response with a status code. 
For measurement, Latency is how long one request takes from tap to answer, throughput is how many requests can the server handle each second. 
There are two ways to handle more requests by scaling up or scaling out.

Scaling Out means adding more machines. This requires a Load Balancer to share the requests and the servers have to be stateless so any server can answer anyone. 
Easiest way out is scaling up or vertical scaling. 

Scale Up: Bigger Machine
Scale Out: More Machines
Load Balancer: Shares the requests, it also sends a tiny request with health check
Sessions: A note in one server's memory
Stateless Servers: Sessions in a shared store
