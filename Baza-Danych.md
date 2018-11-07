**TABLE User**
* INT id
* TEXT name

***

**TABLE FoodPortion**
* INT id
* DATE date
* INT product_quantity
* TEXT product_json
* INT user_id (FOREIGN KEY)

***

**TABLE UserNeeds**
* INT id
* INT user_id
* DATE start_date
* DATE end_date
* INT energy
* INT protein
* INT carbohydrates
* INT fat