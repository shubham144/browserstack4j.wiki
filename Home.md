# Welcome to the browserstack4j wiki!

This is a Java API to the BrowserStack Client API to easily integrate your Test code and automate code in java with your browser stack instance. 

This is no way complete, and you are free to make changes and improve the API, as long as you honor the license.

## Usage : 

    BrowserStack bs = BrowserStackFactory.getBrowserStack("YouName", "YourAPIKEY");
    List<OS> mylist = bs.getBrowsers(false, false);
    Map<String, String=""> parameters = new HashMap<String, String="">();
    parameters.put("os", "Windows");
    parameters.put("os_version", "7");
    parameters.put("browser", "opera");
    parameters.put("browser_version", "10.6");
    parameters.put("url", "https://github.com/404");
    System.out.println(Integer.parseInt(bs.postWorker(parameters)));
    //check status before calling this 
    // bs.captureScreenshot(20475670, FileFormat.PNG, "C:\Shubham\newfile.png");
    List<Status> list = bs.getAllStatus();

Please note, the API might throw runtime exceptions in case something goes wrong with Browser Stack. Also it has the ver. 3.0 of the API hardcoded into it. This will be removed in the later versions.