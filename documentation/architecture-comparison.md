# Activity 7 — Monolithic vs Microservices Architecture

## 1. Comparison

| Criteria | Monolithic architecture | Microservices architecture |
|---|---|---|
| Structure | One integrated application | Multiple independent services |
| Deployment | Application is deployed as one unit | Services can be deployed independently |
| Scaling | Usually scales the application as a whole | Selected services can be scaled |
| Fault isolation | A problem may affect a larger part of the application | Failures can be isolated with suitable design |
| Initial complexity | Easier to start and understand | More distributed-system concepts to manage |
| Technology choices | Usually one common technology stack | Services may use different technologies |

## 2. Recommendation

For an initial student project, a monolithic architecture is a practical starting point because it is generally easier to develop, test, and deploy. If the application grows and functions such as orders, payments, or delivery need separate deployment or scaling, those capabilities can later be separated into microservices.

## 3. Conclusion

Both architectures can support an Online Food Ordering System. The suitable choice depends on project size, team experience, operational requirements, and expected growth.
