# # web-app | Tasks (Flask)

This is a Python/Flask backend for a digital diary application.

## Installation and Run

### Option 1: Batch script (Windows)
```bash
start_server.bat
```

### Option 2: Manual
1. Install dependencies:
```bash
pip install -r requirements.txt
```
2. Run the server:
```bash
python app.py
```

## Access
- The server runs at: http://localhost:5000
- The web interface is served automatically from the root path

## API Endpoints

### Diary Entries
- `GET /api/entries` - List all entries
- `POST /api/entries` - Save all entries
- `GET /api/entries/<id>` - Retrieve a specific entry
- `PUT /api/entries/<id>` - Update a specific entry
- `DELETE /api/entries/<id>` - Delete a specific entry

### Search and Statistics
- `GET /api/search?q=<term>` - Search entries
- `GET /api/stats` - Fetch diary statistics
- `GET /api/health` - Check server status

## Data Structure

Entries are stored in the `diary-data.json` file with the following structure:

```json
[
  {
    "id": "unique_identifier",
    "date": "2025-07-12",
    "title": "Entry title",
    "content": "Entry content..."
  }
]
```

## Features

- ✅ CORS enabled for development
- ✅ Static files served (HTML, CSS, JS)
- ✅ Complete RESTful API
- ✅ Persistence using a JSON file
- ✅ Text search
- ✅ Automatic statistics
- ✅ Error handling
- ✅ Data validation
