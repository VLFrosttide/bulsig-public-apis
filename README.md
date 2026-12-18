# Bulsig Public APIs

Documentation and contracts for Bulsig's public broker APIs.

## Broker API v1

The broker API lets a broker's proprietary client create insurance cards and
annulment requests, see its blancs, follow each card to the policy number the
office issues, and receive the documents the office attaches.

- **Base path:** `/api/broker/v1`
- **Authentication:** `X-Api-Key: brapi_...`
- **Network:** IP/CIDR registration is mandatory (default deny)
- **Policy numbers:** office-issued; the API refuses a broker-supplied one
- **Accounting:** read-only `GET /api/broker/v1/history` and
  `GET /api/broker/v1/balance` for reconciliation (period `from`/`to`, `page` and
  `limit`; the balance needs the `balance:read` scope)

### Documentation

- [Broker API guide](guides/broker-api-v1.md)
- [OpenAPI 3 contract](openapi/broker-api-v1.yaml)
- [Postman collection](postman/bulsig-broker-api.postman_collection.json)
- [Examples](examples/)

The `main` branch validates the OpenAPI contract on every push and pull request.

### Quick start

1. Call `GET /api/broker/v1/ip` from the broker server.
2. Send the returned address/CIDR to the office for registration.
3. Receive an API key from the office (shown once).
4. Use it in `X-Api-Key` and create a card:

```http
POST /api/broker/v1/insurance-requests
X-Api-Key: brapi_...
Idempotency-Key: order-2026-12-14-0001
Content-Type: application/json
```

```json
{
  "orderType": "standard",
  "carNumber": "CB1234AB",
  "blancNumber": 174505,
  "duration": "1 месец",
  "vehicleType": "Automobile",
  "startDate": "2026-12-15",
  "documents": [
    { "filename": "request.pdf", "mimeType": "application/pdf", "base64": "..." }
  ]
}
```

5. Poll `GET /api/broker/v1/insurance-requests/:id` until `status` is
   `approved` or `rejected`. On approval, download the employee documents with
   `GET /api/broker/v1/insurance-requests/:id/documents/:docId`.

### Order types

- **standard** — the office fills the vehicle facts.
- **express** — the broker supplies the Bulins vehicle facts; requires the
  `insurance-requests:express` scope and may carry a flat service fee.

Fetch the current field schema from `GET /api/broker/v1/order-types`, and the
large option lists from `GET /api/broker/v1/order-types/vehicle-data` and
`GET /api/broker/v1/order-types/countries`.

### Status lifecycle

```
pending -> approved    the office created the policy; employee documents attached
pending -> rejected    read the reason, correct and resubmit
pending -> cancelled   the broker withdrew it
pending/rejected -> expired   the 24-hour window closed
```

### Annulment cards

An annulment request is created with `POST /api/broker/v1/annulment-requests`.
It goes straight to the office **Annulment tab**, not the request dashboard.
Photos of the reason (a repossessed car, a cancelled registration, the return
receipt) may be attached in `documents` — up to 5 files, 10 MB each, pictures or
a PDF that the server stores as its page pictures. The office sees them on the
card in the Annulment tab, and the admin's decision attaches the credit
note/documents to the card. An annulment card never expires.

### Security

- Never commit an API key or a broker's documents to this repository.
- Use a separate key per client/server and revoke it when it leaks.
- The API key is bound to a broker and to registered IPs/CIDRs.
- See [SECURITY.md](SECURITY.md) for reporting a vulnerability.

### Versioning

The API is versioned in the path (`/v1`). Additive changes are allowed; a
breaking change gets `/v2`. See [CHANGELOG.md](CHANGELOG.md).
