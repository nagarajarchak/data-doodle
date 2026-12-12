### Services
- payment-service - ride cost calculation, external payment gateways
- auth-service - login, authentication, authorization from end-user / driver perspective
- trip-service - ride allocation, proximity detection, estimate ride time

####
- postgres for all services

### Communication
- REST - external APIs
- gRPC - inter-service communication

### Think About
- breakdown trip-service into more logical components