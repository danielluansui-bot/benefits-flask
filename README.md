# Linux Flask — Benefits claim check

A small Linux Flask project (Python) for this. Verifies a claimant when a benefit is first requested.

The claimant uploads an ID and selfie once, and the match is filed with the claim.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Getting started

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## A few caveats

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

## Going further

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

If the scores look strange, the SDK docs are the place to start.
