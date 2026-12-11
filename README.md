# Badge face login, Linux Flask version

Opens coworking doors and desks with a face instead of a badge. I put this together in Python for Linux Flask.

Members enrol once. The door reader sends a capture and gets back a member id or nothing.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

Feel free to copy any of this into your own project.
