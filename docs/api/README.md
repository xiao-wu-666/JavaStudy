# API Documentation

This section contains comprehensive documentation for all public APIs in the JavaStudy project.

## Overview

The JavaStudy project provides various APIs for learning and practicing Java concepts. All APIs follow REST principles and return JSON responses.

## Base URL

```
http://localhost:8080/api/v1
```

## Authentication

Most APIs require authentication using JWT tokens. Include the token in the Authorization header:

```http
Authorization: Bearer <your-jwt-token>
```

## Common Response Format

All API responses follow this standard format:

```json
{
  "success": true,
  "data": {
    // Response data here
  },
  "message": "Operation completed successfully",
  "timestamp": "2025-09-24T11:00:00Z",
  "version": "1.0.0"
}
```

### Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": "Additional error details if available"
  },
  "timestamp": "2025-09-24T11:00:00Z",
  "version": "1.0.0"
}
```

## API Endpoints

### Study Materials API

#### Get All Study Materials

```http
GET /study-materials
```

**Description**: Retrieves all available study materials.

**Parameters**:
- `category` (optional): Filter by category (string)
- `difficulty` (optional): Filter by difficulty level (easy, medium, hard)
- `page` (optional): Page number for pagination (default: 1)
- `size` (optional): Number of items per page (default: 10)

**Response**:
```json
{
  "success": true,
  "data": {
    "materials": [
      {
        "id": "mat_001",
        "title": "Java Basics",
        "category": "fundamentals",
        "difficulty": "easy",
        "description": "Introduction to Java programming",
        "createdAt": "2025-09-24T10:00:00Z",
        "updatedAt": "2025-09-24T10:00:00Z"
      }
    ],
    "pagination": {
      "currentPage": 1,
      "totalPages": 5,
      "totalItems": 50,
      "itemsPerPage": 10
    }
  }
}
```

**Example Usage**:
```java
// Using Java HTTP Client
HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("http://localhost:8080/api/v1/study-materials?category=fundamentals"))
    .header("Authorization", "Bearer " + jwtToken)
    .GET()
    .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
```

#### Get Study Material by ID

```http
GET /study-materials/{id}
```

**Description**: Retrieves a specific study material by its ID.

**Path Parameters**:
- `id` (required): The unique identifier of the study material

**Response**:
```json
{
  "success": true,
  "data": {
    "id": "mat_001",
    "title": "Java Basics",
    "category": "fundamentals",
    "difficulty": "easy",
    "description": "Introduction to Java programming",
    "content": "Detailed content here...",
    "exercises": [
      {
        "id": "ex_001",
        "title": "Hello World",
        "description": "Create your first Java program"
      }
    ],
    "createdAt": "2025-09-24T10:00:00Z",
    "updatedAt": "2025-09-24T10:00:00Z"
  }
}
```

#### Create Study Material

```http
POST /study-materials
```

**Description**: Creates a new study material.

**Request Body**:
```json
{
  "title": "Advanced Collections",
  "category": "data-structures",
  "difficulty": "hard",
  "description": "Deep dive into Java Collections Framework",
  "content": "Detailed content...",
  "tags": ["collections", "generics", "performance"]
}
```

**Response**:
```json
{
  "success": true,
  "data": {
    "id": "mat_002",
    "title": "Advanced Collections",
    "category": "data-structures",
    "difficulty": "hard",
    "description": "Deep dive into Java Collections Framework",
    "content": "Detailed content...",
    "tags": ["collections", "generics", "performance"],
    "createdAt": "2025-09-24T11:00:00Z",
    "updatedAt": "2025-09-24T11:00:00Z"
  }
}
```

### Progress Tracking API

#### Get User Progress

```http
GET /progress
```

**Description**: Retrieves the current user's learning progress.

**Response**:
```json
{
  "success": true,
  "data": {
    "userId": "user_123",
    "overallProgress": 65.5,
    "completedMaterials": 13,
    "totalMaterials": 20,
    "categories": [
      {
        "name": "fundamentals",
        "progress": 100.0,
        "completedItems": 5,
        "totalItems": 5
      },
      {
        "name": "oop",
        "progress": 75.0,
        "completedItems": 3,
        "totalItems": 4
      }
    ],
    "recentActivity": [
      {
        "materialId": "mat_001",
        "action": "completed",
        "timestamp": "2025-09-24T10:30:00Z"
      }
    ]
  }
}
```

## Rate Limiting

API requests are rate-limited to prevent abuse:

- **Authenticated users**: 1000 requests per hour
- **Anonymous users**: 100 requests per hour

Rate limit headers are included in all responses:

```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1695556800
```

## Error Codes

| Code | Description |
|------|-------------|
| `INVALID_REQUEST` | The request is malformed or missing required parameters |
| `UNAUTHORIZED` | Authentication required or invalid token |
| `FORBIDDEN` | Insufficient permissions for the requested operation |
| `NOT_FOUND` | The requested resource does not exist |
| `RATE_LIMIT_EXCEEDED` | Too many requests, rate limit exceeded |
| `INTERNAL_ERROR` | An unexpected server error occurred |

## SDK and Client Libraries

### Java SDK

```xml
<dependency>
    <groupId>com.javastudy</groupId>
    <artifactId>javastudy-sdk</artifactId>
    <version>1.0.0</version>
</dependency>
```

### Usage Example

```java
JavaStudyClient client = JavaStudyClient.builder()
    .baseUrl("http://localhost:8080/api/v1")
    .apiKey("your-api-key")
    .build();

// Get all study materials
List<StudyMaterial> materials = client.studyMaterials().getAll();

// Get specific material
StudyMaterial material = client.studyMaterials().getById("mat_001");

// Track progress
Progress progress = client.progress().getCurrent();
```

## Testing

All APIs can be tested using the provided Postman collection:

- [Download Postman Collection](./javastudy-api.postman_collection.json)
- [View API Documentation in Swagger](http://localhost:8080/swagger-ui.html)

## Changelog

### Version 1.0.0 (2025-09-24)
- Initial API release
- Study materials CRUD operations
- Progress tracking
- User authentication

---

For more information or support, please refer to the [main documentation](../README.md) or open an issue in the project repository.