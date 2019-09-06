We can create different endpoints or paths with sockets by using io.of('/something'). This helps with organizing and improves separation of concerns. Once set up, clients can connect to the end point. These are called Namespaces.

In each namespace path we can also create different "rooms". Clients can then 'join' or 'leave' from rooms that are defined within the namespace.