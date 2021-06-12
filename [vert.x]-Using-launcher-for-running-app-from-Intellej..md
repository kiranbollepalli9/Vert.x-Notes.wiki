"Launcher" is used to run app in fat jar and for local we use "public static void main()" but this will not clean the resources used. Using following instructions we can use launcher for running from IDE too.

![IDE Run configuration](https://user-images.githubusercontent.com/34787464/121773591-87e0f080-cb9a-11eb-9af1-5d4c41fcec8e.JPG)

* Select **Run** from toolbar
* Select **Edit configuration** It will open new Run configuration Dialog.
 * *  Select **+** from top left pane to create new configuration.
 * *  In Mainclass field: Search for **Launcher** and select io.vertx.core.Launcher or write.
 * *  In Program Arguments: "run <full verticle/class name you want to run"> Ex: run com.learning.vertx.MainVerticle
 * *  Working directly: Root folder of your app.
 * *  JRE : 1.8 or 11 what ever you are using for this project.
 * *  Apply > OK.

Everything is set. If you miss or dont understand, check the attached screenshot.

Now run the app.
