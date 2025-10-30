# API Design Specification

## Overview
This specification defines the REST API endpoints for the Document Management System.

**Base URL:** `https://api.example.com/v1`

**Version:** 1.0.0

**Last Updated:** October 29, 2025

## Authentication
All API requests require authentication using Bearer tokens.

```http
Authorization: Bearer <access_token>
```

## Endpoints

### 1. List Documents

Retrieve a paginated list of documents.

**Endpoint:** `GET /documents`

**Query Parameters:**
- `page` (integer, optional) - Page number (default: 1)
- `limit` (integer, optional) - Items per page (default: 20, max: 100)
- `category` (string, optional) - Filter by category
- `tags` (string, optional) - Comma-separated list of tags
- `search` (string, optional) - Full-text search query

**Response: 200 OK**
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "title": "Feature Request Template",
      "description": "Standard template for filing feature requests",
      "category": "Templates",
      "tags": ["template", "feature-request"],
      "created_at": "2025-10-29T12:00:00Z",
      "updated_at": "2025-10-29T12:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 45,
    "pages": 3
  }
}
```

### 2. Get Document

Retrieve a single document by ID.

**Endpoint:** `GET /documents/:id`

**Response: 200 OK**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Feature Request Template",
  "description": "Standard template for filing feature requests",
  "content": "# Feature Request Template\n\n...",
  "category": "Templates",
  "tags": ["template", "feature-request"],
  "created_at": "2025-10-29T12:00:00Z",
  "updated_at": "2025-10-29T12:00:00Z"
}
```

## SDK Examples

### JavaScript/Node.js
```javascript
const response = await fetch('https://api.example.com/v1/documents', {
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  }
});
const documents = await response.json();
```

## Changelog

### v1.0.0 (2025-10-29)
- Initial API release
- Document CRUD operations
- Search functionality
- Authentication and rate limiting
