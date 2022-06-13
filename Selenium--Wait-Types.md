**Implicit Wait:**
Implicit wait used to provide default waiting time (say 30 sec) between each consecutive test step, subsequent step would only execute when the 30 sec have elapsed after executing the previous step.
The Implicit Wait in Selenium is used to tell the web driver to wait for a certain amount of time before it throws a “No Such Element Exception”. The default setting is 0.

Syntex:
driver.manage().timeouts().ImplicitlyWait(TimeOut,TimeUnit.second)

**Explicit Wait:**
Unlike implicit wait , explicit wait used to be applied on particular instance.
The Explicit Wait in Selenium is used to tell the Web Driver to wait for certain conditions (Expected Conditions) or maximum time exceeded before throwing “ElementNotVisibleException” exception.

Syntex:
WebDriverWait wait=new WebDriverWait(driver,30 sec)
wait.until(ExpectedConditions.visibilityofElementLocated(By.id().click))


**Fluent Wait:**
Fluent wait used to define maximum amount of time for the webdriver to wait for a condition ,  as well as the frequency with which we want to check the condition before throwing an “ElementNotVisibleException” exception.
 It checks for the web element at regular intervals until the object is found or timeout happens.

Syntex:

Wait wait= new FluentWait(driver)
.withTimeout(timeout,30sec)
.pollingEvery(timeout,30sec)
.ignoring(Exception.class)