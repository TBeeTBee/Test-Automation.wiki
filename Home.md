Welcome to the Test-Automation wiki!

This are the instructions on how to install and run the project.

Download the Project
Ensure the Chrome Driver is downloaded and stored directly to main folder of the Test-Automation project
Ensure the jar files in the lib folder are store in that location: Test-Automation\libs

Using Visual Studio Code
Download the following extensions for VS Code for Java by:
1. Coding Pack for Java -> Details for the download can be found here: https://code.visualstudio.com/docs/java/java-tutorial
2. Java Pack extension -> Details for the download can be found here: https://code.visualstudio.com/docs/java/java-tutorial
3. Project Management for Java -> Download here: https://code.visualstudio.com/docs/java/java-project

Then following that:
1. Open the project folder in VS Code
2. Go to JAVA DEPENDENCIES view, find the Referenced Libraries and click the + icon
Add all the jars from the lib folder if not already added
3. Link the location to where the jar files are located
4. Ensure that .vscode\settings.json has the correct location for the jar files added in Step 3
5. Configure the classpath for the project. Add the location of the src folder of the project where App.java is.
6. Run the App.Java file.

If there is an error, you can clean the workspace and try again:
 F1 - > clean Java Language Workspace

