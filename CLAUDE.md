# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an NFC/RFID code reader web application built as a single-page HTML application. The app allows users to capture codes from NFC chips, RFID devices, or manual input, with support for WebSocket connections to external readers.

## Architecture

**Single-file application**: The entire application is contained in `chip.html` with embedded CSS and JavaScript.

**Application structure**:
- HTML/CSS frontend with gradient purple theme
- Vanilla JavaScript for all functionality (no frameworks)
- State management through a global `state` object
- Three input methods: Web NFC API, WebSocket connection, manual input

**Key components**:
- **NFC Reader**: Uses Web NFC API (`NDEFReader`) to scan NFC tags directly from the browser (Chrome Android only)
- **WebSocket Client**: Connects to external reader services (default: `ws://localhost:8080`)
- **Code Management**: Stores codes with timestamp and source tracking
- **Statistics Dashboard**: Tracks total codes, unique codes, and session time

## Running the Application

Open `chip.html` directly in a web browser:
```bash
# Windows
start chip.html

# Or serve it via a local server
python -m http.server 8000
# Then visit http://localhost:8000/chip.html
```

**Browser requirements**:
- Web NFC API requires Chrome on Android with HTTPS or localhost
- WebSocket functionality works in all modern browsers
- Manual input works in all browsers

## WebSocket Integration

The application expects WebSocket messages in plain text format:
- Each message should contain a single code
- Messages are automatically trimmed and converted to uppercase
- The message 'q' (case-insensitive) is ignored

**Example WebSocket server** (not included in this repo):
```python
# External server should send codes like:
ws.send("ABC123")
```

## Data Format

Codes are stored as objects with:
- `code`: String (trimmed and uppercased)
- `timestamp`: Local datetime string (es-CO locale)
- `source`: "NFC", "WebSocket", or "Manual"

Downloaded files contain one code per line (codes only, no metadata).

## Key Functions

- `startNFCReading()`: Initializes Web NFC reader, listens for tags (chip.html:405)
- `connectWebSocket()`: Establishes WebSocket connection (chip.html:452)
- `addCode(code, source)`: Adds new code to state and updates UI (chip.html:495)
- `downloadCodes()`: Exports codes as text file (chip.html:565)
