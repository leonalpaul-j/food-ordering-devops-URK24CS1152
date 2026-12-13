# Activity 6 — API Gateway and Microservices Best Practices

## 1. Role of an API Gateway

An **API Gateway** is a common entry point between client applications and backend microservices. It receives client requests and routes them to the appropriate service.

### Main responsibilities

- **Request routing:** Directs requests to the correct microservice.
- **Authentication support:** Helps verify user identity before protected operations.
- **Rate limiting:** Restricts excessive requests within a defined period.
- **Request validation:** Checks incoming request data.
- **Response handling:** Can combine or standardize responses for clients.

### Food-ordering example

| Client request | Destination service |
|---|---|
| Sign in | User Service |
| Browse restaurants | Restaurant Service |
| View food items | Menu Service |
| Add items to cart | Cart Service |
| Place an order | Order Service |
| Pay for an order | Payment Service |
| Track a delivery | Delivery Service |

## 2. Five microservices best practices

1. **Single responsibility:** Each service should own one clear business capability.
2. **Loose coupling:** Services should communicate through defined interfaces rather than depending on one another's internal implementation.
3. **Independent deployment:** A service should be deployable without requiring every other service to be redeployed.
4. **Fault isolation:** Design services so that one service failure does not unnecessarily stop the entire application.
5. **Independent scaling:** Add capacity to the services experiencing higher demand instead of scaling every service equally.

## 3. Example

During busy lunch hours, the Order Service may receive more requests than other services. In a microservices architecture, the Order Service can be scaled independently to handle the additional workload.
