# shurjoPay for MyBill

Cards, mobile banking and internet banking in Bangladesh through the shurjoPay v2 API.

This is the official shurjoPay payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- shurjoPay website: https://shurjopay.com.bd
- shurjoPay API documentation: https://shurjopay.com.bd/frontend-developers/direct-integration-with-api

## What it does

- Signed webhook notifications

## Supported currencies

BDT

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **shurjoPay** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the shurjoPay credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Merchant Username | text | Yes |
| Merchant Password | password | Yes |
| Order ID Prefix | text | No |

- **Order ID Prefix** — The prefix shurjoPay assigned to your store. In sandbox mode it can stay empty; sp is used.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-shurjopay/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
