# shurjoPay integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `shurjopay`
- Class: `Modules\PaymentGateways\Shurjopay\ShurjopayGateway`
- Installed path: `modules/payment-gateways/shurjopay/ShurjopayGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `username` (text), required — Merchant Username
- `password` (password), required — Merchant Password
- `prefix` (text) — Order ID Prefix. The prefix shurjoPay assigned to your store. In sandbox mode it can stay empty; sp is used.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
