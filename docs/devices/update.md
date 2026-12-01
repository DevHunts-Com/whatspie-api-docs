---
title: Update device
description: Change a device's name or webhook URL with PUT /devices/{id}.
---

# Update device

Change a device's name or webhook URL.

```
PUT https://api.whatspie.com/devices/{id}
```

Send your API token in the `Authorization: Bearer YOUR_API_TOKEN` header. See [Authentication](../authentication.md).

`{id}` is the numeric device `id` from [List devices](./list.md), not the phone number. The phone number goes in the `device` field when you send messages.

## Request

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | No | Device name, as shown in the dashboard. Up to 191 characters. An empty string clears it. |
| `webhook_url` | string | No | URL that receives [webhooks](../webhooks.md). Must start with `http://` or `https://`. An empty string removes the webhook. |

Send at least one of the two. Fields you leave out keep their current value.

The device's phone number and status cannot be changed. The phone number is set when the device is paired, and the status follows your package. A request that includes `phone` or `status` is rejected with `400`.

When you change the webhook URL, Whatspie asks the device to reload its settings. A connected device sends webhooks to the new URL right away. A disconnected device uses the new URL once it connects again.

## Request examples

### Change the webhook URL

```bash
curl -X PUT 'https://api.whatspie.com/devices/5' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_API_TOKEN' \
  -d '{ "webhook_url": "https://your-webhook-url.com/whatspie" }'
```

### Remove the webhook

```bash
curl -X PUT 'https://api.whatspie.com/devices/5' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_API_TOKEN' \
  -d '{ "webhook_url": "" }'
```

### Rename the device

```bash
curl -X PUT 'https://api.whatspie.com/devices/5' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_API_TOKEN' \
  -d '{ "name": "Customer support" }'
```

## Response

A successful request returns `200`:

```json
{
  "status": 200,
  "message": "Device updated successfully",
  "data": null
}
```

To see the new values, call [Get device](./get.md) or [List devices](./list.md). The name is in `device_name_mobile`.

## Errors

| HTTP status | `message` | Cause |
|---|---|---|
| `400` | `phone and status cannot be updated; send name and/or webhook_url` | The request includes `phone` or `status`. |
| `400` | `webhook_url must be an http or https URL, or empty to remove it` | `webhook_url` is not an `http://` or `https://` URL. |
| `400` | `name must be at most 191 characters` | `name` is too long. |
| `400` | `nothing to update: send name and/or webhook_url` | The body has neither `name` nor `webhook_url`. |
| `400` | `Invalid device ID` | `{id}` is not a number. |
| `400` | `Invalid request body: ...` | The body is not valid JSON. |
| `400` | `Failed to update device` | No device with this `id` on your account, or the update could not be saved. |
| `403` | `Missing Authorization header`, `Missing token in Authorization header`, `Invalid Authentication Token` | Token problem. See [Authentication](../authentication.md#errors). |
