# API Documentation Template

Use this template when documenting new APIs in the JavaStudy project.

## API Name: [Your API Name]

### Overview

Brief description of what this API does and its purpose within the JavaStudy system.

### Base URL

```
http://localhost:8080/api/v1/[your-endpoint]
```

### Authentication

Describe authentication requirements:
- [ ] No authentication required
- [ ] API key required
- [ ] JWT token required
- [ ] OAuth2 required

### Endpoints

#### [HTTP Method] [Endpoint Path]

**Description**: What this endpoint does.

**Parameters**:
- `param1` (type, required/optional): Description
- `param2` (type, required/optional): Description

**Request Body** (if applicable):
```json
{
  "field1": "value",
  "field2": 123
}
```

**Response**:
```json
{
  "success": true,
  "data": {
    // Response data structure
  },
  "message": "Success message"
}
```

**Error Responses**:
- `400 Bad Request`: When request is invalid
- `401 Unauthorized`: When authentication fails
- `404 Not Found`: When resource doesn't exist
- `500 Internal Server Error`: When server error occurs

**Example Usage**:

```java
// Java example
HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("http://localhost:8080/api/v1/your-endpoint"))
    .header("Authorization", "Bearer " + token)
    .GET()
    .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
```

```bash
# cURL example
curl -X GET "http://localhost:8080/api/v1/your-endpoint" \
  -H "Authorization: Bearer your-token" \
  -H "Content-Type: application/json"
```

### Rate Limiting

- Limit: X requests per hour
- Headers returned:
  - `X-RateLimit-Limit`: Maximum requests allowed
  - `X-RateLimit-Remaining`: Requests remaining
  - `X-RateLimit-Reset`: Time when limit resets

### SDK Support

```java
// Example using JavaStudy SDK
JavaStudyClient client = JavaStudyClient.builder()
    .baseUrl("http://localhost:8080/api/v1")
    .apiKey("your-api-key")
    .build();

// Use the API
YourResponse response = client.yourApi().method(parameters);
```

### Testing

- Unit tests: `src/test/java/com/javastudy/api/YourApiTest.java`
- Integration tests: `src/test/java/com/javastudy/integration/YourApiIntegrationTest.java`
- Postman collection: `docs/postman/your-api.postman_collection.json`

### Changelog

#### Version 1.0.0 (YYYY-MM-DD)
- Initial release
- Added endpoints: [list endpoints]

---

**Last Updated**: [Date]  
**API Version**: [Version]