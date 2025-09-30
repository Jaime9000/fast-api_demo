# FastAPI Items API

A simple REST API built with FastAPI for managing items. This API provides full CRUD (Create, Read, Update, Delete) operations for items.

## Features

- ✅ Create new items
- ✅ Get all items
- ✅ Get specific item by ID
- ✅ Update existing items
- ✅ Delete items
- ✅ Automatic API documentation
- ✅ Data validation with Pydantic
- ✅ Type hints for better IDE support

## Tech Stack

- **FastAPI** - Modern, fast web framework for building APIs
- **Pydantic** - Data validation using Python type annotations
- **Uvicorn** - ASGI server for running the application

## Project Structure

```
fast-api python/
├── rest_fast-api.py    # Main FastAPI application
└── README.md          # This file
```

## Installation

### Prerequisites

- Python 3.6+ (recommended: Python 3.8+)
- pip (Python package installer)

### Setup

1. **Install dependencies:**
   ```bash
   pip install fastapi uvicorn
   ```

2. **Run the application:**
   ```bash
   # Option 1: Using uvicorn directly
   uvicorn rest_fast-api:app --host 0.0.0.0 --port 8000 --reload
   
   # Option 2: Using Python
   python rest_fast-api.py
   ```

3. **Access the API:**
   - API Base URL: `http://localhost:8000`
   - Interactive API docs: `http://localhost:8000/docs`
   - Alternative docs: `http://localhost:8000/redoc`

## API Endpoints

### Base Information

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Welcome message |

### Items Management

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| `GET` | `/items` | Get all items | - | `List[Item]` |
| `GET` | `/items/{item_id}` | Get item by ID | - | `Item` |
| `POST` | `/items` | Create new item | `Item` | `Item` (201) |
| `PUT` | `/items/{item_id}` | Update item | `Item` | `Item` |
| `DELETE` | `/items/{item_id}` | Delete item | - | `204 No Content` |

## Data Models

### Item Model

```python
class Item(BaseModel):
    id: Optional[int] = None          # Auto-generated ID
    name: str                         # Required: Item name
    description: Optional[str] = None  # Optional: Item description
```

## API Usage Examples

### 1. Get Welcome Message
```bash
curl http://localhost:8000/
```
**Response:**
```json
{
  "message": "Welcome to the Items API"
}
```

### 2. Get All Items
```bash
curl http://localhost:8000/items
```
**Response:**
```json
[
  {
    "id": 1,
    "name": "Laptop",
    "description": "Gaming laptop"
  },
  {
    "id": 2,
    "name": "Mouse",
    "description": "Wireless mouse"
  }
]
```

### 3. Create New Item
```bash
curl -X POST "http://localhost:8000/items" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Keyboard",
       "description": "Mechanical keyboard"
     }'
```
**Response:**
```json
{
  "id": 3,
  "name": "Keyboard",
  "description": "Mechanical keyboard"
}
```

### 4. Get Specific Item
```bash
curl http://localhost:8000/items/1
```
**Response:**
```json
{
  "id": 1,
  "name": "Laptop",
  "description": "Gaming laptop"
}
```

### 5. Update Item
```bash
curl -X PUT "http://localhost:8000/items/1" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Gaming Laptop",
       "description": "High-performance gaming laptop"
     }'
```
**Response:**
```json
{
  "id": 1,
  "name": "Gaming Laptop",
  "description": "High-performance gaming laptop"
}
```

### 6. Delete Item
```bash
curl -X DELETE http://localhost:8000/items/1
```
**Response:** `204 No Content`

## Error Handling

The API returns appropriate HTTP status codes and error messages:

- **200 OK** - Successful GET, PUT requests
- **201 Created** - Successful POST requests
- **204 No Content** - Successful DELETE requests
- **404 Not Found** - Item not found
- **422 Unprocessable Entity** - Validation errors

### Example Error Response
```json
{
  "detail": "Item not found"
}
```

## Interactive Documentation

FastAPI automatically generates interactive API documentation:

- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

These interfaces allow you to:
- Test all endpoints directly from the browser
- View request/response schemas
- See example requests and responses
- Validate your API calls

## Development

### Running in Development Mode

```bash
# With auto-reload on file changes
uvicorn rest_fast-api:app --host 0.0.0.0 --port 8000 --reload
```

### Code Structure

The application uses:
- **In-memory storage** - Items are stored in a Python list (data is lost on restart)
- **Auto-incrementing IDs** - Each new item gets a unique ID
- **Pydantic validation** - Automatic request/response validation
- **Type hints** - Full type safety and IDE support

## Production Considerations

For production deployment, consider:

1. **Database Integration** - Replace in-memory storage with a database
2. **Authentication** - Add user authentication and authorization
3. **Rate Limiting** - Implement rate limiting for API endpoints
4. **Logging** - Add comprehensive logging
5. **Environment Variables** - Use environment variables for configuration
6. **Docker** - Containerize the application
7. **HTTPS** - Use HTTPS in production

## License

This project is open source and available under the [MIT License](LICENSE).

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## Support

For questions or issues, please open an issue in the repository or contact the development team.
