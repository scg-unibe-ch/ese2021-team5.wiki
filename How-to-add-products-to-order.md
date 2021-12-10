assuming there exist products with id 1 and 2. And a user with id 1. 

then we `POST` to `order/` : 



`{`

    `"purchase":  [ 1 , 2],`

    `"userId": 1`

`}`


This will create an order with the correct relations.

so when we later `GET` from `order/` OR `order/:id`, we get for instance:



`{`

    `"orderId": 10,`

    `"statusId": 0,`

    `"userId": 4,`

    `"paymentMethod": null,`

    `"buyerName": null,`

    `"deliveryAddress": null,`

    `"createdAt": "2021-12-10T09:16:05.401Z",`

    `"updatedAt": "2021-12-10T09:16:05.401Z",`

    `"buyer": {`

        `"userId": 1,`

        `"userName": "Nora",`

        `"password": "b2$M8O2XBHgraXrEoB8MI3aGO1iTQLyWiAzkbslk89skPUqI9jnwIjM6",`

        `"admin": false,`

        `"street": null,`

        `"city": null,`

        `"firstName": null,`

        `"lastName": null,`

        `"email": "nora@email.com",`

        `"plz": null,`

        `"phoneNumber": null,`

        `"birthday": null,`

        `"createdAt": "2021-12-05T20:08:34.633Z",`

        `"updatedAt": "2021-12-05T20:08:34.633Z"`

    `},`

    `"purchase": [`

        `{`

            `"productId": 1,`


            `"categoryId": null,`

            `"title": "TV",`

            `"description": null,`

            `"imageUri": null,`

            `"price": 1,`

            `"createdAt": "2021-12-05T20:11:54.191Z",`

            `"updatedAt": "2021-12-05T20:11:54.191Z",`

            `"ProductOrders": {`

                `"productOrdersId": 15,`

                `"orderId": 10,`

                `"productId": 1,`

                `"createdAt": "2021-12-10T09:16:05.536Z",`

                `"updatedAt": "2021-12-10T09:16:05.536Z"`

            `}`

        `},`

        `{`

            `"productId": 2,`

            `"categoryId": null,`

            `"title": "saxophone",`

            `"description": null,`

            `"imageUri": null,`

            `"price": 3,`

            `"createdAt": "2021-12-05T20:11:56.831Z",`

            `"updatedAt": "2021-12-05T20:11:56.831Z",`

            `"ProductOrders": {`

                `"productOrdersId": 16,`

                `"orderId": 10,`

                `"productId": 2,`

                `"createdAt": "2021-12-10T09:16:05.540Z",`

                `"updatedAt": "2021-12-10T09:16:05.540Z"`


            `}`

        `}`

    `]`

`}`

-------

### Little remark

Note however that at the time of writing the exact same orde is creatd if an unknown product is added. So assuming product with id 33 doesn't exist.


`{`

    `"purchase":  [ 1 , 2, 33],`

    `"userId": 1`

`}`


will **not** throw an error. it will create an order identical to the one above.

sadly i just couldn't implement that feature.