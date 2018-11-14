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

## Get `/sandwich/UUID`
### Response Body

    {
        "id": "UUID",
        "name": "Smoske",
        "ingredients": "Kaas en Hesp",
        "price": 3.50
    }

## Put `/sandwich/UUID`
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
        "name": "Smoske",
        "breadType": "boterhammekes",
        "mobilePhone": "0487/123456"
        "price": 3.50
    }

### Response Body

    {
        "id": "UUID",
        "name": "Smoske",
        "breadType": "boterhammekes",
        "mobilePhone": "0487/123456"
        "price": 3.50
    }