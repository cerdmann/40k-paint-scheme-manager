# API Design Best Practices

## RESTful Resource Design

This API implements REST Maturity Level 2, making full use of HTTP verbs and status codes to enable resource-oriented APIs. While we support hypermedia controls (HATEOAS) for specific features like pagination, full REST Level 3 is optional.

### REST Implementation Level

- Uses HTTP methods correctly (GET, POST, PUT, PATCH, DELETE)
- Utilizes HTTP status codes appropriately
- Focuses on resources, not actions
- Maintains stateless interactions
- Supports caching through standard HTTP headers
- Provides hypermedia controls for pagination (optional)

## Endpoint Structure

### Basic CRUD Operations

```http
GET /resources          # List resources
POST /resources         # Create resource
GET /resources/{id}     # Get single resource
PUT /resources/{id}     # Update resource
PATCH /resources/{id}   # Partial update
DELETE /resources/{id}  # Delete resource
```

### Relationships and Nested Resources

```http
GET /resources/{id}/related         # List related items
POST /resources/{id}/related        # Add related item
DELETE /resources/{id}/related/{rel_id} # Remove relationship
```

### Specialized Operations

```http
GET /resources/search        # Search resources
POST /resources/bulk         # Bulk operations
GET /resources/statistics    # Resource statistics
```

## Resource Naming Conventions

1. **Use Domain-Specific Resource Names**

   - Use names that reflect business domain
   - Examples: `/sales-orders`, `/shipping-addresses`, `/product-variants`
   - Avoid generic terms like "items" or "objects"

2. **Collection vs Single Resource**

   - Collection: `/products` (always plural)
   - Single Resource: `/products/{id}`
   - Sub-resources: `/products/{id}/variants`
   - Sub-resource Item: `/products/{id}/variants/{variant_id}`

3. **URL Formatting Rules**
   - Use kebab-case for path segments: `/product-categories`, `/user-profiles`
   - Always use plural for collections: `/users`, `/orders`, `/products`
   - Keep URLs verb-free
   - No trailing slashes
   - No empty path segments
   - Follow normalized paths

## Request/Response Standards

### Response Format

```json
{
  "data": {
    "id": "123",
    "type": "product",
    "attributes": {
      "name": "Example Product",
      "price": 19.99,
      "status": "active"
    },
    "relationships": {
      "category": { "id": "456", "type": "category" }
    }
  },
  "meta": {
    "totalCount": 100,
    "pageSize": 20
  },
  "links": {
    "self": "/api/v1/products/123",
    "next": "/api/v1/products?cursor=xyz789"
  }
}
```

Notes:

- Use sparse fieldsets with `fields` parameter to reduce response size
- Include related resources with `include` parameter
- Pagination uses cursor-based approach for better performance
- Links follow HATEOAS principles for discoverability

### HTTP Status Codes

This API uses a focused set of HTTP status codes to ensure clear communication of request outcomes. We use only the most common and well-understood status codes:

Success Codes:
200 OK - Standard response for successful GET/PUT/PATCH
201 Created - Resource successfully created via POST
202 Accepted - Request accepted for async processing
204 No Content - Successful DELETE or update without response body
207 Multi-Status - Batch operations with mixed results

Client Error Codes:
400 Bad Request - Malformed request or validation error
401 Unauthorized - Missing or invalid authentication
403 Forbidden - Valid auth but insufficient permissions
404 Not Found - Resource does not exist
405 Method Not Allowed - HTTP method not supported for this resource
406 Not Acceptable - Requested media type not available
409 Conflict - Resource conflict or concurrent modification
412 Precondition Failed - Precondition check failed (e.g., If-Match)
415 Unsupported Media Type - Request content type not supported
422 Unprocessable Content - Semantic validation errors
429 Too Many Requests - Rate limit exceeded

Server Error Codes:
500 Internal Server Error - Unexpected server error
503 Service Unavailable - Temporary server unavailability

Example Usage:
GET /collections
200: Successfully retrieved collection list
400: Invalid query parameters
401: Missing authentication

POST /collections
201: Collection created
400: Invalid request body
409: Collection already exists

GET /collections/{id}
200: Collection retrieved
404: Collection not found

PUT /collections/{id}
200: Collection updated
412: Precondition failed (ETag mismatch)

DELETE /collections/{id}
204: Collection deleted
409: Cannot delete (has dependencies)

### Error Response Format

All error responses use RFC 9457 Problem Details format with media type `application/problem+json`:

```json
{
  "type": "https://api.40k-army-tracker.com/problems/validation-error",
  "title": "Validation Error",
  "status": 400,
  "detail": "One or more fields failed validation",
  "instance": "/collections/123/items",
  "invalidParams": [
    {
      "name": "email",
      "reason": "Must be a valid email address"
    },
    {
      "name": "price",
      "reason": "Must be greater than 0"
    }
  ]
}
```

Note: Error responses:

- MUST use standard Problem Details format
- MUST include type, title, and status
- MUST use absolute URIs for type field
- SHOULD include detail for specific error information
- MAY include additional fields for more context
- MUST NOT expose sensitive internal details

## Query Parameters

### Common Parameters

```http
# Search/Filter
q=wireless+headphones            # Default search parameter
category_id=electronics         # Field-specific filter
status=active                  # Field-specific filter

# Sorting
sort=created_at               # Sort by single field
sort=-price                  # Descending sort
sort=name,+price             # Multiple sort fields

# Field Selection
fields=id,name,email         # Select specific fields
fields=order{id,status,items} # Nested field selection
```

**Include Related Resources**
embed=category,variants # Embed related resources

**Pagination (Cursor-based)**
cursor=xyz789 # Opaque cursor for next page
limit=20 # Maximum items per page

### HTTP Headers

```http
# Standard Headers
Content-Type: application/json              # Media type of request/response body
Accept: application/json                    # Acceptable response media types
Content-Location: /resources/123           # Actual location of the resource
Location: /resources/123                   # Resource location after creation
ETag: "33a64df551425fcc55e4d42a148795d9f25f89d4"  # Resource version identifier

# Conditional Requests
If-Match: "33a64df551425fcc55e4d42a148795d9f25f89d4"      # Optimistic locking
If-None-Match: "33a64df551425fcc55e4d42a148795d9f25f89d4"  # Cache validation

# Cache Control
Cache-Control: private, must-revalidate, max-age=300  # Private caching
Vary: Accept, Authorization                          # Cache variation factors

# Compression
Accept-Encoding: gzip                               # Supported compressions
Content-Encoding: gzip                              # Applied compression

# Processing Preferences
Prefer: return=minimal                              # Response preferences
Prefer: respond-async                               # Async processing request

# Idempotency
Idempotency-Key: 123e4567-e89b-12d3-a456-426614174000  # Operation identifier
```

Header Guidelines:

- Use standard headers wherever possible
- Use kebab-case with uppercase separate words for custom headers
- Properly use Content-\* headers according to standards
- Prefer Location header over Content-Location
- Support ETag for cache validation and concurrency
- Include Vary header for proper cache handling
- Support compression through standard headers
- Use Prefer header for processing directives
- Support Idempotency-Key for safe retries

### Field Selection

```http
# Basic Field Selection
GET /api/v1/users?fields=id,name,email

# Nested Field Selection
GET /api/v1/orders?fields=id,total,customer{name,email}

# Include Related Resources
GET /api/v1/products?include=category,variants,reviews
```

## Data Validation

### Common Validation Rules

```json
{
  "types": {
    "uuid": {
      "type": "string",
      "format": "uuid",
      "example": "123e4567-e89b-12d3-a456-426614174000"
    },
    "email": {
      "type": "string",
      "format": "email",
      "example": "user@example.com"
    },
    "dateTime": {
      "type": "string",
      "format": "date-time",
      "example": "2025-10-27T12:00:00Z"
    },
    "money": {
      "type": "object",
      "properties": {
        "amount": { "type": "number", "minimum": 0 },
        "currency": { "type": "string", "pattern": "^[A-Z]{3}$" }
      }
    }
  },
  "relationships": {
    "type": "object",
    "properties": {
      "id": { "type": "string", "format": "uuid" },
      "type": { "type": "string" }
    }
  }
}
```

## Performance Best Practices

### Caching and Concurrency

```http
# Resource version tracking
ETag: "33a64df551425fcc55e4d42a148795d9f25f89d4"

# Conditional GET for caching
GET /armies/123
If-None-Match: "33a64df551425fcc55e4d42a148795d9f25f89d4"
HTTP/1.1 304 Not Modified

# Optimistic locking for updates
PATCH /armies/123
If-Match: "33a64df551425fcc55e4d42a148795d9f25f89d4"

# Cache settings
Cache-Control: private, max-age=3600
Vary: Accept, Authorization
```

### Operation Safety

```http
# Idempotency for mutating operations
POST /collections
Idempotency-Key: 123e4567-e89b-12d3-a456-426614174000

# Rate limiting
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 98
X-RateLimit-Reset: 1635789600
```

Notes:

- Use ETags for caching and concurrency control
- Include idempotency keys for all mutating operations
- Apply rate limiting to prevent abuse
- Set appropriate cache headers based on resource type

## API Evolution

### API Evolution Principles

- Prefer API evolution over versioning whenever possible
- Make compatible extensions rather than breaking changes
- Use hypermedia controls (HATEOAS) to decouple clients from specific endpoints
- Maintain backward compatibility by default

### Compatible Changes (No Version Change Required)

- Adding new API resources
- Adding new optional request parameters
- Adding new properties to responses
- Changing property order in responses
- Adding new enum values
- Adding new operations

### Content Type Strategy

````http
# Standard Request
Accept: application/json

# Response
Content-Type: application/json
Vary: Accept

# Note: Media type versioning through vendor-specific types should only be
# introduced if absolutely necessary for incompatible changes that cannot
# be handled through API evolution

### Content Type and Evolution Guidelines

- Use standard application/json media type
- Avoid versioning when possible
- Prefer API evolution over versioning
- Make compatible extensions when changing the API
- DO NOT use URL versioning (no /v1/, /v2/, etc.)
- Only introduce media type versioning if absolutely necessary for incompatible changes
- Document breaking vs. non-breaking changes
- Use hypermedia controls to make clients more resilient
- Ensure clients are prepared for compatible API extensions
- Follow clear deprecation and sunset processes when needed

### Standard Data Formats

Following Zalando's guidelines, we strictly adhere to standard data formats:

```yaml
# Date & Time (RFC 3339)
date:     "2025-10-27"                     # Full date
time:     "17:32:28Z"                      # UTC time
datetime: "2025-10-27T17:32:28.123Z"       # UTC timestamp
duration: "P1DT3H4M"                       # ISO 8601 duration
period:   "2025-10-27T17:32:28Z/PT2H"     # ISO 8601 time interval

# Standard Codes
country:  "US"        # ISO 3166-1 alpha-2 country code
language: "en"        # ISO 639-1 language code
currency: "EUR"       # ISO 4217 currency code
````

### Money Format

```json
{
  "amount": 99.95,    # Decimal number
  "currency": "EUR"   # ISO 4217 code
}
```

### Standard Types

```yaml
uuid: "123e4567-e89b-12d3-a456-426614174000" # RFC 4122
email: "<user@example.com>" # RFC 5322
hostname: "api.example.com" # RFC 1034
ipv4: "192.0.2.1" # RFC 2673
ipv6: "2001:db8::1" # RFC 4291
uri: "<https://api.example.com/resources/123>" # RFC 3986
```

Format Requirements:

- MUST use RFC 3339 for all date and time fields
- MUST use standard ISO codes for country, language, currency
- MUST use standard money object format
- MUST use proper formats for standard types (UUID, email, etc.)
- MUST use UTC for all timestamps
- SHOULD use semantic property names (e.g., created_at for timestamps)

## Bulk Operations

### Batch Updates

```http
POST /api/v1/items/batch
Content-Type: application/json

{
  "operations": [
    {
      "op": "update",
      "id": "I001",
      "data": {"status": "complete"}
    },
    {
      "op": "update",
      "id": "I002",
      "data": {"status": "complete"}
    }
  ]
}
```

## Event Handling

### Event Format

```json
{
  "metadata": {
    "occurred_at": "2025-10-27T12:00:00.123Z",
    "flow_id": "GKY5DPJHPA3WKCGNB3XA",
    "eid": "87c1d98f-9443-4b3a-b8b4-c01e4bda8945",
    "partition_key": "item-123"
  },
  "event_type": "item.updated",
  "event_version": "1.0",
  "data": {
    "item_id": "I001",
    "changes": {
      "status": {
        "from": "in_progress",
        "to": "complete"
      }
    }
  }
}
```

### Event Types

- Resource Created: `{resource}.created`
- Resource Updated: `{resource}.updated`
- Resource Deleted: `{resource}.deleted`
- Status Changed: `{resource}.status.changed`
- Relationship Modified: `{resource}.relationship.modified`

## Security Best Practices

### Authentication

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### Request Signing

```http
Date: Sun, 05 Jan 2025 21:31:40 GMT
Digest: SHA-256=X48E9qOokqqrvdts8nOJRJN3OWDUoyWxBf7kbu9DBPE=
Signature: keyId="rsa-key-1",algorithm="rsa-sha256",
  headers="(request-target) host date digest",
  signature="Base64(RSA-SHA256(signing string))"
```

### OpenAPI Specification

```yaml
openapi: 3.1.0
info:
  title: Generic API Service
  version: 2.0.0
paths:
  /items:
    get:
      summary: List items
      parameters:
        - name: category
          in: query
          schema:
            type: string
      responses:
        "200":
          description: Successful response
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ItemList"
```

### API Blueprint Example

```apib
# Item [/api/v1/items/{id}]

## Retrieve an Item [GET]

+ Parameters
    + id: `I001` (string, required) - The item identifier

+ Response 200 (application/json)
    + Attributes
        + id: I001 (string)
        + name: Example Item (string)
        + category: Electronics (string)
```

## Implementation Guidelines

1. **Consistency**

   - Use consistent naming patterns
   - Maintain consistent response structures
   - Apply consistent error handling

2. **Validation**

   - Validate all input data
   - Verify relationship integrity
   - Check business rules

3. **Performance**

   - Implement caching where appropriate
   - Use pagination for large collections
   - Optimize query parameters

4. **Security**

   - Validate authentication tokens
   - Check authorization for each request
   - Sanitize all input data

5. **Monitoring**
   - Log all API operations
   - Track rate limit usage
   - Monitor response times
