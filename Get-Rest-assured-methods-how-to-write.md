Get Request:

`public void getRequest() {`
               `request = RestAssured.given()`
              `.baseUri("http://admin.newdiningedge.baitek.org:8100/api")`
              `.header("ContentType", "application/json")`
              `.cookie("PHPSESSID", constant.getPhpSessId())`
              `.basePath("/companies")`
             `.queryParam("page",1);`

 `public void iTriggerTheGetRequest() {`
        `response = request.get();`
    `}`

`public void verifyTheSuccessCodeResponseOfTheAPI() {`
        `int status_code = response.getStatusCode();`
        `System.out.println(status_code);`
        `Assert.assertEquals(200, status_code);`
        `response.prettyPrint();`

        `System.out.println("Passed");`