### Services
- payment-service - ride cost calculation, external payment gateways
- auth-service - login, authentication, authorization from end-user / driver perspective
- proximity-service - pings from drivers, search for drivers in closest radius
- trip-service - ride allocation, estimate ride time

#### Database
- postgres for all services

### Communication
- REST - external APIs
- gRPC - inter-service communication

### Think About
- breakdown trip-service into more logical components