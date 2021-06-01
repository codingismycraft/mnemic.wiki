# Summary

Mnemic is about tracing and profiling applications. The current version is focused on python but other any other language supporting asynchronous programming can be used.  

The service can be installed from docker and the client (meaning the application to be profiled) can access it using the host name the the port where it is installed and listening.

# High level view 

The following picture shows the components that are involved in mnemic: 

![Blank diagram (2)](https://user-images.githubusercontent.com/67707281/120377052-9bfb3700-c2ea-11eb-8043-5fcc18e55f89.png)

The backend consists of a service that runs as a docker container. It receives
messages from the application to profile and stores then in the database. It also exposes a UI client making the profiling data discoverable and visible by a browser session.


# Installing the mnemic Sevice

In this example we will install the mnemic service on a desktop that has docker installed.  Running the following commands:

```
docker run --name mnemic-db -e POSTGRES_PASSWORD=postgres123 -p 15432:5432 -d jpazarzis/mnemic-db
docker run  --name mnemic-back-end --add-host host.docker.internal:host-gateway -p 12013:12013/udp  -e POSTGRES_CONN_STR='postgresql://postgres:postgres123@172.17.0.1:15432/mnemic' -e BACK_END_PORT='12013'  -d jpazarzis/mnemic-backend
docker run --name mnemic-front-end -e POSTGRES_CONN_STR='postgresql://postgres:postgres123@172.17.0.1:15432/mnemic'  -e FRONT_END_PORT='12111' -p 12111:12111  -d jpazarzis/mnemic-front-end
```

will make mnemic available to the environment.  

The application to be profiled will be able to communitate with it using port `12013` while the browser front end will use port `12111`.

At this point if you access mnemic from the browser (using `localhost:12111`) the output will look as follows:

![empty-mnemic](https://user-images.githubusercontent.com/67707281/120381452-6eb18780-c2f0-11eb-9f0f-14705da0174a.png)

Since we stil do not have any `tracing runs` the screen is empty.

# Profiling an application

To start using the profiler create the following python application:


