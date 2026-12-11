# Node liveness: Shift start check

Here is a Node liveness project in JavaScript that handles this case. Makes sure the right worker starts a shift on a shared device.

Worker captures at the tablet, match runs against the roster photo, and the shift starts.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Getting it running

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Things to know

There is no auth on this endpoint. Put it behind something before you expose it.

I tested this on a couple of devices only. Your results may differ.
