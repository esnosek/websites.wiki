**TABLE User**
* INT id
* TEXT name

***

**TABLE FoodPortion**
* INT id
* INT user_id (FOREIGN KEY)
* DATE date
* INT product_quantity
* TEXT product_json (lub elasticsearch product id)

***

**TABLE UserNeeds**
* INT id
* INT user_id (FOREIGN KEY)
* DATE start_date
* DATE end_date
* INT energy
* INT protein
* INT carbohydrates
* INT fat