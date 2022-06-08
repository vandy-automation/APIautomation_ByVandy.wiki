Public class putMethod{
@Test 
public void putMethod(){

    String userId = "toolsqa_test";
    String baseUrl = "https://demoqa.com";
    String token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyTmFtZSI6InRlc3RpbmcxMjMiLCJwYXNzd29yZCI6IlBhc3N3b3JkQDEiLCJpYXQiOjE2Mjg1NjQyMjF9.lW8JJvJF7jKebbqPiHOBGtCAus8D9Nv1BK6IoIIMJQ4";
    String isbn = "9781449325865";
    RequestSpecification Request = RestAssured.given().header("Authorization", "Bearer " + token).header("Content-Type", "application/json");

java Response res = httpRequest.body("{ "isbn": "" + isbn + "", "userId": "" + userId + ""}").put("/BookStore/v1/Book/9781449325862");

Assert.assertEquals(res.getStatusCode(),200);





