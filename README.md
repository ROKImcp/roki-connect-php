# ROKI Connect - PHP client

Official client for ROKI Connect, the Honduran payment gateway. Generated from its OpenAPI specification.

Version 3.0.1, generated from the public [OpenAPI specification](https://connect.roki.la/openapi.yaml).

## Install

```
composer require roki-connect/roki-connect
```

## Create a payment

```php
$roki = new RokiConnect(getenv('ROKI_SECRET_KEY'));
$payment = $roki->createPayment([
    'amount' => 150.00,
    'external_reference' => (string) $order->id,
    'name' => "Order #{$order->id}",
]);
header('Location: ' . $payment['checkout_url']);
```

Amounts are decimal units (`150.00` is L 150.00), never cents. The environment is the key:
`sk_test_` is sandbox, `sk_live_` is production. Same routes. Keep the secret key on your server.

**Landing on your return URL does not mean the payment happened.** It means the browser came back.
Only the signed webhook confirms money moved.

## Verify a webhook

Pass the **raw** request body: re-serializing the parsed JSON breaks the signature.

```php
$ok = RokiConnect::verifyWebhook(
    file_get_contents('php://input'),
    $_SERVER['HTTP_ROKI_SIGNATURE'] ?? '',
    getenv('ROKI_WEBHOOK_SECRET')
);
if (!$ok) { http_response_code(401); exit; }
```

## Errors

```php
try {
    $roki->getPayment($id);
} catch (RokiException $e) {
    error_log($e->status . ' ' . $e->getMessage());
}
```

Unknown or misspelled fields are rejected before the request is sent. Void, refund and receipt
calls take the payment's `transaction_id` (a UUID), not its numeric `id`.

## Documentation

Full guide, API reference and sandbox keys: https://connect.roki.la

Support: soporte@roki.la

## License

MIT
