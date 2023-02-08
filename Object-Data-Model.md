# Customer

```
{
   "username" : String,    // UNIQUE, URL-SAFE
   "password" : String,    // Salted, Hashed Password
   "display_name" : String // String
}
```

# Drone

```
{
   "drone_id" : String,    // UNIQUE, URL-SAFE
   "battery" : Int,        // Percent 0 - 100
   "location" : LatLong,   // Custom type representing current map coordinates
   "status" : String,      // Possible values: out_for_delivery, returning_to_store, recharging
   "destination" : ?String // Reference to Order if out for delivery, reference to Store if returning to store, else empty
}
```

# Store

```
{
   "store_id" : String,    // UNIQUE, URL-SAFE
   "password" : String,    // Salted, Hashed Password
   "store_name" : String,  // String
   "location" : LatLong,   // Custom type representing store map coordinates
   "drone_capacity" : Int, // Number of drones that can be hosted at this location
   "donuts_in_stock" : [[String, int]] , // Donut inventory in stock, array of tuple containing donut_ids (reference to Donut objects) and count
   "bank_account" : String // Meta data for receiving payments from customers, format depends on third party API
}
```

# Donut

```
{
   "donut_id" : String,    // UNIQUE, URL-SAFE
   "price" : Decimal,      // Price of the donut
   "image" : Buffer,       // Image of the donut
   "display_name" : String // String
}
```

# Order

```
{
   "customer" : String,    // Reference to Customer object
   "donuts" : [[String, int]] , // Donut in order, array of tuple containing donut_ids (reference to Donut objects) and count
   "location" : LatLong,   // Custom type representing delivery map coordinates
   "order_time" : Date     // Time when order was made
}
```
