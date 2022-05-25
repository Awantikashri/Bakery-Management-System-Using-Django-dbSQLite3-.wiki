## Problem Description:
● Client has handwritten records of purchases madeduring calls and screenshots of text messages
● These are difficult to access or search.
● Miscommunication among employees leads to confusion in orders.
● It’s difficult to track the orders given to the supplier.
● There is no means to check sales records
## Requirements
### Issues :
● No proper maintenance of orders taken
● Re-entering details of customer who have historyof purchase (No record for customer is made)
● Difficulty in keeping track of purchase date, anddelivery date of orders as well as the pending
orders.
● No maintenance of orders from suppliers.(Keeping just receipt of orders)
● No records about which employee took which particular order
● Hand-written receipt given to customer or sometimes no receipt given if the order is made via
call/messages
● Difficulty in tracking orders given to supplier
## Application functionality specifications:
### Sales Management :
● Allows users to view all the products offered by the bakery with description.
● Stores details of customerwho make purchase
● Allows users to select product(s) from the menu and create an order for the customer.
● Allows users to print the bill of the order for the customer.
● Allows users to add Home-Delivery details.
● Allows users to keep track of free products distributed.
● Shows reports regarding day’s sales.
● Shows most popular products to manage products

### Product Management
● Allows users to add/modify the product details e.g updating discount,price etc.
● Stores all invoice details received by suppliers.
● Stores supplier Information.

***

## 1.1 Entities that we need in Database:
1. Employee
- employee id
- employee name
- employee contact number
- employee address
- employee salary
- Designation
2. Customer
- Customer name
- Customer id
- Customer phone number
- Customer address
3. Product
- Product name
- Price
- Product ID
- Product Description
4. Purchase Order
- Order ID
- Order Amount
- Order date
- Delivery mode
- Feedback
5. Discount
- Discount ID
- Discount Name
- Discount %
6. Home Delivery
- Date of the delivery
- Delivery Id
- Time
- Delivery address
- Delivery Instruction
7. Bill
- Bill ID
- Bill Amount
- Bill Date
- Balance
- Payment Mode
- Extra charges
8. Supplier
- Supplier name
- Supplier phone
- Supplier ID
- Supplier address
9. Invoice
- Invoice number
- Order date
- Receive date
- Amount
10.Item
- Item ID
- Item name

***

Relationship between entities and Cardinalities:
Customer gives Order ( 1:N)
HomeDelivery is associated to Order (1:1)
Order has Bill (1:N)
Order has Product (M:N)
Bill has discount (N:1)
Discount is given to Product (1:N)
Product is made of Item (M:N)
Employee takes Order (1:N)
Employee receives Invoice (1:N)
Invoice has Item (M:N)
***
1.2 Entity-Relationship Diagram illustrating the information we have identified :
***

1.3 ER to Relation Mapping illustrating the information we have identified in
Optimal ER Diagram:
