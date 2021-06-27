### Custumer/User
- **login**:_string_
- **password**:_string_
- **confirm_password**:_string_
- **name**:_string_
- **email**:_string_
- **phone**:_string_
- **address**:_references_
- **status**:_integer_ (active, inactive, blocked)
- **fidelity**:_integer_ (never_bought, new, variable, high_fidelity)
- **type**:_integer_ (regular, admin, deliver)
- **avatar** (porém heroku não permite ActiveStorage)

### Address
- **street**:_string_
- **number**:_string_
- **complement**:_string_
- **neighborhood**:_string_
- **city**:_string_
- **state**:_string_
- **cep**:_string_

### Category
- **name**:_string_

### Product
- **name**:_string_
- **category**:_references_
- **status**:_integer_

### Order
- **custumer**:_references_
- **date**:_datetime_
- **due_date**:_datetime_
- **status**:_integer_ (confirmed, payed, delivered)
- **product**:_references_  <----- tive dúvidas nesse nxn

### OrderProduct
- **order**:_references_
- **product**:_references_
- **quantity**:_integer_
- **price**:_decimal{14,2}_

