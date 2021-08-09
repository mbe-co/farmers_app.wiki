### User
- **email**:_string_
- **password**:_string_
- **confirm_password**:_string_
- **name**:_string_
- **role**:_integer_ (admin, operator)

### Customer
- ~~**login**:_string_~~
- **email**:_string_
- **password**:_string_
- **confirm_password**:_string_
- **name**:_string_
- **phone**:_string_
- **status**:_integer_ (active, inactive, blocked)
- ~~**fidelity**:_integer_ (never_bought, new, variable, high_fidelity)~~
- ~~**authorization**:_integer_ (regular, admin, operator)~~

### Address
- **street**:_string_
- **number**:_string_
- **complement**:_string_
- **neighborhood**:_string_
- **city**:_string_
- **state**:_string_
- **cep**:_string_
- **customer**:_references_

### Category
- **name**:_string_
- index :name, unique: true

### Product
- **name**:_string_
- **category**:_references_
- **status**:_integer_
- index :name, unique: true

### Order
- **customer**:_references_
- **date**:_date_
- **due_date**:_date_
- **status**:_integer_ (confirmed, payed, delivered)
- **price_products**:_decimal{14,2}_
- **delivery_tax**:_decimal{14,2}_
- **total**:_decimal{14,2}_

### OrderProduct
- **order**:_references_
- **product**:_references_
- **quantity**:_integer_
- **price**:_decimal{14,2}_

