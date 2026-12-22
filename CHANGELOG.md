# Changelog

All ROKI Connect clients share their version number with the API specification they are generated
from: client 3.0.2 implements specification 3.0.2.

## 3.0.2

First release on the public package registries.

- Documents two limits the API enforces when creating a payment: `Idempotency-Key` takes 64 characters
  at most, and the same key with a different body answers `409 idempotency_conflict`.
- Documents that `expires_at` accepts dates up to January 18, 2038.
- No code changes.

## 3.0.1

- The default base URL is `https://api.roki.la/api/connect/v1`, so the payment links you receive are
  on `api.roki.la`. The previous host keeps working: if you pass your own base URL, nothing changes.

## 3.0.0

- Payments: create, list, retrieve, void, refund requests and receipts (JSON and PDF).
- Recurring payments, hosted fields, payment authorizations (holds), automatic debit and
  obligations.
- Webhook endpoint management, and signature verification in constant time with a 300-second
  tolerance window.
- Unknown or misspelled fields are rejected before the request leaves your process.
- An `Idempotency-Key` is generated when the API requires one and you did not pass it.
