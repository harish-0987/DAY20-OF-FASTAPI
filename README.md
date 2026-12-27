# DAY20-OF-FASTAPI

## Why Use FastAPI Compared to Flask?

Both **FastAPI** and **Flask** are popular Python web frameworks, but FastAPI is designed specifically for building modern, high-performance APIs with less boilerplate.

### Key Differences

| Feature | FastAPI | Flask |
| --- | --- | --- |
| **Server Interface** | **ASGI** (async-native, supports WebSockets & high concurrency) | **WSGI** (sync-first; async requires extra setup) |
| **Performance** | Very fast (built on Starlette & Pydantic) | Slower for I/O-heavy concurrent APIs |
| **Data Validation** | Built-in via **Pydantic** & Python type hints | Manual or requires extensions (e.g., Marshmallow) |
| **API Documentation** | Automatic **Swagger UI** (`/docs`) & **ReDoc** (`/redoc`) | Requires third-party extensions |
| **Type Safety** | Native Python type hints with IDE autocomplete | Optional; minimal built-in type checking |

### Why Choose FastAPI Over Flask?

1. **Built-in Request & Response Validation**: FastAPI automatically validates JSON payloads, query parameters, and path parameters using Pydantic models—returning clear `422` errors without extra code.
2. **Automatic Interactive Docs**: Every endpoint you write is immediately testable in the browser at `/docs` and `/redoc`.
3. **Native `async`/`await` Support**: Ideal for microservices, database/API calls, AI/LLM endpoints, and WebSockets that handle many concurrent requests.
4. **Faster Development**: Less boilerplate code and better editor autocomplete catch bugs before runtime.

### When Flask Might Still Be Used

- Simple server-rendered HTML websites using Jinja2 templates.
- Legacy projects or teams already heavily invested in Flask's extension ecosystem.
