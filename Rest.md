### User create jeweler - manufacturer, metal, price.

- Method: `POST`
- URL: `https://nenawision.com/shop/jeweler/rings`
- Body: `{"manufacturer":"Greece", "metal":"Steel", "price":"5"}` 
- Response: `{"id":"dcbe51d4-350a-11ee-be56-0242ac120002", "manufacturer":"Greece", "metal":"Steel", "price":"5"}`
- Status: `201: Created`

### User wants to see a info about jeweler.

- Method: `Get`
- URL: `https://nenawision.com/shop/jeweler/rings?id=dcbe51d4-350a-11ee-be56-0242ac120002`
- Body: `-`
- Response: `{"id":"dcbe51d4-350a-11ee-be56-0242ac120002", "manufacturer":"Greece", "metal":"Steel", "price":"5"}`
- Status: `200: OK`


### User wants to update info about yourself.

- Method: `PUT`
- URL: `https://nenawision.com/account/users?id=74f31c34-350e-11ee-be56-0242ac120002`
- Body: `{"age":"23", "name":"Oleh"}`
- Response: `{"id":"74f31c34-350e-11ee-be56-0242ac120002", "email":"oleh@icloud.com", "name":"Oleh", "surname":"Prodius", "age":"23"}`
- Status: `200: OK`

### User wants deleted jeweler.

- Method: `DELETE`
- URL: `https://nenawision.com/shop/jeweler/rings?id=dcbe51d4-350a-11ee-be56-0242ac120002`
- Body: `-`
- Response: `-`
- Status: `200: OK`

### User wants see all jeweler, but have error server.

- Method: `GET`
- URL: `https://nenawision.com/shop/jeweler/rings`
- Body: `-`
- Response: `-`
- Status: `500: Internal Server Error`

### User wants to update info about yourself, but have error unauthorized.

- Method: `PUT`
- URL: `https://nenawision.com/account/users?id=74f31c34-350e-11ee-be56-0242ac120002`
- Body: `{"age":"19", "name":"Alex"}`
- Response: `-`
- Status: `401: Unauthorized `

![little joke](https://github.com/Massaelis/Test/assets/116454472/450311fe-8219-49a8-93db-a0c6d3e9ba4d)
