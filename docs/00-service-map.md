### Services
- payment-service - handles everything related to payment for a ride / refund / extenal integrations
- rate-service - estimates fares for rides based on distance, type of vehicle
- auth-service - login, authentication, authorization from end-user / driver perspective
- proximity-service - pings from drivers, search for drivers in closest radius
- trip-service - ride allocation, estimate ride time

### Database
- postgres for all services

### Communication
- REST - external APIs
- gRPC - inter-service communication

### Events

| Event | Producer | Consumer | Key | Topic |
| --- | --- | --- | --- | --- |
| RideRequested | trip-service | rate-service  | `trip_id` | `trip` |
| RideProgress | trip-service |  |  | `trip` |
| DriverLocation             | proximity-service             | trip-service | `driver_id` | `proximity`       |

