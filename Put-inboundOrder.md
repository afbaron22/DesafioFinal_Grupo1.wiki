![image](https://user-images.githubusercontent.com/82905697/121894011-40667b80-cce4-11eb-9f1d-ca639ff0b2f2.png)
## Body of request
```
{
    "inboundOrder":{
        "orderNumber": 1,
        "orderDate": "2020-06-11",
        "section": {
            "sectionCode": "FF",
            "warehouseCode": "2"
        },
        "batchStock": [
            {
                "batchNumber": "3",
                "productId": "2",
                "currentTemperature": 23,
                "minimunTemperature": 17,
                "initialQuantity": 20,
                "currentQuantity": 10,
                "manufacturingDate": "2018-02-27",
                "manufacturingTime": "2018-02-27 18:14:01",
                "dueDate": "2023-07-07"
            },
            {
                "batchNumber": "2",
                "productId": "2",
                "currentTemperature": 23,
                "minimunTemperature": 1,
                "initialQuantity": 5,
                "currentQuantity": 5,
                "manufacturingDate": "2021-06-10",
                "manufacturingTime": "2018-02-27 18:14:01",
                "dueDate": "2021-07-07"
            }
        ]
    }
}