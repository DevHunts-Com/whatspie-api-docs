---
title: Create device
description: Create a new WhatsApp device on a package with POST /devices. Reseller accounts only.
---

# Create device

:::warning[Most accounts can't use this endpoint]
It is for reseller accounts only. Just getting started? Add your device in the dashboard instead: see [Connect your first device](../device-management.md#connect-your-first-device).
:::

Create a new device on a package plan. The package price is deducted from your balance.

```
POST https://api.whatspie.com/devices
```

Send your API token in the `Authorization: Bearer YOUR_API_TOKEN` header. See [Authentication](../authentication.md).

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package` | string | Yes | Package code, for example `STARTUP240K`. See [Package types](../device-management.md#package-types). |
| `name` | string | Yes | Display name for the device. |

Requirements:

- Your account must be a reseller account, an account that sells Whatspie devices to its own customers. If you are not sure, add devices in the [Whatspie dashboard](https://app.whatspie.com) instead.
- Your balance must cover the package price.
- You can have only one device on the `BETA` package.

## Request example

```bash
curl -L -X POST 'https://api.whatspie.com/devices' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json; charset=utf-8' \
  -H 'Authorization: Bearer YOUR_API_TOKEN' \
  --data-raw '{
    "package": "STARTUP240K",
    "name": "Customer Service"
  }'
```

## Success response

HTTP `201` (the `status` field in the body is still `200`). The new device has no phone number and is `UNPAIRED` until you connect it with the [QR code](./qr.md):

```json
{
  "status": 200,
  "message": "Device created successfully",
  "data": {
    "id": 2077,
    "phone": null,
    "webhook_url": null,
    "status": "ACTIVE",
    "version": "default",
    "paired_status": "UNPAIRED",
    "device_name_mobile": "Customer Service",
    "created_at": "2026-11-26T03:00:00Z",
    "updated_at": "2026-11-26T03:00:00Z",
    "server": { "name": "ASIA (IDN1)", "status": "ACTIVE" },
    "package": { "code": "STARTUP240K", "name": "Startup" },
    "subscription": { "quote_available": "-1", "quote_used": "0" }
  }
}
```

The response also includes the other device fields; see [Device fields](./list.md#device-fields).

## Error response

Every failure returns `400`. The `message` tells you the cause:

```json
{
  "status": 400,
  "message": "insufficient balance. Required: 240000.00, Available: 0.00",
  "data": null
}
```

| `message` | Cause |
|---|---|
| `you don't have access to create device by API, please contact our support` | The account is not a reseller. |
| `package not found: {code}` | The `package` code does not exist. |
| `insufficient balance. Required: {price}, Available: {balance}` | Your balance does not cover the package price. |
| `BETA package limit exceeded. You can only have 1 device with BETA package` | You already have a `BETA` device. |
| `Failed to create device` | Server-side error. Try again later. |
