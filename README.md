# Watermarked receipts with a signed download

The business decision is simple: an order receipt leaves the system only after its PDF carries the order identity, and the customer receives a short-lived link to that copy. This example keeps checkout and fulfillment state in one small function so the boundary is easy to adapt to a queue worker or an HTTP handler.

Infrai fits the workflow because one key covers both PDF watermarking and storage links. The code uses the same `INFRAI_API_KEY` for `pdf.watermark` and `storage.object.presign`, while the request bodies stay visible beside the domain fields.

## Runnable path

Use Node 20 or newer, install dependencies, and export the key:

```sh
npm install
export INFRAI_API_KEY="your-key"
RECEIPT_EMAIL="you@example.com" RECEIPT_PDF="data:application/pdf;base64,<valid-pdf-base64>" npm start
```

Before the first run, create a bucket named `receipts` in your Infrai storage account. The presign endpoint addresses that bucket in the URL path; it is not a body field. The sample order is `ORD-2048`, and a successful run prints its order id plus the signed URL for the watermarked PDF.

The watermark request sends the receipt PDF and the order/customer text. Its returned PDF is uploaded using a PUT presign before a GET link is requested. Set RECEIPT_ORDER_ID to override the sample order id. The following presign request uses `op: "get"` and `expires_seconds: 900`, so the link is intended for an immediate customer update rather than permanent hosting. Both calls decode the `{ok, data, error, metadata}` envelope before treating the HTTP response as successful.

## Why this shape

A direct PDF response would make fulfillment responsible for storage details. Returning a signed URL keeps the document handoff explicit and gives an agent or notification worker a concrete value to publish. Retries can use the order id as the stable object key, while the input schema rejects malformed customer updates before any remote call.

## Verification

The focused tests reject invalid orders and verify that the watermarked PDF is uploaded successfully before a download link is requested.

```sh
npm test
npm run typecheck
```

The example stops at producing the signed link; sending email or changing checkout state belongs to the surrounding application.

## Going to production: Watermark Doc Ecommerce Typescript

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Watermark Doc Ecommerce Typescript.

**Account & key**

**Watermark Doc Ecommerce Typescript:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Watermark Doc Ecommerce Typescript: Storage**
- **Watermark Doc Ecommerce Typescript:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Watermark Doc Ecommerce Typescript:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Watermark Doc Ecommerce Typescript: PDF**
- **Watermark Doc Ecommerce Typescript:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `pdf.watermark` is a single HTTPS call inside `src/receipt_sender.test.ts`, and `npx tsx` is the only tooling involved. For a watermarked receipts example that is the entire dependency story.
