# Changelog

## 1.1.1 — 2026-12-18

- Annulment cards accept photos: `POST /api/broker/v1/annulment-requests` takes
  an optional `documents[]` (up to 5 files, 10 MB each, pictures or PDFs, a PDF
  stored as its page pictures). The office sees them on the card in the
  Annulment tab, next to the reason; download one with
  `GET /api/broker/v1/annulment-requests/:id/documents/:docId`.
- **Fixed:** `POST /api/broker/v1/annulment-requests` answered 500 for every
  request. The policy lookup asked the `insurance` table for a `VehicleType`
  column the table does not have (the vehicle type is `Otomobil`), so no
  annulment card could be created through the API.
- Clarified that an annulment card **never expires**: it waits for the admin's
  decision (the earlier text claimed a 24-hour window that the API does not
  apply to annulment cards).

## 1.1.0 — 2026-12-17

- Added read-only accounting endpoints for reconciliation:
  - `GET /api/broker/v1/history?from=&to=&page=&limit=` - every policy of the
    period plus the cards that are not policies yet, with the request channel
    (`email`/`api`/`client`), who asked, price, express fee, payment side and
    status.
  - `GET /api/broker/v1/balance?from=&to=&page=&limit=` - signed balance
    (negative = the broker owes the office), `totalIssued`, `totalExpressFees`,
    `totalPaid`, `lastPayment`, invoices and payments.
- `balance:read` is now a live scope (was reserved); `/history` uses
  `insurance-requests:read`.
- Period filters (`from`, `to`, max 366 days) and pagination (`page`, `limit`,
  `total`, `pages`, `hasMore`); dates stay DD-MM-YYYY and amounts are decimal
  EUR numbers.
- New 400 codes: `INVALID_PERIOD`, `PERIOD_TOO_LONG`.
- Documented `GET /api/broker/v1/policies` (the plain History tab list).

## 1.0.0 — 2026-12-14

- Initial public broker API v1 documentation.
- API-key authentication with mandatory IP/CIDR registration.
- Standard and express insurance cards.
- Blanc availability and reservations.
- 24-hour card expiry and structured rejection/resubmission.
- Annulment cards in the office Annulment tab.
- Flat express service fee.
- Employee document delivery to the broker.
