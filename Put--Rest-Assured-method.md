![image](https://user-images.githubusercontent.com/76168912/172590343-1d820801-d067-4295-86bc-162f5186714b.png)


1. Create the request pointing to Service endpoint:
RestAssured.baseURI= "https://demoqa.com/BookStore/v1/Books"; 
RequestSpecification request=RestAssured.Given();

2. Create a JSON request which contains all the fields
JSONObject reqparam= new JSONObject();
reqparam.put("username","vandy");
reqparam.put("Password","123456");

3. Add JSON body in the request and send the Request
request.header("content-type","application/json")
request.body(reqparam.toJSONString();

4. validate the response
Response response = request.post("/BookStoreV1BooksPost"); 
System.out.println("The status received: " + response.statusLine());