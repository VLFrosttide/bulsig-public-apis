# Broker API v1

The broker API lets a broker's proprietary client create insurance cards and
annulment requests, see its blancs, follow each card to the policy number the
office issues, and receive the documents the office attaches. It is separate
from the interactive office and BrokerClient sessions.

- Base path: `/api/broker/v1`
- Content type: `application/json`
- Authentication: `X-Api-Key: brapi_...`
- Network: **IP registration is mandatory**. A key is unusable until the office
  registers the client's IP/CIDR. A request from any other address is refused
  with `403 IP_NOT_ALLOWED`.
- Dates: date-only fields are `DD-MM-YYYY` (`15-12-2026`). Timestamps
  (`createdAt`, `date`, `cancelledAt`, ...) are ISO 8601 UTC instants. The period
  filters also accept `YYYY-MM-DD`.

> Policy numbers are issued by the office when the policy is registered. A
> broker must not send one, and the API refuses it.

## Onboarding

1. Call `GET /api/broker/v1/ip` from the broker's server. It returns the address
   the server sees, using the same resolver as the allowlist.
2. Send that address (or the server's egress CIDR) to the office.
3. The office registers it and issues an API key. The plaintext key is shown
   once; only its SHA-256 hash is stored.
4. Use the key in `X-Api-Key` (or `Authorization: Bearer brapi_...`).

### Scopes

A key carries scopes. The default set is:

```
insurance-requests:read
insurance-requests:write
blancs:read
order-types:read
```

Additional scopes:

| Scope | Allows |
|---|---|
| `insurance-requests:express` | create an express order |
| `annulment-requests:read` | list/read annulment cards |
| `annulment-requests:write` | create/cancel/message an annulment card |
| `balance:read` | read the balance, invoices and payments (`GET /balance`) |

A missing scope answers `403 SCOPE_REQUIRED`.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/ip` | Public onboarding probe |
| GET | `/me` | Broker, key label and scopes |
| GET | `/order-types` | Standard/express fields and the flat fee |
| GET | `/order-types/vehicle-data` | Bulins makes/models/colours/etc. |
| GET | `/order-types/countries` | Country options |
| GET | `/blancs` | Batches, used, reserved and available |
| GET | `/blancs/available?limit=100` | Next available blanc numbers |
| POST | `/insurance-requests` | Create an insurance card |
| GET | `/insurance-requests` | List own insurance cards |
| GET | `/insurance-requests/:id` | One card, conversation and documents |
| PUT | `/insurance-requests/:id` | Correct a pending card |
| POST | `/insurance-requests/:id/resubmit` | Re-send a rejected card |
| POST | `/insurance-requests/:id/cancel` | Withdraw a pending card |
| POST | `/insurance-requests/:id/messages` | Message the office |
| POST | `/insurance-requests/:id/seen` | Acknowledge the office's answer |
| POST | `/insurance-requests/:id/finish` | Move an approved card to Finished |
| GET | `/insurance-requests/:id/documents/:docId` | Download a document |
| POST | `/annulment-requests` | Create an annulment card |
| GET | `/annulment-requests` | List own annulment cards |
| GET | `/annulment-requests/:id` | One annulment card |
| POST | `/annulment-requests/:id/cancel` | Withdraw a pending annulment card |
| POST | `/annulment-requests/:id/messages` | Message the office |
| GET | `/annulment-requests/:id/documents/:docId` | Download a document |
| GET | `/history?from=&to=&page=&limit=` | Accounting history of a period (policies and open cards) |
| GET | `/balance?from=&to=&page=&limit=` | Balance, period totals, invoices and payments |

## Order types: standard and express

The clients call the ordinary mode **standard**; the API accepts `normal` as an
alias and stores/returns `standard`.

- **Standard** carries the policy fields, the mode line and the documents. The
  office fills the vehicle facts.
- **Express** carries the facts the Bulins border form needs so the office can
  issue the policy immediately. Express requires the `express` scope and may
  carry a flat service fee.

The field definitions are returned by `GET /order-types`; the large option lists
are returned by `GET /order-types/vehicle-data` and `GET /order-types/countries`.
The proprietary client should render its form from those responses instead of
hard-coding the lists.

### Policy fields (both modes)

| Field | Required | Notes |
|---|---|---|
| `carNumber` | yes | max 50 |
| `blancNumber` | yes | positive whole number |
| `duration` | yes | `15 дена`, `1 месец`, `3 месеца` |
| `vehicleType` | yes | `Automobile`, `Motor`, `Bus`, `Trailer` |
| `startDate` | yes | `YYYY-MM-DD` |
| `currency` | no | always `EUR`; anything else is refused |
| `policyNumber` | **no** | office-issued; the API refuses it |

### Express client fields

| Field | Required | Notes |
|---|---|---|
| `country` | yes | Bulgarian name or ISO code, e.g. `TR` → `Турция` |
| `clientName` | yes | max 80 |
| `address` | yes | max 120 |

### Express vehicle fields

| Field | Required | Notes |
|---|---|---|
| `chassisNumber` | yes | VIN, max 50 |
| `engineNumber` | no | max 50 |
| `carBrand` | yes | exact Bulins `makes` value |
| `carBrandOther` | when `carBrand = "Друга ..."` | max 50 |
| `carModel` | yes | model of the chosen make, or `"Друг ..."` |
| `carModelOther` | when `carModel = "Друг ..."` | max 50 |
| `vehicleTypeVolume` | no | exact `volumeTypes` value |
| `engineCapacity` | yes | digits, max 10 |
| `coupe` | no | exact `coupes` value |
| `vehicleKind` | yes | exact `vehicleKinds` value |
| `color` | yes | exact `colours` value (e.g. `ЧЕРЕН`) |
| `seats` | yes | 1–99 |
| `doors` | no | 1–9 |
| `alarm` | yes | `Да` / `Не`; default `Да` |

The office fill pass matches the Bulins portal by the exact option text, so a
free-text make, model or colour is refused. Only the `carBrandOther` /
`carModelOther` fields are free text.

## Insurance cards

### Create

```http
POST /api/broker/v1/insurance-requests
X-Api-Key: brapi_...
Idempotency-Key: order-2026-12-14-0001
```

```json
{
  "orderType": "standard",
  "carNumber": "CB1234AB",
  "blancNumber": 174505,
  "duration": "1 месец",
  "vehicleType": "Automobile",
  "startDate": "2026-12-15",
  "message": "Optional note to the office",
  "documents": [
    { "filename": "request.pdf", "mimeType": "application/pdf", "base64": "..." }
  ]
}
```

An express order adds the `express` facts:

```json
{
  "orderType": "express",
  "carNumber": "CB1234AB",
  "blancNumber": 174505,
  "duration": "1 месец",
  "vehicleType": "Automobile",
  "startDate": "2026-12-15",
  "clientName": "Ivan Ivanov",
  "address": "Sofia, Vitosha 12",
  "country": "TR",
  "chassisNumber": "WVWZZZ1JZ3W386752",
  "carBrand": "BMW",
  "carModel": "X1",
  "color": "ЧЕРЕН",
  "vehicleKind": "Лек автомобил до 120 Kw",
  "engineCapacity": "1798",
  "seats": "5",
  "alarm": "Да",
  "documents": [ ... ]
}
```

Rules:

- `Idempotency-Key` is required. A replay returns the same card with
  `idempotentReplay: true` and HTTP 200.
- At least one document is required (max 5, 10 MB each, PDF or image).
- The blanc must be in the broker's batches, unused, not hollow, and not already
  reserved by another pending card.
- The card expires **24 hours** after creation. A rejected card gets a fresh
  24-hour window after the rejection.
- The card is not a policy. An office employee processes it; the policy's
  `Branch`, `Author` and `CreationDate` are the office's.
- API cards are always `Kind = 'border'` and `CurrencyType = 'EUR'`.

### Status lifecycle

```
pending -> approved    the office created the policy; employee documents are attached
pending -> rejected    the office sent a reason; correct and resubmit
pending -> cancelled   the broker withdrew it
pending/rejected -> expired   the 24-hour window closed
```

A rejected card returns:

```json
{
  "status": "rejected",
  "rejection": {
    "code": "WRONG_DURATION",
    "fields": [{ "field": "duration", "message": "Should be 3M" }]
  },
  "lastMessage": { "direction": "employee", "text": "..." }
}
```

Correct it with `PUT /insurance-requests/:id` while pending, or
`POST /insurance-requests/:id/resubmit` after a rejection. `PUT`/`resubmit`
replace the fields, documents and order type; a new document is optional if the
card already has at least one client document.

### Documents back

The office attaches the policy documents when it approves the card. They are
listed in `GET /insurance-requests/:id` under `documents[]` with
`direction: "employee"`. Download one with:

```http
GET /api/broker/v1/insurance-requests/:id/documents/:docId
```

Poll the card every 30–60 seconds until `status = "approved"`, then download the
employee documents. A webhook is planned for a later version.

## Annulment cards

An annulment request is a card too, but it never appears on the office request
dashboard. It goes straight to the **Annulment tab**, where an admin decides.

```http
POST /api/broker/v1/annulment-requests
X-Api-Key: brapi_...
Idempotency-Key: annul-2026-12-14-0001
```

```json
{
  "blancNumber": "174505",
  "reason": "Customer cancelled the policy",
  "documents": [
    {
      "filename": "returned-policy.jpg",
      "mimeType": "image/jpeg",
      "base64": "<base64 of the photo>"
    }
  ]
}
```

Rules:

- The policy must exist, belong to the key's broker, be live, be a `border`
  policy, and have no annulment already waiting.
- `reason` is required.
- `documents` is optional: up to 5 files, 10 MB each, **pictures or PDFs**. A
  picture is stored as it arrived and a PDF becomes its page pictures, so the
  office receives pictures it can open. They are the card's `client` documents
  and are listed in `GET /annulment-requests/:id`; download one with
  `GET /annulment-requests/:id/documents/:docId`.
- The card sets the policy's `AnnulPending`/`AnnulRequestId`; the admin sees the
  card - its reason and its photos - in the Annulment tab.
- The card **never expires**: it waits for the admin's decision (and the policy
  stays `AnnulPending`) however long that takes.
- On approval, the policy is annulled with the office employee as `AnnulBy` and
  the office time as `AnnulDate`. The admin can attach the credit note/document.
- On refusal, the card is rejected with the admin's message, a `rejection.code`
  and the admin's documents. `POST /annulment-requests/:id/cancel` withdraws a
  pending card and clears the policy's flag.
- The express service fee is **not refunded** on annulment unless the office is
  at fault. It is refunded if the policy is deleted or the fee is voided.

## Blancs

```http
GET /api/broker/v1/blancs
```

```json
{
  "batches": [
    {
      "id": 4,
      "rangeStart": 174500,
      "rangeEnd": 174999,
      "total": 500,
      "used": 120,
      "reserved": 3,
      "available": 377
    }
  ],
  "totals": { "total": 500, "used": 120, "reserved": 3, "available": 377 }
}
```

- `used` = live policies and hollow blancs.
- `reserved` = pending insurance cards, including BrokerClient cards.
- `available` = total − used − reserved.
- `GET /blancs/available?limit=100` returns the next unused/unreserved numbers.

A card reserves its blanc while pending. A card that expires or is cancelled or
rejected frees the reservation; an approved card consumes the blanc through the
policy row.

## Express fee

The fee is one flat EUR amount per express policy. There is **no tax**.

```env
EXPRESS_FEE_ENABLED=0
EXPRESS_FEE_AMOUNT=0.00
```

- It is charged when the office creates the policy, not when the card is
  submitted. Expired/rejected cards cost nothing.
- The fee is separate from the insurance premium.
- **Void:** an admin can remove the whole fee with
  `POST /insurances/:blancNumber/express-fee/void`; the broker is credited.
- **Annulment:** the fee is non-refundable unless the office/employee is at fault
  (`payer = 'worker'`), in which case it is fully refunded.
- **Deletion:** the fee is refunded.
- The bill line carries the fee in `expressFee`; the bill total includes it.

## Policy history (accounting)

```http
GET /api/broker/v1/history?from=01-12-2026&to=16-12-2026&page=1&limit=50
X-Api-Key: brapi_...
```

The read-only accounting twin of the History tab. It returns every policy of the
key's broker created in the period **and** the cards of the period that have not
become a policy yet, so a broker can reconcile what it asked for and not only
what the office issued. Scope: `insurance-requests:read` (already in the default
set).

```json
{
  "period": { "from": "01-12-2026", "to": "16-12-2026" },
  "policies": [
    {
      "date": "2026-12-13T09:00:00.000Z",
      "policyNumber": "26123456",
      "blancNumber": 174505,
      "carNumber": "CB1234AB",
      "vehicleType": "Automobile",
      "duration": "1 месец",
      "startDate": "15-12-2026",
      "endDate": "14-01-2027",
      "orderType": "express",
      "channel": "client",
      "requestedBy": "brokeruser",
      "price": 85.5,
      "expressFee": 5,
      "currency": "EUR",
      "payment": "broker",
      "status": "approved",
      "cancelledAt": null
    }
  ],
  "pagination": { "page": 1, "limit": 50, "total": 1, "pages": 1, "hasMore": false },
  "pricesHidden": false,
  "truncated": false
}
```

| Field | Notes |
|---|---|
| `date` | When the request was filed: the card's `createdAt`, else the policy creation date |
| `policyNumber` | `null` while the card has not become a policy |
| `duration` | `15 дена` / `1 месец` / `3 месеца` |
| `startDate` / `endDate` | `DD-MM-YYYY`; `endDate` = start + duration |
| `orderType` | `standard` / `express` |
| `channel` | `email` (the request came by e-mail), `api` (an API card), `client` (a BrokerClient card) |
| `requestedBy` | The e-mail sender, the BrokerClient account, or the **API key prefix** (`brapi_Ab12Cd`) - never the key. `null` on a policy created before the sender was recorded |
| `payment` | `broker` (paid from the broker balance) / `client` |
| `status` | `approved` = a valid policy, `annulled` = cancelled, `annulment_requested`, or the card's `pending` / `rejected` / `cancelled` / `expired` |
| `cancelledAt` | When the policy was annulled (or the card cancelled) |

Rules:

- The period is inclusive. `to` defaults to today, `from` to 30 days before `to`,
  and the range may not exceed **366 days** (`PERIOD_TOO_LONG`). An impossible or
  reversed date answers `INVALID_PERIOD`.
- `page` starts at 1; `limit` defaults to 50 and is capped at 200.
  `pagination.total` counts the rows after the optional `status`/`channel`
  filters of the same names.
- Rows are newest first and `pagination.total` counts every row of the period
  after the `status`/`channel` filters. The 5 000-row cap is **per request**,
  not per period: paging walks the whole period, so `truncated` is always
  `false` (kept for compatibility).
- A key (or broker) with `hidePrices` gets `price`, `expressFee` and `currency`
  as `null` with `pricesHidden: true`, like the rest of the API.
- `GET /api/broker/v1/policies` is the plain History tab list (its own `dateFrom`,
  `dateTo`, `limit`, `offset` filters) and stays available.

## Balance and invoices

```http
GET /api/broker/v1/balance?from=01-12-2026&to=16-12-2026
X-Api-Key: brapi_...
```

Requires the `balance:read` scope (not in the default set - ask the office to
add it to the key). Read-only: nothing here changes a balance, a bill or a
payment.

```json
{
  "period": { "from": "01-12-2026", "to": "16-12-2026" },
  "balance": -120.5,
  "balanceAsOf": "2026-12-16T18:00:00.000Z",
  "currency": "EUR",
  "totalIssued": 95.5,
  "totalExpressFees": 5,
  "totalPaid": 200,
  "lastPayment": {
    "date": "16-12-2026",
    "amount": 200,
    "currency": "EUR",
    "method": "increase",
    "description": "Top-up"
  },
  "policyCount": 2,
  "annulledCount": 1,
  "invoices": [
    {
      "number": 5,
      "date": "15-12-2026",
      "periodFrom": "01-12-2026",
      "periodTo": "14-12-2026",
      "amount": 95.5,
      "outstanding": 95.5,
      "currency": "EUR",
      "paid": false,
      "paidAt": null,
      "dueDate": "17-12-2026",
      "policyCount": 2,
      "status": "open"
    }
  ],
  "payments": [
    {
      "date": "16-12-2026",
      "amount": 200,
      "currency": "EUR",
      "method": "increase",
      "description": "Top-up",
      "billId": 5
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 50,
    "totalInvoices": 1,
    "totalPayments": 1,
    "hasMoreInvoices": false,
    "hasMorePayments": false,
    "hasMore": false
  },
  "pricesHidden": false
}
```

- **`balance` is signed: negative = the broker owes the office, positive = credit
  in the broker's favour.** It is the stored figure the broker's dashboard shows.
- `totalIssued` sums the period's policies at their effective charge (a live
  policy at its price, an annulled one at its annulment fee only when the broker
  was at fault) - the same rule the balance uses, so a period reconciles.
- `totalPaid` is the money recorded as handed over in the period;
  `lastPayment` is the newest payment of any period.
- `invoices[]` are the bills whose period overlaps the asked one. `number` is the
  invoice number, `dueDate` the last day it may be paid before the cut-off.
- `payments[]` and `invoices[]` are paged together (`page`/`limit`); each list
  carries its own total in `pagination`.
- A `hidePrices` key gets `balance`, `totalIssued`, `totalExpressFees` and the
  invoice `amount`/`outstanding` as `null` with `pricesHidden: true`; its own
  payments stay visible.

## Errors

Errors use `{ "error": "human text", "code": "MACHINE_CODE" }`. Validation errors
also carry `fields: [{ field, message }]`.

| HTTP | Codes |
|---|---|
| 400 | `VALIDATION_ERROR`, `POLICY_NUMBER_ISSUED_BY_OFFICE`, `CURRENCY_MUST_BE_EUR`, `IDEMPOTENCY_KEY_REQUIRED`, `FILES_REQUIRED`, `DOCUMENT_INVALID`, `BLANC_REQUIRED`, `REASON_REQUIRED`, `REASON_TOO_LONG`, `KIND_NOT_ANNULLABLE`, `INVALID_PERIOD`, `PERIOD_TOO_LONG` |
| 401 | `MISSING_API_KEY`, `INVALID_API_KEY` |
| 403 | `KEY_REVOKED`, `KEY_EXPIRED`, `BROKER_DELETED`, `IP_NOT_ALLOWED`, `SCOPE_REQUIRED`, `EXPRESS_NOT_ALLOWED`, `POLICY_NOT_YOURS` |
| 404 | `CARD_NOT_FOUND`, `POLICY_NOT_FOUND`, `DOCUMENT_NOT_FOUND` |
| 409 | `BLANC_ALREADY_USED`, `BLANC_ALREADY_REQUESTED`, `CARD_HANDLED`, `CARD_NOT_PENDING`, `CARD_NOT_REJECTED`, `CARD_EXPIRED`, `POLICY_ALREADY_ANNULLED`, `ANNULMENT_ALREADY_REQUESTED`, `IDEMPOTENCY_KEY_REUSED`, `OFFICE_BUSY` |
| 410 | `archived` (the card was moved to permanent storage) |
| 422 | `BLANC_OUTSIDE_BROKER_BATCHES`, `BLANC_HOLLOW`, `BLANC_OWNED_BY_ANOTHER_BROKER` |
| 429 | `RATE_LIMITED`, `DAILY_WRITE_LIMIT` (with `Retry-After`) |
| 500 | `AUTH_FAILED`, `CARD_*_FAILED`, `DOCUMENT_FAILED` |

## Polling and retries

- Poll `GET /insurance-requests` or `GET /annulment-requests` every 30–60 seconds.
- Use `updatedAt`/`status` to decide whether to fetch the full card.
- Retry a POST only with the **same** `Idempotency-Key`. A different key creates a
  new card.
- Honour `429` `Retry-After`; do not hammer a cut-off or rejected card.
- A rejected card stays readable for 24 hours after the rejection; then it is
  `expired`.
- Server limits: `BROKER_API_RATE_LIMIT` (default 120 requests/minute per key)
  and `BROKER_API_DAILY_WRITE_CAP` (default 500 successful writes/day per key).

## Office/admin endpoints (not for brokers)

The office configures access with the normal admin session:

```
GET    /brokers/:id/api-keys
POST   /brokers/:id/api-keys          { label, scopes?, expiresAt? }
DELETE /brokers/:id/api-keys/:keyId

GET    /brokers/:id/api-ips
POST   /brokers/:id/api-ips           { cidr, label?, apiKeyId? }
DELETE /brokers/:id/api-ips/:ipId

GET    /brokers/:id/api-events?limit=100
```

The plaintext key is returned once by the POST. A key is unusable until at least
one IP/CIDR is registered for its broker (default deny). The server's
`TRUSTED_PROXY_IPS` must list the address the app sees as its proxy hop
(Hostinger's LiteSpeed connector reaches Node on `127.0.0.1`): from that peer
the proxy's `X-Real-IP` wins and, without it, the last `X-Forwarded-For` entry
is used - earlier entries were supplied by the caller and may be spoofed. From
any other socket address the socket itself is the answer. `GET /api/broker/v1/ip`
prints the address the resolver picked, so a broker can check it.

## Versioning and docs

- The API is versioned in the path (`/v1`). Additive changes are allowed; a
  breaking change gets `/v2`.
- The contract lives in `openapi/broker-api-v1.yaml`.
- For brokers, publish a separate public docs repo/site (guides, examples,
  Postman, sandbox, changelog) and mirror this OpenAPI file there on each
  release. The server repo remains the source of truth for the schema.
- Suggested public docs repo structure:
  `guides/`, `examples/`, `postman/`, `openapi/`, `CHANGELOG.md`,
  `SECURITY.md`, published with Redoc/Scalar on GitHub Pages.


