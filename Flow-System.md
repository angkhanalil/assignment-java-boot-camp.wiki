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
| Product Id | Product Name | price | brand | 
|-------------| ------------- | ------------- | ------------- |  
| 1 | Product Name | price | brand |

 > ##### ค้นหา Product ด้วย Keyword :   **AAA**

| Method  | URL  | Description | Input | Output |
|-------------| ------------- | ------------- | ------------- | ------------- |
GET| /customer/SignIn  | SignIn with Email |||

 >  ##### Show Product Detail ด้วย Id :   **1**

| Method  | URL  | Description | Input | Output |
|-------------| ------------- | ------------- | ------------- | ------------- |
GET| /customer/SignIn  | SignIn with Email |||

#### 3. Add to Cart

  