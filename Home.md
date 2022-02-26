 # E-Commerce System 

***
_การทำงาน_

 1. ลูกค้าทำการ SignIn เข้าใช้งานด้วย email และ password ที่กำหนด [see](https://github.com/angkhanalil/assignment-java-boot-camp/wiki/Flow-System#1-login-%E0%B8%94%E0%B9%89%E0%B8%A7%E0%B8%A2-username-abcgmailcom-password-1234)
 2. ลูกค้าทำการค้นหาสินค้าที่ต้องการ [see](https://github.com/angkhanalil/assignment-java-boot-camp/wiki/Flow-System#2-%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%84%E0%B9%89%E0%B8%99%E0%B8%AB%E0%B8%B2-product)
 3. คลิกเลือกสินค้าเพื่อดูข้อมูลเพิ่มเติม [see](https://github.com/angkhanalil/assignment-java-boot-camp/wiki/Flow-System#show-product-detail-%E0%B8%94%E0%B9%89%E0%B8%A7%E0%B8%A2-id----1)
 4. ลูกค้าเพิ่มสินค้าลงในตะกร้า [see](https://github.com/angkhanalil/assignment-java-boot-camp/wiki/Flow-System#3-add-to-cart)
 5. ลูกค้า Confirm Order พร้อมใส่ข้อมูล Payment และที่อยู่ในการจัดส่ง (Shipping Address) [see](https://github.com/angkhanalil/assignment-java-boot-camp/wiki/Flow-System#5-%E0%B8%81%E0%B8%B2%E0%B8%A3-confirm-order)

##### โดยลูกค้าสามารถดูประวัติการซื้อสินค้า และ รายละเอียดของแต่ละ Order ได้


***

* [Flow System](https://github.com/angkhanalil/assignment-java-boot-camp/wiki/Flow-System)

* [DB Diagram](https://github.com/angkhanalil/assignment-java-boot-camp/wiki/DB-Diagram)


#### URL ที่ใช้งาน

| Method  | URL  | Description | Input | Output |
|-------------| ------------- | ------------- | ------------- | ------------- |
GET| /customer/SignIn  | SignIn with Email |JSON| JSON |
GET| /product/productname/adidas | Search Product by Name | "adidas"| JSON  |
GET| /product/1| Show Product Details | 1 | JSON |
POST| /cart| Add new product to Basket | JSON   | message |
GET| /cart/1| Show Data in Basket | 1  | JSON   |
POST| /order| Confirm Order | JSON  | message |
GET| /order/orderid/ABC | ดูข้อมูล Order ตามเลขที่ Order | ABC (เลขที่ Order)  | JSON  |
GET| /order/userid/1 | ดูข้อมูล Order ตาม customerid | 1 | JSON [ Ouput Order ]  |