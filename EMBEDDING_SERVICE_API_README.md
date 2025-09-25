# Embedding Service API

This is a FastAPI-based service for generating text embeddings using the `moka-ai/m3e-base` model from Hugging Face Transformers.

## Setup

1. Ensure you have Python 3.8+ installed.

2. Clone or navigate to the project directory.

3. Create a virtual environment:
   ```bash
   python3 -m venv venv
   ```

4. Activate the virtual environment:
   ```bash
   source venv/bin/activate  # On macOS/Linux
   # or
   venv\Scripts\activate     # On Windows
   ```

5. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Running the Service

Create a `.env` file in the project root with:
```
PORT=13303
```

Start the server with:
```bash
python main.py
```

The service will run on the port specified in `.env` (default: 13303).

## API Endpoints

### GET /health
Returns the health status and model information.

**Response:**
```json
{
  "status": "OK",
  "model": "moka-ai/m3e-base"
}
```

### POST /embed
Generates an embedding for the provided text.

**Request Body:**
```json
{
  "text": "Your text here"
}
```

**Response:**
```json
{
  "embedding": [0.123, 0.456, ...]
}
```

**Error Response (400):**
```json
{
  "detail": "Text is required"
}
```

**Error Response (500):**
```json
{
  "detail": "Failed to generate embedding"
}
```

## Usage Example

Using curl:
```bash
curl -X POST "http://localhost:13303/embed" \
     -H "Content-Type: application/json" \
     -d '{"text": "Hello, world!"}'
```

Using Python with requests:
```python
import requests

response = requests.post("http://localhost:13303/embed", json={"text": "Hello, world!"})
print(response.json())
```

## Model Details

- **Model**: moka-ai/m3e-base
- **Max Length**: 512 tokens
- **Pooling**: Mean pooling
- **Normalization**: L2 normalization

The service loads the model on startup. Ensure you have sufficient RAM and disk space for the model (~400MB).
