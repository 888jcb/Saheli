# Saheli

Saheli is a women's safety web application built for the **HackerRank SurTech competition**. It combines an interactive courtyard, timed check-ins, trusted contacts, and time-limited location sharing. The demo uses fictional contacts and stores its state in the browser. The repository also includes a Node API for a connected deployment.

## Team

- Kabita Ojha ❤️ (lead)
- Deepanjan Sen
- Nitish Kumar
- Sujit Kumar

## Current verification

Run `npm test` to check that completed or cancelled check-ins are skipped, that extending a check-in invalidates its old deadline, and that expired or revoked shares block access.

The Firebase integration, scheduling, and notification delivery require deployment configuration and end-to-end testing before operational use.

Place the optional courtyard artwork at `public/media/courtyard.webp`. The interactive 3D scene is in `src/scene.tsx`.

## Run locally

Use Node 22 or later. Run `npm install`, `npm run build`, and `npm run dev`. Run `npm test` for the domain tests.

The demo routes are `/app`, `/app/checks`, `/app/circle`, `/app/location`, and `/app/settings`. They operate on fictional data stored in this browser under `saheli-demo`. The `/account` route uses live integrations when configured. Emergency help is a manual dialer/share-sheet flow. A share-sheet handoff never reports message delivery.

## Deploy the demo to Netlify

Build the frontend, sign in to the Netlify CLI, and link this checkout to the Saheli site when prompted. Run the production deploy from this repository.

```sh
npm install
npm run build
netlify deploy --dir=dist --prod
```

`netlify.toml` also configures the build and client-side routing for Git-connected Netlify deploys. The Netlify demo publishes the frontend. The connected workspace needs the Node API and providers described below.

## Connected deployment

1. Create a Firebase project and enable Google authentication and Firestore. Add the deployment domain to the Firebase authorized domains.
2. Copy `.env.example` to `.env.local` and set the public `VITE_FIREBASE_*` fields and `VITE_API_BASE`. Rebuild after changing those fields. Set `VITE_API_BASE` to the same origin as the deployed Node service.
3. Deploy `firestore.rules` and `firestore.indexes.json` using Firebase CLI. The browser cannot directly access Firestore. All private access passes through authenticated server routes. Enable Firestore TTL for `deleteAfter` on shares, invitations and limits. TTL deletion is asynchronous; server reads enforce expiry immediately.
4. Deploy `server/index.mjs` and the built `dist` folder together on Cloud Run or another Node host. Start with `node server/index.mjs`. Use a service account with only the required Firestore and Firebase Auth permissions. Application Default Credentials are used. Keep credentials and Gemini keys in server secrets.
5. Configure `PUBLIC_ORIGIN` and the server environment variables. Run the browser and API on the same origin. A separately hosted frontend requires an explicitly configured origin allowlist before cross-origin calls will work.
6. Configure a durable external scheduler to POST `/tasks/sweep` every minute with `Authorization: Bearer <SCHEDULER_SECRET>`. Each sweep queries persisted deadlines and transactionally marks due check-ins and creates outbox records. Cloud Scheduler can supply this request. Scheduler authorization and monitoring need a deployment review before real use.
7. Configure `NOTIFY_URL` and `NOTIFY_SECRET` for a trusted HTTPS notification relay. Its contract accepts `{recipient, owner, message, eventId}` with an `Idempotency-Key` header. The relay must map recipient UIDs to consented delivery destinations, retain idempotency keys, and guarantee deduplication across retries. The app records `Provider accepted` after a successful response. It does not implement delivered receipts or a provider-specific signed webhook yet. Failed records require an operator retry workflow, which remains to be implemented.
8. Use a currently supported Gemini model available to your project. The example model identifier is configurable. Test structured responses with synthetic data before enabling real usage.

## Remaining integration work

- Run TypeScript and Vite builds after dependency installation, then test the UI in desktop/mobile browsers.
- Download and include the supplied courtyard asset.
- Verify Firebase login with two independent test accounts and enforce project-level quota controls.
- Finish recipient-side location viewing in the UI. The authenticated API implements permission checks, expiry, and revocation.
- Finish manual phone-contact entries and the live account’s notification preference controls.
- Add provider-specific webhook signature verification, delivery callbacks, retry/backoff, and monitoring for the selected notification provider.
- Add scheduling/delivery integration tests, including concurrent cancellation during dispatch and provider timeouts. The current domain tests do not establish end-to-end notification reliability.
- Add account deletion cleanup for reciprocal contact records. Current deletion removes the user’s own collections and owned invitations and deletes their Auth record.
- Add rate limits to invitations and other mutation routes before public exposure. AI calls currently have a per-user limit of five per minute.
- Complete security review and service-worker testing before operational use.

## Deployment notes

The service worker caches only the public offline emergency page. Private API data is sent with `Cache-Control: no-store`. Browser location updates may pause when the app closes, is backgrounded, or the screen locks. Expired locations are rejected on reads. A known location is not evidence of a person’s current safety.

## License

The original source code is available under the [MIT License](LICENSE).
