# Setup Instructions

## Quick Start

1. **Create virtual environment:**
   ```bash
   python -m venv .venv
   ```

2. **Activate virtual environment:**
   - **Windows (PowerShell):**
     ```bash
     .\.venv\Scripts\Activate.ps1
     ```
   - **Windows (cmd):**
     ```bash
     .venv\Scripts\activate.bat
     ```
   - **macOS/Linux:**
     ```bash
     source .venv/bin/activate
     ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the server:**
   ```bash
   uvicorn server:app --host 127.0.0.1 --port 8000 --reload
   ```

5. **Open in browser:**
   Navigate to `http://127.0.0.1:8000`

## How It Works

- **Server:** FastAPI with WebSocket endpoint at `/ws`
- **Client:** HTML page with vanilla JavaScript WebSocket client
- **Communication:** Real-time bi-directional messaging over WebSocket

## Features

- Connect to WebSocket server on page load
- Send messages from client to server
- Receive echo responses from server
- View all messages in a live log
