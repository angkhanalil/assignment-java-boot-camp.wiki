 

* [Flow System](https://github.com/angkhanalil/assignment-java-boot-camp/wiki/Flow-System)

* [DB Diagram](https://github.com/angkhanalil/assignment-java-boot-camp/wiki/DB-Diagram)


#### URL ที่ใช้งาน

| Method  | URL  | Description | Input | Output |
|-------------| ------------- | ------------- | ------------- | ------------- |
GET| /customer/SignIn  | SignIn with Email |JSON| JSON |
GET| /product/productname/adidas | Search by Name | "adidas"| JSON  |
GET| /product/1| Show Product Details | 1 | JSON |
POST| /cart| add new product to cart | JSON   | JSON |
GET| /cart/{customerid}| show cart | 1  | JSON   |
POST| /order| confirm order | JSON  ||
POST| /order/orderid/ABC | ดูข้อมูล Order ตามเลขที่ Order | ABC (เลขที่ Order)  | JSON  |
POST| /order/userid/1 | ดูข้อมูล Order ตาม customerid | 1 | JSON [ Ouput Order ]  |