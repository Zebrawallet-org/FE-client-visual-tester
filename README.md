# ZebraWallet Mobile API Web Tester

A lightweight, standalone browser client for visually exploring and testing the ZebraWallet Mobile API v1.0.0. It provides guided screens for common customer workflows and a request workbench for the API operations documented in the contract.

The mobile app, SIM-skin, and web front end can all use this same versioned API. They are separate client interfaces to the shared API; this page is a visual testing client for it.

This is a testing client, not a production mobile app or a replacement for the API. Requests are sent to the configured API; the page does not simulate successful transactions or contain CBS business logic.

## What it includes

- Overview: sign-in status, accounts, and recent activity.
- Authentication and recovery: sign in, refresh or revoke sessions, request a recovery challenge, and reset a password or PIN.
- Registration: individual and business application fields, contact verification, and application completion.
- Transfers: resolve recipients, request a quote, complete a challenge, and submit an idempotent transfer.
- Bills and airtime: request a quote and submit a payment.
- Security challenges: check challenge state, resend an OTP, and submit a factor response.
- Full API workbench: 138 selectable operation templates across 15 API groups, with editable method, path, authentication, query, body, and idempotency key. It also supports file uploads and non-JSON responses where the endpoint requires them.

The workbench is a general request editor: many operations require you to enter real IDs, tokens, query parameters, or request data returned by earlier API calls.

## Run locally

The app is a single HTML file and has no build step or package dependencies. For reliable browser requests, serve it from a local HTTP origin rather than opening it as a `file://` URL.

1. Download or clone this folder, keeping `mobile-web-app.html` and the API contract together.
2. Open a terminal in this folder and start a static server:

   ```sh
   python -m http.server 8000
   ```

3. Open [http://localhost:8000/mobile-web-app.html](http://localhost:8000/mobile-web-app.html).
4. Use the Sandbox environment and authorized test credentials.

Python 3 is only needed for the example static server. Any static web server can be used instead.

## API environments

The environment selector changes the API base URL:

| Environment | Base URL |
|---|---|
| Sandbox | `https://feapi.zebrawallet.org/v1/sb/` |
| Production | `https://feapi.zebrawallet.org/v1/lv/` |

You can also enter a custom versioned API base URL. The client remembers the selected base URL in browser storage. The production environment is intended only for authorized testing.

## Testing guidance

- Start with sign-in or registration, then complete any challenge returned by the API.
- For transfers and bill payments, request a quote first and use its returned quote and challenge values when submitting the operation.
- For financial POST requests, provide an idempotency key. If retrying after a timeout, reuse the same key with the identical request body.
- In the workbench, replace path placeholders such as `{id}` and example values with values from your test account.
- Responses and API errors are displayed in the page for inspection. Network access and API CORS configuration must allow requests from the origin serving this client.

## Security and privacy

- Use Sandbox and test accounts wherever possible. Do not enter real customer information or production credentials into an untrusted or shared computer.
- Access and refresh tokens are held in page memory and are cleared when the page is refreshed or you sign out.
- The configured API base URL is saved in browser storage; avoid using a shared browser if you do not want that preference retained.
- The browser sends requests directly to the configured API. Anyone who can access the page can use its controls, so do not publish it as an unrestricted production interface.

## Files

- `mobile-web-app.html` — standalone browser UI and API request workbench.
- [ZebraWallet Mobile API — v1.0.0 .md](<ZebraWallet Mobile API — v1.0.0 .md>) — canonical API contract. Consult it for endpoint requirements, request and response shapes, authentication, challenges, idempotency, and error codes.

