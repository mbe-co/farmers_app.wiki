###Custumer/User
- login:string
- password:string
- confirm_password:string
- name:string
- email:string
- phone:string
- address:references
- status:integer (active, inactive, blocked)
- fidelity:integer (never_bought, new, variable, high_fidelity)
- type:integer (regular, admin, deliver)
- avatar (porém heroku não permite ActiveStorage)

###Product
- name:string
- category:references
- status:integer

###Order
- custumer:references
- date:datetime
- due_date:datetime
- status:integer (confirmed, payed, delivered)
- product:references.  <----- tive dúvidas nesse nxn

###OrderProduct
- order:references
- product:references
- quantity:integer
- price:decimal{14,2}

