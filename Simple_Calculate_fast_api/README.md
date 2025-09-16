# FastAPI Calculator

This is a simple calculator API built with FastAPI. It supports addition, subtraction, multiplication, and division via POST requests.

## Endpoints
- `/add` (POST): Add two numbers
- `/subtract` (POST): Subtract two numbers
- `/multiply` (POST): Multiply two numbers
- `/divide` (POST): Divide two numbers (returns error if dividing by zero)

### Request Body Example
```
{
  "a": 10,
  "b": 5
}
```

### Response Example
```
{
  "result": 15
}
```

## Running the API
1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
2. Start the server:
   ```
   uvicorn main:app --reload
   ```
3. Open your browser at [http://localhost:8000/docs](http://localhost:8000/docs) for the interactive API docs.
