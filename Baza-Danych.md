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
