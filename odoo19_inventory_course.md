# Inventory Official Odoo Course

## Chapter 1: Iventory Basics: Receive & Store Stock

### Quizzz No.1

1. What type of document is the source of a receipt of products to your inventory?
    - A Sales Order.
    - A Manufacturing Order.
    - A Quotation.
    - `A Purchase Order.`
2. When receiving products in Odoo, why is it important to correctly set the ‘Destination Location’ on the receipt?
    - To track which vendor sent the shipment
    - `To ensure products are stored in the correct warehouse location`
    - To calculate the total cost of goods received
    - To automatically validate the receipt without further action
3. What key difference does enabling ‘Track Inventory’ on a product form make?
    - `It allows the product’s stock quantities and locations to be tracked`
    - It automatically orders more stock when the product runs low
    - It creates a purchase order for the product whenever it’s sold
    - It prevents the product from being relocated to another storage location

## Chapter 2: Inventory Basics & Outgoing

### Quizzz No.2

1. From the video, why does Stealthy Wood use 2-step delivery?
    - To reduce the number of employees involved in deliveries
    - `Because their picking team is highly efficient at locating products, and the delivery team focuses on verifying, packing, and shipping`
    - To minimize the need for product verification before shipping
    - Because their storage system requires multiple steps to access products
2. What type of document can be the source of a picking or delivery order?
    - `A Sales Order`
    - A Manufacturing Order
    - A Quotation
    - A Purchase Order
3. What does it mean when the ‘Product Availability’ text shows ‘Available’ and is green in Odoo?
    - `Items are available and reserved`
    - Items have already been received
    - Items are expected to arrive in time for the delivery if received today
    - Items are available in the warehouse, but not reserved

## Chapter 3: Basic Warehouse Setup

### Configuring inbound and outbound flows

- Team roles and traceablitiy in the warehouse
- Receipt
  - One  step
  - Two  step
  - Third  step
- Delivery
  - One step
  - Two step
  - Three step
- Get started with configuration

### Receipts

- One Step Receipt: Incoming Shipment from vendor ---> Storage Location (Stock)
- Two Step Receipt: Incoming Shipment from vendor ---> Input Locations (Area) ---> Storage Location (Stock)
- Three Step Receipt: Incoming Shipment from vendor ---> Input Locations (Area) ----> Quality Location (Area) ---> Storage Location (Stock)

Note: More steps mean more validations!!!
Note: U can use Quality Controls Points to trigger checks at any transfer state

### Deliveries

Where's my delivery?

Ex-1: Storage Location ---> Packing Zone ---> Output Location ---> Outgoing Shipment to Customer

- One Step delivery: Storage Location ---> Outgoing Shipment To Customer
- Two Step delivery: Storage Location ---> Output Location  ---> Outgoing Shipment To Customer
- Three Step delivery: Storage Location ---> Packing Location ---> Output Location  ---> Outgoing Shipment To Customer

Tip: We dont need three step deliveries to sort them into packages, use 3rd party carries (UPS, FEDEX connectors)

### Quizzz No.3

1. What do inventory transfers determine in Odoo’s warehouse operations?
    - The number of employees needed in the warehouse
    - `How products move within the warehouse and how shipments are processed`
    - The pricing of products based on warehouse location
    - Which suppliers can send shipments to the warehouse
2. When should you use a three-step receipt for quality checks in Odoo?
    - Only when some products need quality checks
    - `Only when quality checks must happen at a separate inspection location`
    - Always, because quality checks can only be done with three-step receipts
    - Never, because quality checks are only possible with one-step receipts
3. In Odoo’s three-step delivery process, what are the correct steps for moving products?
    - `Pick from storage → Pack into orders → Move to the output area`
    - Perform quality check → Move to picking → Pack into orders
    - Pick from storage → Send to quality check → Move directly to customers
    - Pack into orders → Pick from storage → Move to picking area

## Chapter 4: Warehouses and Locations

Whats make something a location and whats make something a WH?

Location: Where any product can physically be settled (frizzer, shelf, stagin area, customer location)

Warehouse: Full physical building with its own address, like a main storage facility
    WH Areas
    - Inbound docks
    - Staging Area
    - Storage Area
    - Packaging Area
    - Shipping Area
    - Outbound docks

### Configurations

- Storage Locations enabled

Location Notes:

- Each location type helps Odoo understand where products actually are and how they should be handled. Also tell us
where items are coming from: `Customer, Vendor, Transit, Production`
- Odoo only includes product storage in the internal locations and transit locations when calculating inventory valuation
- Customer locations is where products appear after they are sold. Once a product reach this locations is no longer considered in stock
- Transit locations (Physical locations/ WH transits) track goods movements between WH or between differents companys addresses
- Production/Inventory Loss are considered counterpart locations which consume or create stock

Warehouse Notes:

- Each WH must ave a unique address
- A company can have multiple WH defined

### Quizzz No.4

1. A “child location” in Odoo is defined as:
    - A location automatically generated during receipts
    - `A subordinate node under a parent location in the location hierarchy`
    - A location restricted to production orders
    - A location used only for cycle counts
2. Which Location Types are included in Odoo’s inventory valuation calculations?
    - Vendor and Customer
    - Internal and Vendor
    - `Internal and Transit`
    - Production and Inventory Loss
3. Sending items to the Inventory Loss (Scrap) location triggers which system behavior?
    - A manufacturing order is created
    - An automatic vendor bill is generated
    - `A stock move reduces on-hand quantity`
    - The product is transferred back to WH/Stock

## Chapter 5: Warehouses and Locations
