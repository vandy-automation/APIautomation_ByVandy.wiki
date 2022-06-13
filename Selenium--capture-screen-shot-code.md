`public void test() throws IOException{`
`File srcFile=((TakeScreenshot)driver).getScreenshotAs(OutputType.FILE);`
`FileUtils.copyFile(srcFile,new File("C:\\CaptureScreenshot\\abc.jpg"));`
`}`