#### 1. login ด้วย username: abc@gmail.com password: 1234

| Method  | URL  | Description | Input | Output |
|-------------| ------------- | ------------- | ------------- | ------------- |
GET| /customer/SignIn  | SignIn with Email |[RequestSignIn](#RequestSignIn)| JSON |

<details>
  <summary>RequestSignIn</summary>
 
 ```json 
   {
   "email":"abc@gmail.com",
   "password" :"123"
   }
   ```
  
</details>

<details>
  <summary>Output Customer</summary>
 
  ```json
{
    "id": 1,
    "username": "abc@gmail.com",
    "password": "1234",
    "firstname": "Angkhana",
    "lastname": "Lila",
    "phoneno": "0999999999",
    "customerAddress": []
}
 ```  
</details>


##### กรณีไม่พบข้อมูล จะได้ผลลัพธ์เป็นข้อความ -->  `User not found.`
 
***
#### 2. การค้นหา Product  
 
<details>
  <summary>Products ประกอบด้วย</summary>
 
  ```json
 [
  {
    "productid": 1,
    "price": 1792.0,
    "sellprice": null,
    "productDetails": "Despite their history on the tennis courts, you don't need a racket and short shorts to appreciate the clean-cut style of the adidas Stan Smith trainer.",
    "brand": "adidas",
    "productName": "adidas ORIGINALS Stan Smith Shoes Women White",
    "category": "shoes",
    "sku": ""
  },
  {
    "productid": 2,
    "price": 2576.0,
    "sellprice": null,
    "productDetails": "Continue the NMD legacy in these adidas NMD_R1 Shoes",
    "brand": "adidas",
    "productName": "adidas ORIGINALS NMD_R1",
    "category": "shoes",
    "sku": "2282329674_TH-7670241944"
  },
  {
    "productid": 3,
    "price": 603.0,
    "sellprice": null,
    "productDetails": "Nike Unisex Sportswear Tie-Dye Bucket Hat - Black",
    "brand": "Nike",
    "productName": "Nike Unisex Sportswear Tie-Dye Bucket Hat - Black",
    "category": "Hats & Caps",
    "sku": "2393636799_TH-8154833598"
  },
  {
    "productid": 4,
    "price": 2160.0,
    "sellprice": null,
    "productDetails": " MARK GONZALES  รุ่น ANGEL WAPPEN LONG SLEEVE T-SHIRT",
    "brand": "ALAND",
    "productName": "ALAND เสื้อ MARK GONZALES รุ่น ANGEL WAPPEN LONG SLEEVE T-SHIRT",
    "category": "Sweaters",
    "sku": "2322454554_TH-7846618238"
  },
  {
    "productid": 5,
    "price": 2750.0,
    "sellprice": null,
    "productDetails": "3.3 FIELD TRIP, ANOTHER A, AGOOD, FENNEC, BAD IN BAD, BAGGU, CHUCK, CLOTTY",
    "brand": "ALAND",
    "productName": "ALAND เสื้อ BAD IN BAD รุ่น FAT LOGO SWEAT SHIRT KNIT PULL OVER",
    "category": "Sweaters",
    "sku": "2676542336_TH-9639619841"
  }
]
 
 ```  
</details>
 
 > ##### ค้นหา Product ด้วย Keyword :   **adidas**

### URL 
| Method  | URL  | Description | Input | Output |
|-------------| ------------- | ------------- | ------------- | ------------- |
GET| /product/productname/adidas | Search by Name | "adidas"| JSON  |

##### ผลลัพธ์ที่ได้จากการค้นหาสินค้าด้วย keyword : "adidas"  
```json
[
    {
        "productid": 1,
        "productname": "adidas ORIGINALS Stan Smith Shoes Women White",
        "price": 1792.0,
        "sellprice": 1792.0
    },
    {
        "productid": 2,
        "productname": "adidas ORIGINALS NMD_R1",
        "price": 2576.0,
        "sellprice": 2576.0
    }
]
``` 
##### กรณีไม่มีสินค้า จะแสดงข้อความ -->  `{productname} not found.`

 >  ##### Show Product Detail ด้วย Id :   **1**
### URL 

| Method  | URL  | Description | Input | Output |
|-------------| ------------- | ------------- | ------------- | ------------- |
GET| /product/1| Show Product Details | 1 | JSON |

##### Click สินค้า 1 รายการโดยใช้รหัสสินค้า = **1** --> ["adidas ORIGINALS Stan Smith Shoes Women White" ]
##### ผลลัพธ์ที่ได้จากการค้นหาสินค้าด้วยรหัสสินค้า = **1**  
<details>
  <summary>Result  </summary>
 
 ```json
{
    "productid": 1,
    "price": 1792.0,
    "sellprice": null,
    "productDetails": "Despite their history on the tennis courts, you don't need a racket and short shorts to appreciate the clean-cut style of the adidas Stan Smith trainer.",
    "brand": "adidas",
    "productName": "adidas ORIGINALS Stan Smith Shoes Women White",
    "category": "shoes",
    "sku": ""
}
 ```
  
</details>
 
##### กรณีไม่มีสินค้า จะแสดงข้อความ -->  `Product not found`

***

#### 3. Add to Cart
 > ##### เพิ่มสินค้าลงตะกร้า
### URL

| Method  | URL  | Description | Input | Output |
|-------------| ------------- | ------------- | ------------- | ------------- |
POST| /cart| Add new product to Basket | JSON   | message |

##### เพิ่มสินค้าที่เลือกลงตะกร้าโดยให้รหัสสินค้า **1** และ จำนวนสินค้า **1** ชิ้น
<details>
  <summary>Ex. Input ที่ใช้ </summary>
 
 ```json
{
"cartid":"",
"userid":1,
"itemid": "2",
"itemqty" : 1
}
 ```
  
</details> 

##### กรณีเพิ่มสินค้าสำเร็จ จะแสดงข้อความ -->  `สินค้าได้ถูกเพิ่มเข้าไปยังตะกร้าสินค้าของคุณ` (HttpStatus 201)

 > ##### แสดงตะกร้าสินค้า โดยแสดงรายการสินค้าที่อยู่ในตะกร้าทั้งหมดของ Customer

### URL 

| Method  | URL  | Description | Input | Output |
|-------------| ------------- | ------------- | ------------- | ------------- |
GET| /cart/1| Show Data in Basket | 1  | JSON |

<details>
  <summary>Show Cart Details</summary>
 
 ```json
[
    {
        "cartid": 1,
        "customerid": 1,
        "productid": 1,
        "itemqty": 1,
        "productname": "adidas ORIGINALS Stan Smith Shoes Women White",
        "price": 1792.0
    } 
]
 ```
  
</details> 

 
***

#### 4. Payment
 > ##### Payment Type
1. Credit Card 
2. Rabbit Line Pay


***

#### 5. การ Confirm Order

| Method  | URL  | Description | Input | Output |
|-------------| ------------- | ------------- | ------------- | ------------- |
POST| /order| confirm order | JSON  ||

##### พร้อมใส่ Shipping Address 
##### `_เมื่อ Confirm Order แล้วระบบทำการ Generate Order Id โดยในที่นี้ให้เป็น ABC_`
<details>
  <summary>JSON Input for Confirm Order </summary>

 ```json
 {
  "userid": 1,
  "netam": 2500.00,
  "paymenttype": "credit",
  "shippingaddress": {
    "addess": "98 พระราม3",
    "provice": "กทม",
    "city": "บางคอแหลม",
    "postcode": "10120",
    "telephone": "0999999999",
    "fullname": "test",
    "email": ""
  },
  "requestCustomerOrderItemList": [
    {
      "productid": 1,
      "price": 1500,
      "qty": 1
    }
  ]
}
 ``` 
</details>

##### กรณี Confirm Success จะได้ผลลัพธ์เป็นข้อความ -->  `Success`

 > ##### การดูข้อมูล Order 

### URL

| Method  | URL  | Description | Input | Output |
|-------------| ------------- | ------------- | ------------- | ------------- |
POST| /order/orderid/ABC | ดูข้อมูล Order ตามเลขที่ Order | ABC (เลขที่ Order)  | JSON[ Ouput Order ]  |
POST| /order/userid/1 | ดูข้อมูล Order ตาม customerid | 1 | JSON   |

<details>
  <summary> Ouput Order </summary>

 ```json
  {
    "orderid": "ABC",
    "userid": 1,
    "orderdate": "2022-02-26T17:22:21.042+00:00",
    "netam": 2500.0,
    "orderstatus": "confirm",
    "paymenttype": "credit",
    "paymentdate": null,
    "shippingaddress": {
        "id": 1,
        "addess": "98 พระราม3",
        "province": null,
        "city": "บางคอแหลม",
        "postcode": "10120",
        "telephone": "0999999999",
        "fullname": "test",
        "customerid": 1,
        "email": ""
    },
    "tracking": null,
    "orderItem": [
        {
            "orderid": "ABC",
            "productid": 1,
            "price": 1500.0,
            "qty": 1,
            "transItem": 1
        }
    ],
    "transOrder": 1
}
 ``` 
</details>


##### กรณีไม่พบข้อมูล จะได้ผลลัพธ์เป็นข้อความ -->  `Order Not Found.`