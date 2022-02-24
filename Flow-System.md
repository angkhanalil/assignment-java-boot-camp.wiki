#### 1. login ด้วย username: abc@gmail.com password: 1234

| Method  | URL  | Description | Input | Output |
|-------------| ------------- | ------------- | ------------- | ------------- |
GET| /customer/SignIn  | SignIn with Email |[RequestSignIn](#RequestSignIn)||

RequestSignIn
`{
   "email":"abc@gmail.com",
   "password" :"123"
}`
#### 2. การค้นหา Product  

Product ประกอบด้วย 
 

 > ##### ค้นหา Product ด้วย Keyword :   **Adidas**

| Method  | URL  | Description | Input | Output |
|-------------| ------------- | ------------- | ------------- | ------------- |
GET| /product/productname/Adidas | Search by Name | "Adidas"||

 >  ##### Show Product Detail ด้วย Id :   **1**

| Method  | URL  | Description | Input | Output |
|-------------| ------------- | ------------- | ------------- | ------------- |
GET| /product/1| Show Product Details | 1 ||

#### 3. Add to Cart

  