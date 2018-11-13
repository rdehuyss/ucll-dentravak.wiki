# Sandwiches

## Post `/sandwich`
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
