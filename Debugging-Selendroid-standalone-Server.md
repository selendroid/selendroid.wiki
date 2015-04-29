### Debugging Selendroid-standalone Server

In order to set Selendroid-standalone up to be both runnable and debuggable within Intelij simply follow the steps below:

1. Go to Run > Edit Configurations...

1. Using the green +, add a new Jar Application configuration.

1. For "Path to JAR" browse to the /selendroid-standalone/target/ directory and select the jar titled selendroid-standalone-*-SNAPSHOT-with-dependencies.jar

1. Add any command line arguments under "Program arguments". (e.g. "-app selendroid-test-app/target/selendroid-test-app-*-SNAPSHOT.apk" to run the test app)

1. Run or debug selendroid-standalone using the new run configuration.


### Debugging Selendroid-Server

The following section describes the process of attaching a debugger to a Selendroid-server process running on an Android Virtual Device.  Commands are issued to Selendroid-server using a SelendroidDriver object can be debugged using this guide.  Here's a few steps to follow to get started, followed by an example.

1. With the selendroid project open in Intelij, place a breakpoint in the Selendroid-server code of interest.

1. Run Selendroid-standalone.  

1. Within your selendroid test code place a break point before the command you wish to debug is executed.  You must break after creation of the SelendroidDriver instance in order for the process to show up in your Android Device.

1. Run your selendroid test in debugging mode, waiting for it to halt at the breakpoint.  An Android Virtual Device should pop up if not already open with the app under test opening shortly after.

1. In the selendroid Intelij project, go to Run > Attach Debugger to Android Process.

1. In the window that pops up, find the open emulator and click the arrow to expand the running processes.  One of them should be the app under test.  Select it and press okay.

1. Let the debugger in your selendroid test continue until you hit the breakpoint set in Selendroid-server.

#### Debugging click element example

Here's a simple example debugging the "click element" command.  Below is some example test code intended to click the toast button in the selendroid test app.
	
```
    @Test
    public void sampleSelendroidTestAppTest() throws Exception {
        WebDriver driver;
        DesiredCapabilities caps_selendroid = new DesiredCapabilities();
        caps_selendroid.setCapability("aut", "io.selendroid.testapp:0.15.0-SNAPSHOT");
        driver = new SelendroidDriver(new URL("http://localhost:4444/wd/hub"), caps_selendroid);
        driver.findElement(By.id("showToastButton"))
                .click();

        new WebDriverWait(driver, 5)
                .until(ExpectedConditions.presenceOfElementLocated(By.partialLinkText("Hello selendroid toast")));

        driver.quit();
    }
```
Placing a break point here will halt the test, allowing us to attach the debugger before proceeding:
```
driver.findElement(By.id("showToastButton"))
                .click();
```
Now, within the selendroid project opened inside Intelij, we'll place a break point within the ClickElement handler code inside SelendroidServer:

![Break Point](http://i.imgur.com/L5JsJ6z.png "Break point in ClickElement Handler")

Make sure selendroid-standalone server is running.  Navigate back to your selendroid test code and run it in debugging mode.  It should open the emulator and the test app within it, but stop before the click command is sent.

![Break Point Hit](http://i.imgur.com/pz1RVfq.png "Debugging in selendroid test")

Navigate back to the Selendroid Intelij project and go to Run > Attach Debugger to Android Process.  It should bring up a menu that looks something like this:

![Attaching Debugger](http://i.imgur.com/IyY4Tgw.png "Attaching debugger to Android process")

If the app you're trying to test doesn't show up, click "Show all processes".  It should be listed there.  Select okay.  You may now let the debugger within your selendroid test continue, allowing it to issue the click command.  If all goes well, within your Selendroid Intelij project you will hit the breakpoint left within the ClickElement handler.
