# Summary

Mnemic is about tracing and profiling applications. The current version is focused on python but other any other language supporting asynchronous programming can be used.  

The service can be installed from docker and the client (meaning the application to be profiled) can access it using the host name the the port where it is installed and listening.

# High level view 

The following picture shows the components that are involved in mnemic: 

![Blank diagram (2)](https://user-images.githubusercontent.com/67707281/120377052-9bfb3700-c2ea-11eb-8043-5fcc18e55f89.png)

The backend consists of a service that runs as a docker container. It receives
messages from the application to profile and stores then in the database. It also exposes a UI client making the profiling data discoverable and visible by a browser session.




