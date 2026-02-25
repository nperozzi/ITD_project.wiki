# Tables and fields
* Store(id, name)
* Gateway(id, store_id, status, last_heartbeat_at)
* ShelfLocation(id, store_id, aisle, level)
* Product(id, sku, name, attributes_json, price)
* Tag(id, battery_pct, status, product_id, shelf_location_id)
* TagPayload (id, payload_json)
* Promotion(id, product_id, promo_type, value, start_at, end_at, priority)

> OTHER IDEA: 
> UpdateJob(id, trigger_type, initiated_by, created_at, status)
> DisplayTemplate(id, name, schema_version, layout_json)
> DisplayPayload(id, tag_binding_id, template_id, , checksum, generated_at)
> UpdateTask(id, update_job_id, tag_id, payload_id, attempt, status, sent_at, ack_at, error_code)

# Definitions:
## UpdateJob
Represents one batch update operation.

## UpdateTask
Represents a single tag update inside a job

## AuditEvent
Log of who changed what.