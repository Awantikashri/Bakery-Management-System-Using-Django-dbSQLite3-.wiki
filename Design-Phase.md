# 2.1 Normalization
## Identified Functional Dependencies and Keys:
R1: Order

`Order_id → { Order_amount, Order_date, Delivery_mode,C_id, E_id,Delivery_id }`
* As all the attributes of the entity are individual or atomic values the entity is already said to be in 1NF
* The above entity is in 2NF, because there are no multiple key attributes, so there is no need to check whether any of the non key attributes depend partially on the key attributes of the entity
* Conclusion: Is In 2NF Form
***

R2: Bill

`Bill_id → { Order_id,Bill_amount,Discount_id,payment_mode,extra_charges,balance}`
* As all the attributes of the entity are individual or atomic values the entity is already said to be in 1NF
* The above entity is in 2NF, because there are no multiple key attributes, so there is no need to check whether any of the non key attributes depend partially on the key attributes of the entity
* Conclusion: Is In 2NF Form
***

R3: Customer

`C_id → {C_Phone, C_Fname, C_Lname,C_Address}`
`C_phone → { C_id,C_Fname, C_Lname,C_Address }`

* As all the attributes of the entity are individual or atomic values the entity is already said to be in 1NF
* The above entity is in 2NF, because there are no multiple key attributes, so there is no need to check whether any of the non key attributes depend partially on the key attributes of the entity
* Conclusion: Is In 2NF Form
***

R4: Employee

`E_id → { E_phone,E_name,E_address}`
`E_Phone → { E_id,E_name,E_address}`

* As all the attributes of the entity are individual or atomic values the entity is already said to be in 1NF
* The above entity is in 2NF, because there are no multiple key attributes, so there is no need to check whether any of the non key attributes depend partially on the key attributes of the entity
* Conclusion: Is In 2NF Form
***

R5 : Supplier

`S_id → { S_name, S_address , S_phone}`
`S_Phone → { S_id, S_name, S_address }`

* As all the attributes of the entity are individual or atomic values the entity is already said to be in 1NF
* The above entity is in 2NF, because there are no multiple key attributes, so there is no need to check whether any of the non key attributes depend partially on the key attributes of the entity
* Conclusion: Is In 2NF Form
***

R6 : Discount

`d_id → { discount%,D_name }`

* As all the attributes of the entity are individual or atomic values the entity is already said to be in 1NF
* The above entity is in 2NF, because there are no multiple key attributes, so there is no need to check whether any of the non key attributes dependpartially on the key attributes of the entity
* Conclusion: Is In 2NF Form
***

R7: Product

`P_id → { P_name, P_price, P_descp, d_id}`
`P_name → { P_price, P_descp }`

* As all the attributes of the entity are individual or atomic values the entity is already said to be in 1NF
* The above entity is in 2NF, because there are no multiple key attributes, so there is no need to check whether any of the non key attributes depend partially on the key attributes of the entity
* Conclusion: Is In 2NF Form
* Normalising it to 3NF, we get
`R7(1) Product: { P_id, P_name, d_id }`
`R7(2) Product_type: { P_name, P_price, P_descp }`
***

R8: Item

`Item_id → item_name`

* As all the attributes of the entity are individual or atomic values the entity is already said to be in 1NF
* Conclusion: Is In 1NF Form
***

R9: Home_delivery

`deliv_id→ { delivery_address , deliv_date,deliv_time,order_id}`

* As all the attributes of the entity are individual or atomic values the entity is already said to be in 1NF
* The above entity is in 2NF, because there are no multiple key attributes, so there is no need to check whether any of the non key attributes dependpartially on the key attributes of the entity
* Conclusion: Is In 2NF Form
***

R10: Order_List

`{order_id,p_id} → {no_of_product,exp_date}`
`{p_id,no_of_product} → cost`

* As all the attributes of the entity are individual or atomic values the entity is already said to be in 1NF
* The above entity is in 2NF, because there are no multiple key attributes, so there is no need to check whether any of the non key attributes dependpartially on the key attributes of the entity
* Conclusion: Is In 2NF Form
* Normalising it to 3NF, we get
`R10(1)Order_List : {order_id,p_id,exp_date,no_of_product}`
`R10(2)Product_Cost : {p_id,no_of_product,cost}`
***

R11: Invoice

`invoice_id → {amount, invoice_num, e_id}`

* As all the attributes of the entity are individual or atomic values the entity is already said to be in 1NF
* The above entity is in 2NF, because there are no multiple key attributes, so there is no need to check whether any of the non key attributes dependpartially on the key attributes of the entity
* Conclusion: Is In 2NF Form
***

R12:Product_Ingridient

`{p_id,item_id} → {unit,quantity}`

* As all the attributes of the entity are individual or atomic values the entity is already said to be in 1NF
* The above entity is in 2NF, because there are no multiple key attributes, so there is no need to check whether any of the non key attributes dependpartially on the key attributes of the entity
* Conclusion: Is In 2NF Form

# Optimised Normalised Schema
* Most of the entities such as patients, Bill_records, Medicines, Batches, Suppliers and Doctors have only one primary key, and hence as all the attributes are already atomic values, they are in 1NF. 
* As the entries are now optimal and there is only one functional dependency, and no multiple key, the entities are also in further normalised forms. 
* The other two entities are bill details and batch details, have all their attributes which are atomic values and hence it is in 1NF
* Now as the above entities have two primary keys, to check if they are in 2NF, we need to check if the partial keys determine the attributes and hence as we have multiple functional dependencies, they do, so altering the table has to be done and hence, We obtain 2NF.
* We Keep the normalised schema as the redundancy is reduced, as compared to the previous table.

# 2.3 User Interface Design