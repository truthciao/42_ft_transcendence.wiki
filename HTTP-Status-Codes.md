<html><head></head><body>
Status Code | Name | Meaning | Common Example
-- | -- | -- | --
200 | OK | The request was successful. | GET /profiles/me returns the profile
201 | Created | A new resource was successfully created. | POST /workspaces creates a workspace
204 | No Content | The request was successful, but there is no response body. | DELETE /notifications/123
400 | Bad Request | The request is invalid or contains invalid data. | Invalid JSON or validation error
401 | Unauthorized | Authentication is missing or invalid. | Missing or invalid JWT
403 | Forbidden | The user is authenticated but does not have permission. | A MEMBER tries an ADMIN action
404 | Not Found | The requested resource does not exist. | GET /users/999999
405 | Method Not Allowed | The HTTP method is not supported for this endpoint. | Sending POST to a GET-only endpoint
409 | Conflict | The request conflicts with the current resource state. | Creating a username that already exists
422 | Unprocessable Content | The request format is valid, but the data cannot be processed. | Data violates a business rule
500 | Internal Server Error | An unexpected error occurred on the server. | Unhandled NestJS/Prisma error
502 | Bad Gateway | A gateway/proxy received an invalid response from an upstream server. | Nginx cannot get a valid response from API
503 | Service Unavailable | The server is temporarily unable to handle the request. | API or database is unavailable

</body></html>