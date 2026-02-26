This document defines the MQTT topic and payload for the ESL system.

* `command`: "Do this now"
* `event`: "This happend"

# 1. Conventions
- Transport: MQTT over TCP in Docker Compose.
- Payload format: JSON UTF-8.
- Time format: ISO 8601 UTC (`YYYY-MM-DDTHH:mm:ssZ`).
- IDs are case-sensitive strings.
- Currency uses ISO 4217 code (example: `USD`).
- `trace_id` must be copied across all events belonging to the same flow.

# 2. Topics Map
## 2.1 `esl/command/price_update`
- Publisher: Backend
- Subscriber: Gateway
- Purpose: Request a price update for a specific tag.

## 2.2 `esl/event/price_ack`
- Publisher: Gateway
- Subscriber: Backend
- Purpose: Confirm a price update succeeded at a specific tag.

## 2.3 `esl/event/price_fail`
- Publisher: Gateway
- Subscriber: Backend
- Purpose: Report a failed price update after retries/exceptions.

## 2.4 `esl/event/battery_report`
- Publisher: Gateway
- Subscriber: Backend
- Purpose: Report battery percentage estimate for a tag.

## 2.5 `esl/event/device_status`
- Publisher: Gateway
- Subscriber: Backend
- Purpose: Report online/offline status for gateway or tag.

# 3. Payload Schemas
## 3.1 Price Update Command (`esl/command/price_update`)

```json
{
  "trace_id": "5db6d95a-4fd6-4e0b-9084-6252ad2bbf2a",
  "timestamp": "2026-02-23T18:10:00Z",
  "gateway_id": "gw-01",
  "tag_id": "tag-101",
  "sku": "SKU-123",
  "price": 12.99,
  "currency": "USD",
  "version": 3
}
```

### Fields:
- `trace_id` (string): Correlates command and all resulting events.
- `timestamp` (string): Command creation time in UTC.
- `gateway_id` (string): Target gateway that should handle BLE write.
- `tag_id` (string): Target ESL tag.
- `sku` (string): Product identifier displayed by tag.
- `price` (number): New numeric price, greater than or equal to `0`.
- `currency` (string): ISO 4217 currency code.
- `version` (integer): Monotonic command version per tag.

### Validation rules:
- Reject if any required field is missing.
- Reject if `price < 0`.
- Reject if `version` is not an integer.

### 3.2 Price Success Event (`esl/event/price_ack`)

```json
{
  "trace_id": "5db6d95a-4fd6-4e0b-9084-6252ad2bbf2a",
  "timestamp": "2026-02-23T18:10:02Z",
  "gateway_id": "gw-01",
  "tag_id": "tag-101",
  "version": 3,
  "latency_ms": 1850
}
```

### Fields:
- `trace_id` (string)
- `timestamp` (string)
- `gateway_id` (string)
- `tag_id` (string)
- `version` (integer)
- `latency_ms` (integer): End-to-end elapsed time from command receipt to tag ACK.

## 3.3 Price Failure Event (`esl/event/price_fail`)

```json
{
  "trace_id": "5db6d95a-4fd6-4e0b-9084-6252ad2bbf2a",
  "timestamp": "2026-02-23T18:10:07Z",
  "gateway_id": "gw-01",
  "tag_id": "tag-101",
  "version": 3,
  "reason": "tag_offline_after_5_retries"
}
```

### Fields:
- `trace_id` (string)
- `timestamp` (string)
- `gateway_id` (string)
- `tag_id` (string)
- `version` (integer)
- `reason` (string): Stable failure code (see section 7).

## 3.4 Battery Report Event (`esl/event/battery_report`)

```json
{
  "trace_id": "8c4f4188-7f6c-4613-9b7f-c46b3bdb58f1",
  "timestamp": "2026-02-23T18:11:00Z",
  "gateway_id": "gw-01",
  "tag_id": "tag-101",
  "battery_percent": 78
}
```

### Fields:
- `trace_id` (string): Can be unique per report cycle.
- `timestamp` (string)
- `gateway_id` (string)
- `tag_id` (string)
- `battery_percent` (integer): Value in range `0..100`.

###  Validation rules:
- Reject if `battery_percent` is outside `0..100`.

## 3.5 Device Status Event (`esl/event/device_status`)

```json
{
  "trace_id": "2b755312-c0f9-444f-80d4-5d67ab0bf18e",
  "timestamp": "2026-02-23T18:11:05Z",
  "gateway_id": "gw-01",
  "device_type": "tag",
  "device_id": "tag-101",
  "status": "offline",
}
```

### Fields:
- `trace_id` (string)
- `timestamp` (string)
- `gateway_id` (string, required for tag status; optional for gateway self-status)
- `device_type` (string): `gateway` or `tag`.
- `device_id` (string)
- `status` (string): `online` or `offline`.