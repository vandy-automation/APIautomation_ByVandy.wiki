List<webElement> ele=driver.findElements(By.xPath("//div[@id='example']//ul//li"));
for(int i=0;i<ele.size();i++)){
serviceProviderlinks.get(i).click();
