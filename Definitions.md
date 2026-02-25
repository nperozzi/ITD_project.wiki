This wiki aims to share a joint picture of how things should look.

# Flows:
### Price update flow
1) System Admin updates a price in the frontend.
2) Backend validates the price according to rules.
3) Backend sends price update to the gateway
4) According to gateway latency(schedule), gateway sends update to tag.
5) Tag gets updated and sends an acknowledgement to the gateway.
8) Gateway forwards confirmation to the backend.
9) Backend stores confirmation.

### Provisioning flow
1) The employee gets tasked with installing several tags on shelves. Take with him/her a barcode scanner connected to a laptop and a bag of tags.
2) Logs into the frontend and accesses the "provisioning" section.
3) Goes to a location, fills the shelf with product 1.
4) Takes a tag and turns it on.
5) Scans the QR/bar code on the tag, and the frontend fills up the tag_id field.
6) Scans the bar code on one unit of product 1, and the frontend fills up the product_id field.
7) Scans the shelf QR/bar code, and the frontend fills up the shelf_id.
8) Presses "Complete". Tag, product, and shelf are bound. The tag displays information.
9) Repeat steps 2 to 8.

### Exception flow
1) Gateway sends update to the tag.
2) Tag does not send an acknowledgement.
3) Gateway retries 10 times and tag does not respond.
4) Gateway sends an error message to the backend.
5) Backend stores tag status as "FAIL".

> OTHER IDEA:
> Promo flow <br>
> Promo starts/ends by schedule or event trigger.

# Minimal Viable Product (MVP)
1) Database stores: stores, aisles, shelves, products, gateways, tags.
2) Push real-time and scheduled updates.
3) Confirm delivery status per tag.
4) Keep a trail record (who/what/when). System logs.
5) Role-based access (admin, manager, operator).
6) Basic dashboards: Table with the tags, the product bound, and battery status.