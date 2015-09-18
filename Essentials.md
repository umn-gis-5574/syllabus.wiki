# What follows is a short list of some highly useful commands/scripts/etc

### Starting a Python web server from any folder
    python -m SimpleHTTPServer 8080
  
If you open the command prompt (`cmd`), and use `cd` to navigate to the folder for the given week's repository (or from the GitHub Application, click the "gear" and select **Open in Explorer**), you can then use this command to launch a web server from that folder. This is really helpful when loading external data, which due to security restrictions you can't do just by opening an HTML file in the browser. After launching the command you should see `Serving HTTP on 0.0.0.0 port 8080 ...`, which means you're in business. 

If you then open a new browser tab and navigate to `localhost:8080`, you should see the `index.html` file load. If an `index.html` file isn't present, you'll instead see a directory listing of all the files and folders in the folder where you launched the web server.

### Basic Git Workflow
1. To start, **fork** the repository for the given week.
2. **Clone** the repository to your computer using the GitHub Desktop Application.
3. Modify/add files and then **commit** your changes, again using the GitHub Desktop Application.
4. **Sync** the changes with GitHub.
5. From your fork create a **pull request** to turn in the assignment.

### Amazon EC2 Start up
1. go to login URL (https://gis5574.signin.aws.amazon.com/console)
2. username is x500
3. click on Instances
4. right click on the instance with your x500 for a name, then Instance State => Start
