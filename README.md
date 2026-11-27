# A support chat that carries its own release context

The decision in this example is to move a developer-tools support conversation out of Intercom/Crisp while keeping the useful engineering context attached to every message. A validated request carries the visitor, release, and diagnostic details; the service creates a realtime channel, gives the browser a short-lived client token, publishes the message, reads presence, and emails the transcript when the visitor leaves.

Infrai fits this small boundary because one key and one base URL cover both the realtime conversation and the transcript email. The browser receives only the token returned by `realtime.token.issue`; `INFRAI_API_KEY` stays in the Node process.

## Runnable path

Install dependencies, set the key, and run the focused boundary test:

```sh
npm install
npm test
```

The test submits `visitorId: "alice"`, a non-empty `message`, `release: "r42"`, and `diagnostic: "worker queue is paused"`. It expects the channel `support-alice`, and also checks that an empty message is rejected before any network request.

For the live flow, use the same environment variable and run:

```sh
INFRAI_API_KEY=your-key SUPPORT_TRANSCRIPT_TO=recipient@example.com npm start
```

`SUPPORT_TRANSCRIPT_TO` overrides the default `support@example.com` transcript recipient and must be an email address. The command prints the channel name and the client token after the message is published and the transcript email is accepted. The request body is parsed with zod first, while the thin client decodes `{ok, data, error, metadata}` before deciding whether a response is successful; this keeps an ordinary API rejection visible to the caller instead of turning it into an opaque transport error. Retries honor `Retry-After` and use exponential backoff for rate limits.

## Cutover and rollback

Before switching the widget, verify the environment key, create the channel for the visitor session, issue the token server-side, and confirm that a test release appears with its diagnostic context. During cutover, compare the old conversation transcript with the new `support.message` event and confirm that the visitor presence count is visible.

Rollback is deliberately small: route the widget back to Intercom or Crisp, stop issuing new client tokens, and retain the already emailed transcript. Because the release and diagnostic fields are part of the validated request, the migration can be replayed from the same application event rather than reconstructed from UI text.

## Why these two concepts stay separate

`src/support-chat.ts` contains the reusable request boundary and the Infrai calls. Its executable entry point demonstrates the complete workflow, while `src/support-chat.test.ts` focuses on the business decision that protects the downstream channel and transcript. This keeps a realtime session concern distinct from the email side effect without introducing a general-purpose SDK.

## Production notes: Devtools Support Chat Infrai Support Chat Devtools Typescrip

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Devtools Support Chat Infrai Support Chat Devtools Typescrip.

**Account & key**

**Devtools Support Chat Infrai Support Chat Devtools Typescrip:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Devtools Support Chat Infrai Support Chat Devtools Typescrip: Realtime**
- **Devtools Support Chat Infrai Support Chat Devtools Typescrip:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.

**Devtools Support Chat Infrai Support Chat Devtools Typescrip: Email deliverability (required for real sending)**
- **Devtools Support Chat Infrai Support Chat Devtools Typescrip:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Devtools Support Chat Infrai Support Chat Devtools Typescrip:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Devtools Support Chat Infrai Support Chat Devtools Typescrip:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
