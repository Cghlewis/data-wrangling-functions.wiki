These functions cover two scenarios.

1. You have a column that contains multiple delimited values and you want to split those into multiple columns.
2. You have a column that contains multiple delimited values and you want to split those into multiple rows.

Imagine you collect data on pizza toppings and you received data such as this.

|Name          |  Toppings                                      |
|--------------|------------------------------------------------|
|Dan             | anchovies, tomatoes, garlic                            |
|Crystal             | sausage, red peppers                    |
|Fox             | cheese  |

1. You can split Toppings into columns (wide data)

|Name          |  Topping1             | Topping2  |  Topping3   |
|--------------|-----------------------|-----------|-------------|
|Dan             | anchovies           |tomatoes   |garlic       |
|Crystal         | sausage             |red peppers|             |
|Fox             | cheese              |           |             |

2. Or you can split Toppings into rows (long data)

|Name          |  Toppings            |
|--------------|-----------------------|
|Dan            | anchovies           |
|Dan            |tomatoes             |
|Dan            |garlic               |
|Crystal        | sausage             |
|Crystal        |red peppers          |   
|Fox            | cheese              |

