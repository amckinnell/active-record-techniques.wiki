### Original:

```ruby
trailer = OutboundTrailer.find(trailer_id)
shipment_ids = trailer.shipments.map(&:id)
UnitShipment.where(shipment_id: shipment_ids).count
```

```sql
SELECT "outbound_trailers".* FROM "outbound_trailers" WHERE "outbound_trailers"."id" = $1 LIMIT 1
SELECT "shipments".* FROM "shipments" WHERE "shipments"."outbound_trailer_id" = $1
SELECT COUNT(*) FROM "unit_shipments" WHERE "unit_shipments"."shipment_id" IN (...)
```

### Improved:

```ruby
shipment_ids = Shipment.where(outbound_trailer_id: trailer_id).map(&:id)
UnitShipment.where(shipment_id: shipment_ids).count
```

```sql
SELECT "shipments".* FROM "shipments" WHERE "shipments"."outbound_trailer_id" = $1
SELECT COUNT(*) FROM "unit_shipments" WHERE "unit_shipments"."shipment_id" IN (...)
```

### Improved:

```ruby
shipment_ids = Shipment.where(outbound_trailer_id: trailer_id).pluck(:id)
UnitShipment.where(shipment_id: shipment_ids).count
```

```sql
SELECT "shipments"."id" FROM "shipments" WHERE "shipments"."outbound_trailer_id" = $1
SELECT COUNT(*) FROM "unit_shipments" WHERE "unit_shipments"."shipment_id" IN (...)
```

### Improved:

```ruby
shipment_ids = Shipment.where(outbound_trailer_id: trailer_id)
UnitShipment.where(shipment_id: shipment_ids).count
```

```sql
SELECT COUNT(*) FROM "unit_shipments" WHERE "unit_shipments"."shipment_id" IN (
  SELECT "shipments"."id" FROM "shipments" WHERE "shipments"."outbound_trailer_id" = $1
)
```
