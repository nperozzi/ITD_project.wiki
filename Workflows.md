# Product update (ex. price update)
> 1) **[Employee]** System Admin updates a price in the frontend.
> 1) **[Backend]** updates product in DB and sends payload
> > * Validates product update according to rules.
> > * Stores update in DB
> > * Creates payload and stores in DB
> > * Sends payload to gateway
> 1) **[Gateway]** Gateway forwards payload to the tag
> > * Validates payload
> > * Forwards payload to tag.
> 1) **[Tag]** Tag receives payload
> > * Validates payload
> > * Sends acknowledgement
> > * Displays data.
> 1) **[Gateway]** Gateway forwards acknowledgement to Backend.
> 1) **[Backend]** Backend stores acknowledgement.

# Assignment (Assigning a product to tags)
> 1) **[Employee]** The employee gets tasked with installing several tags on shelves. Take with him/her a barcode scanner connected to a laptop and a bag of tags. Logs into the frontend and accesses the "provisioning" section. Goes to a location, fills the shelf with product 1. Takes a tag and turns it on. Scans the QR/bar code on the tag, and the frontend fills up the tag_id field. Scans the bar code on one unit of product 1, and the frontend fills up the product_id field. Scans the shelf QR/bar code, and the frontend fills up the shelf_id. Presses "Complete".
> 1) **[Backend]** Assigns product to tag
> > * Assignes a product_id to a tag.
> > * Creates a payload and stores it in the DB.
> > * Sends the payload.
> > * Creates payload and stores in DB
> > * Sends payload to gateway
> 1) **[Gateway]** Gateway forwards payload to the tag
> > * Validates payload
> > * Forwards payload to tag.
> 1) **[Tag]** Tag receives payload
> > * Validates payload
> > * Sends acknowledgement
> > * Displays data.
> 1) **[Gateway]** Gateway forwards acknowledgementto Backend.
> 1) **[Backend]** Backend stores acknowledgement.

# Tag Advertising
> 1) **[Tag]** Every approx. 1 min, the tag publishes a package
> > The packet can have:
> > * tag_id
> > * battery_level
> > * status
> > * signal_strength
> 1) **[Gateway]** Gateway forwards payload to the tag
> > * Validates payload
> > * Forwards payload to tag.
> 1) **[Backend]**
> > * Validates payload
> > * If tag is not registered -> reject payload.
> > * If tag exists & status = online -> updates batterly_level in DB
> > * If tag exists & status = offline ->
> > > * Sends the last recorded payload for that tag.
> > > * updates battery level in DB

# Tag Removal
> 1) **[Employee]** Logs in and deletes tag.
> 1) **[Backend]** unassigns product from tag
> 1) **[Backend]** send payload to tag saying status "unassigned."
> 1) **[Gateway]** Gateway forwards payload to the tag
> 1) **[Tag]** Tag receives payload
> > * Validates payload
> > * Sends acknowledgement
> > * Displays data.
> 1) **[Gateway]** Gateway forwards acknowledgementto Backend.
> 1) **[Backend]** Backend stores acknowledgement.

# Exception flow
> 1) **[Gateway]** Gateway sends an update to the tag.
> 1) **[Tag]** Tag does not send an acknowledgement.
> 1) **[Gateway]** Gateway retries 5 times, and the tag does not respond.
> 1) **[Gateway]** Gateway sends an error message to the backend in `esl/event/price_fail`
> 1) **[Backend]** Backend stores tag status as "FAIL".
