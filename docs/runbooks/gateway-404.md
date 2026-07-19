# Gateway 404

## Symptom

A frontend call reaches the API Gateway but returns `404 Not Found`.

## Common Causes

| Cause | Explanation |
|---|---|
| Wrong frontend API path | The frontend path does not match any gateway `Path=` predicate |
| Missing gateway route | The backend service exists but no gateway route has been configured |
| Obsolete route usage | The frontend still calls a route for a service scheduled for removal |
| Route prefix mismatch | The frontend uses a direct service endpoint instead of the gateway route prefix |

## Checks

1. Confirm the frontend is calling the gateway base URL, usually `VITE_GATEWAY_BASE` or `VITE_API_BASE`.
2. Compare the request path with the active route matrix in [Gateway Routing](../architecture/gateway-routing.md).
3. Check `Java/api-gateway/src/main/resources/application.yml` for the route predicate.
4. If the route uses `lb://`, confirm the target service is registered in Eureka.
5. If the route is obsolete, update the frontend/backend integration to use the active replacement.

## Fix Pattern

| Finding | Fix |
|---|---|
| Path typo | Correct the frontend API path |
| Missing route | Add a route to API Gateway and document it |
| Service not registered | Start/fix the target service and verify Eureka name |
| Obsolete route | Remove usage and migrate to the active service/API |
