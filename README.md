# Browser uploads for a marketplace order handoff

The seller has a product image. The buyer adds a personalization proof after checkout. This small TypeScript service gives each browser a presigned PUT URL, then releases the order to fulfillment only after both objects are present.

Infrai keeps that path behind a single `INFRAI_API_KEY`: the service creates its asset bucket, signs browser uploads, and checks the two order objects through one API. File bytes travel from the browser to storage rather than through the Node process.

## Run the storefront workflow

Use Node 22 or newer. Set the credential, install packages, and start the service:

```bash
export INFRAI_API_KEY="your-key"
npm install
npm run dev
```

Startup creates `marketplace-order-assets` with `storage.bucket.create`. Set `ASSET_BUCKET` when each environment needs its own bucket name. Bucket creation is a normal setup step and finishes before the HTTP server accepts an order.

In another terminal, run the practical checkout handoff:

```bash
npm run demo
```

The script requests one seller URL and one buyer URL, PUTs a small object to each signed URL, and asks the service to evaluate the order. Its successful result has this shape:

```json
{
  "orderId": "order-1780000000000",
  "state": "ready_for_fulfillment",
  "missing": []
}
```

## The two application routes

`POST /orders/assets/upload-url` accepts a strict, zod-validated body:

```json
{
  "orderId": "order_2048",
  "owner": "seller",
  "contentType": "image/png",
  "bytes": 245760,
  "requestId": "1a3cbf10-7c36-4e3f-b72e-340104536971"
}
```

The response contains `uploadUrl`, `method: "PUT"`, and the scoped object `key`. The browser uses the same content type and sends the raw file as the PUT body. `requestId` becomes the presign `idempotency_key`, so retrying the checkout request keeps the write operation identified.

`POST /orders/handoff` accepts `{ "orderId": "order_2048" }`. It checks the seller and buyer keys with `storage.object.head` and branches on each `found` value. The order remains `waiting_for_assets` with the missing role named, or moves to `ready_for_fulfillment` when both assets exist.

The one real gotcha is the boundary between signing and uploading: the JSON endpoint only returns a temporary URL. The browser must PUT the raw bytes to that URL; sending the file back to the JSON route would put the large payload through your storefront server.

## Check the handoff rule locally

```bash
npm test
npm run build
```

The focused test supplies `sellerProductImage: true` and `buyerPersonalization: false`; the expected decision is `waiting_for_assets` with `buyerPersonalization` in `missing`. A second case confirms that two present objects produce `ready_for_fulfillment`.

The sample deliberately stops at the order transition. Persisting that state and dispatching fulfillment belong in the marketplace's existing order system.

## Production notes: Marketplace Asset Handoff Presign Upload Marketplace Typescr

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Marketplace Asset Handoff Presign Upload Marketplace Typescr.

**Account & key**

**Marketplace Asset Handoff Presign Upload Marketplace Typescr:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Marketplace Asset Handoff Presign Upload Marketplace Typescr: Storage**
- **Marketplace Asset Handoff Presign Upload Marketplace Typescr:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Marketplace Asset Handoff Presign Upload Marketplace Typescr:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `storage.bucket.create` is a single HTTPS call inside `src/infrai_storage.ts`, and `npx tsx` is the only tooling involved. For a marketplace asset handoff example that is the entire dependency story.
