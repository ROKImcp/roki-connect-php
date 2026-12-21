# Changelog

All ROKI Connect clients share their version number with the API specification they are generated
from: client 3.0.0 implements specification 3.0.0.

## 3.0.0

First release on the public package registries.

- Payments: create, list, retrieve, void, refund requests and receipts (JSON and PDF).
- Recurring payments, hosted fields, payment authorizations (holds), automatic debit and
  obligations.
- Webhook endpoint management, and signature verification in constant time with a 300-second
  tolerance window.
- Unknown or misspelled fields are rejected before the request leaves your process.
- An `Idempotency-Key` is generated when the API requires one and you did not pass it.
