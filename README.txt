RUN ORDER:

1. Start Eureka Server
2. Start Order Service on multiple ports:
   8082
   8083
   8084
3. Start User Service

Test:
http://localhost:8081/users

Refresh multiple times to see load balancing.
