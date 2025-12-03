# Security Guidelines

This document defines security practices for application code.

## Secrets Management

### Never Hardcode Secrets

- No API keys, passwords, or tokens in source code
- No secrets in configuration files committed to git
- No secrets in comments or documentation

```python
# Wrong
API_KEY = "sk-1234567890abcdef"
db_password = "admin123"

# Correct
API_KEY = os.environ["API_KEY"]
db_password = get_secret("db-password")  # From AWS Secrets Manager
```

### Where Secrets Should Live

| Environment | Storage |
|-------------|---------|
| Local dev | `.env` file (gitignored) |
| AWS Lambda | Environment variables or Secrets Manager |
| CI/CD | GitHub Actions secrets or AWS Parameter Store |

### Files That Must Be Gitignored

```
.env
.env.*
*.pem
*.key
credentials.json
secrets.json
```

## Input Validation

### Validate All External Input

External input includes:
- API request bodies and query parameters
- URL path parameters
- HTTP headers
- File uploads
- Data from external APIs
- Data from message queues

### Use Pydantic for Validation

```python
from pydantic import BaseModel, Field, EmailStr

class CreateUserRequest(BaseModel):
    email: EmailStr
    name: str = Field(min_length=1, max_length=100)
    age: int = Field(ge=0, le=150)
```

### Sanitize Before Use

- Strip whitespace from string inputs
- Normalize unicode when appropriate
- Reject unexpected fields (use `extra = "forbid"` in Pydantic)

## Injection Prevention

### Command Injection

Never pass user input directly to shell commands:

```python
# Wrong - command injection vulnerability
subprocess.run(f"convert {user_filename} output.png", shell=True)

# Correct - use argument list
subprocess.run(["convert", user_filename, "output.png"])
```

### SQL Injection

Always use parameterized queries (not applicable for DynamoDB, but relevant if SQL is ever used):

```python
# Wrong
cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")

# Correct
cursor.execute("SELECT * FROM users WHERE id = ?", (user_id,))
```

### NoSQL Injection (DynamoDB)

- Never construct Key or FilterExpression from raw user input
- Use ExpressionAttributeValues for all dynamic values

```python
# Wrong
response = table.query(
    KeyConditionExpression=f"pk = {user_input}"
)

# Correct
response = table.query(
    KeyConditionExpression="pk = :pk",
    ExpressionAttributeValues={":pk": user_input}
)
```

## Dangerous Functions

### Never Use With Untrusted Data

| Function | Risk |
|----------|------|
| `eval()` | Arbitrary code execution |
| `exec()` | Arbitrary code execution |
| `pickle.loads()` | Arbitrary code execution |
| `yaml.load()` | Use `yaml.safe_load()` instead |
| `subprocess.run(shell=True)` | Command injection |
| `os.system()` | Command injection |

### Safe Alternatives

```python
# Instead of eval for JSON
import json
data = json.loads(user_input)

# Instead of pickle for serialization
import json
data = json.loads(user_input)

# Instead of yaml.load
import yaml
data = yaml.safe_load(user_input)
```

## Authentication and Authorization

### JWT Handling

- Verify signature on every request
- Check expiration (`exp` claim)
- Validate issuer (`iss` claim) and audience (`aud` claim)
- Use asymmetric keys (RS256) in production

### Authorization Checks

- Check permissions at the start of every handler
- Never trust client-provided user IDs for authorization
- Use the authenticated user's ID from the token

```python
# Wrong - trusts client-provided user_id
def get_user_data(request):
    user_id = request.body["user_id"]
    return db.get_user(user_id)

# Correct - uses authenticated user
def get_user_data(request):
    user_id = request.auth.user_id  # From verified JWT
    return db.get_user(user_id)
```

## API Security

### Rate Limiting

- Implement rate limiting on all public endpoints
- Use API Gateway throttling settings
- Lower limits for authentication endpoints

### Error Responses

- Never expose stack traces to clients
- Never expose internal system details
- Use generic error messages for security failures

```python
# Wrong
return {"error": f"User {user_id} not found in table users-prod"}

# Correct
return {"error": "Not found"}
```

## AI Instructions

When generating code:

- Always use environment variables or Secrets Manager for credentials
- Always validate input using Pydantic models
- Never use `eval`, `exec`, `pickle.loads`, or `shell=True` with any data
- Use parameterized queries for all database operations
- Assume all external input is malicious
- When in doubt, reject the input rather than trying to sanitize it
