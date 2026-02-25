# Tables and fields
* Store(id, name)
* Gateway(id, store_id, status, last_heartbeat_at)
* ShelfLocation(id, store_id, aisle, level)
* Product(id, sku, name, attributes_json)
* Price(id, product_id, currency, amount, valid_from, valid_to)
* Tag(id, mac_address, battery_pct, fw_version, status)
* TagBinding(id, tag_id, product_id, shelf_location_id, active_from, active_to)
* DisplayTemplate(id, name, schema_version, layout_json)
* DisplayPayload(id, tag_binding_id, template_id, payload_json, checksum, generated_at)
* UpdateJob(id, trigger_type, initiated_by, created_at, status)
* UpdateTask(id, update_job_id, tag_id, payload_id, attempt, status, sent_at, ack_at, error_code)
* AuditEvent(id, actor, action, entity_type, entity_id, before_json, after_json, created_at)

> OTHER IDEA: Promotion(id, product_id, promo_type, value, start_at, end_at, priority)

# Definitions:
## UpdateJob
Represents one batch update operation.

## UpdateTask
Represents a single tag update inside a job

## AuditEvent
Log of who changed what.