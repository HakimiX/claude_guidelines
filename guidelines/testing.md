# Testing Guidelines

This document defines testing practices for this project.

## Core Principles

- All new functionality must have tests
- Tests should be fast and deterministic
- Tests should be independent of each other
- Mock external dependencies (AWS, HTTP calls)

## Test Framework

Use pytest for all Python testing.

```bash
# Run all tests
uv run pytest

# Run specific test file
uv run pytest tests/test_listings.py

# Run with coverage
uv run pytest --cov=src
```

## Test Types

### Unit Tests

Test individual functions and classes in isolation.

```python
def test_calculate_expiration_returns_24_hours_from_now():
    now = datetime(2024, 1, 1, 12, 0, 0)
    result = calculate_expiration(created_at=now)
    assert result == datetime(2024, 1, 2, 12, 0, 0)
```

Characteristics:
- No external dependencies
- No database calls
- No network calls
- Fast (< 100ms per test)

### Integration Tests

Test interactions between components, including database access.

```python
@pytest.fixture
def dynamodb_table(moto_dynamodb):
    # Setup table using moto
    ...

def test_create_listing_stores_in_dynamodb(dynamodb_table):
    service = ListingService(table=dynamodb_table)
    listing = service.create(title="Test", user_id="user-1")

    stored = dynamodb_table.get_item(Key={"pk": listing.id})
    assert stored["Item"]["title"] == "Test"
```

### API Tests

Test the Lambda handler with mocked events.

```python
def test_get_listing_returns_404_when_not_found(lambda_context):
    event = make_api_event("GET", "/listings/nonexistent")
    response = handler(event, lambda_context)

    assert response["statusCode"] == 404
```

## Mocking AWS Services

Use moto for mocking AWS services in tests.

```python
import pytest
from moto import mock_aws

@pytest.fixture
def aws_credentials():
    os.environ["AWS_ACCESS_KEY_ID"] = "testing"
    os.environ["AWS_SECRET_ACCESS_KEY"] = "testing"
    os.environ["AWS_DEFAULT_REGION"] = "us-east-1"

@pytest.fixture
def dynamodb_table(aws_credentials):
    with mock_aws():
        client = boto3.client("dynamodb")
        client.create_table(
            TableName="test-table",
            KeySchema=[{"AttributeName": "pk", "KeyType": "HASH"}],
            AttributeDefinitions=[{"AttributeName": "pk", "AttributeType": "S"}],
            BillingMode="PAY_PER_REQUEST",
        )
        yield boto3.resource("dynamodb").Table("test-table")
```

## What to Test

### Must Test

- Business logic and calculations
- Input validation and error handling
- API endpoint responses (status codes, response format)
- Edge cases (empty inputs, boundary values)
- Error paths (what happens when things fail)

### Do Not Test

- Third-party library internals
- AWS service behavior (assume boto3 works)
- Simple getters/setters with no logic
- Private helper functions (test through public interface)

## Test Quality Rules

### Tests Must Be Deterministic

- No reliance on current time (inject time dependencies)
- No reliance on random values (use seeds or inject values)
- No reliance on external services

```python
# Wrong - depends on current time
def test_is_expired():
    listing = Listing(expires_at=datetime.now() - timedelta(hours=1))
    assert listing.is_expired()

# Correct - inject time
def test_is_expired():
    now = datetime(2024, 1, 1, 12, 0, 0)
    listing = Listing(expires_at=datetime(2024, 1, 1, 11, 0, 0))
    assert listing.is_expired(now=now)
```

### Tests Must Be Independent

- Each test should set up its own data
- No shared mutable state between tests
- Tests should pass when run in any order

### Tests Must Be Fast

- Unit tests: < 100ms each
- Integration tests: < 1s each
- Full test suite: < 60s

## Coverage Requirements

- Aim for 80% code coverage on business logic
- 100% coverage is not required
- Do not write tests solely to increase coverage numbers
- Focus on testing behavior, not implementation

## AI Instructions

When generating code:

- Write tests for all new functions and endpoints
- Do not modify existing tests unless the tested behavior changed
- Use pytest, not unittest
- Mock all AWS services using moto
- Keep tests focused on one behavior each
- Use descriptive test names that explain what is being tested
