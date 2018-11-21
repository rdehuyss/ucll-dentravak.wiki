# Sandwiches

## Post `/sandwiches`
### Request Body

    {
        "name": "Smoske",
        "ingredients": "Kaas en Hesp",
        "price": 3.50
    }

### Response Body

    {
        "id": "UUID",
        "name": "Smoske",
        "ingredients": "Kaas en Hesp",
        "price": 3.50
    }

## Get `/sandwiches`
### Response Body

    [
        {
            "id": "a UUID",
            "name": "Smoske",
            "ingredients": "Kaas en Hesp",
            "price": 3.50
        },
        {
            "id": "a UUID",
            "name": "Gezond",
            "ingredients": "Groentjes",
            "price": 4.00
        }
    ]

## Get `/sandwiches/UUID`
### Response Body

    {
        "id": "UUID",
        "name": "Smoske",
        "ingredients": "Kaas en Hesp",
        "price": 3.50
    }

## Put `/sandwiches/UUID`
### Request Body

    {
        "id": "UUID",
        "name": "Smoske",
        "ingredients": "Kaas en Hesp",
        "price": 3.50
    }

### Response Body

    {
        "id": "UUID",
        "name": "Smoske",
        "ingredients": "Kaas en Hesp",
        "price": 3.50
    }


# SandwichOrder
## Post `/orders`
### Request Body

    {
        "sandwichId": "the sandwich UUID",
        "name": "Smoske",
        "breadType": "BOTERHAMMEKES",
        "price": 3.5,
        "mobilePhoneNumber": "0487\/123456"
    }

### Response Body

    {
        "id": "a UUID",
        "sandwichId": "the sandwich UUID",
        "name": "Smoske",
        "breadType": "BOTERHAMMEKES",
        "creationDate": "2018-11-14T14:33:24.872",
        "price": 3.5,
        "mobilePhoneNumber": "0487\/123456"
    }

## GET `/orders?date=2018-11-14`
Returns only the orders of 14 november 2018
### Response Body

    [
        {
            "id": "a UUID",
            "sandwichId": "the sandwich UUID",
            "name": "Smoske",
            "breadType": "BOTERHAMMEKES",
            "creationDate": "2018-11-14T14:33:24.872",
            "price": 3.5,
            "mobilePhoneNumber": "0487\/123456"
        }
    ]

