# Jacoco

## What is Jacoco?

Jacoco is a Code Coverage reports generator for java projects. Code coverage is a software metric used to measure how many lines of our code are executed during automated tests. The implementation of Jacoco on the QC-Force project allows us to run analysis on the tests we write and ensure that we have proper coverage across our application.

## Setting up a local Jacoco installation

If you do not have Jacoco installed locally, you will need to download it to make use of this plugin. For size reasons, the Jacoco jar file was not included in this repository.

- Navigate to Jacoco's website (link working as of 1-6-2021)
  - <https://www.eclemma.org/jacoco/>
- Download the zip file of the latest build of Jacoco
  - This project used jacoco-0.8.6 but newer builds should work
- Extract the containing folder using your favorite .zip unpacker
  - Windows 10 should be able to do this natively
- Navigate to jacoco-0.8.6/lib/ and copy the jacococli.jar file
  - It is recommended to keep all QC-Force repositories in one containing folder and then copy the jacoco jar into this parent folder. That way the jar will not be overridden when branches and repositories change. (Example -> QC-Force/qc-force-frontend, QC-Force/qc-force-sync-service, QC-Force/jacococli.jar, ect.)
- Thats it! If you want you can add the jar to your path to utilize other Jacoco features but those are outside of the scope of this guide and project.

## Running Jacoco on the QC-Force systems

With the Jacoco jar installed, we now are ready to generate reports on our microservices. This guide will assume you have the QC-Force repositories inside of a containing folder called "QC-Force" that also contains the jacococli.jar. You can generate reports with a different file structure but will have to change the file references made in the commands that follow.

### Steps

Navigate to the folder containing the maven files (pom.xml, mvnw, mvnw.cmd, ect.) and run the following commands. Explanations of these commands will follow this section as well as a section debugging common issues.

- mvn clean test jacoco:report
- java -jar ../../jacococli.jar report target/jacoco.exec --html ./report --sourcefiles src/main/java --classfiles target/classes

Your html report should have been generated, it will be located at report/index.html. When you open it, it should show you the reports of the coverage of each class and let you navigate through and see the details of the code coverage.

Thats it! If you didn't have any issues, and do not need to modify any of these commands, you shouldn't need anything else contained in this guide. Happy testing!

### Command Explanations

- mvn clean test jacoco:report
  - mvn
    - Access the maven cli
  - clean
    - Tell maven to clean the build path removing any leftover artifacts
  - test
    - Tell maven that we want it to run the tests
  - jacoco:report
    - Tell the Jacoco maven plugin (that is in the pom.xml) to generate a jacoco.exec file. Our jacococli.jar will need this to generate it's reports.

- java -jar ../../jacococli.jar report target/jacoco.exec --html ./report --sourcefiles src/main/java --classfiles target/classes
  - java -jar
    - Have java run a jar for us.
  - ../../jacococli.jar
    - The path to the jacoco jar that we installed earlier. If you are using a different file structure this path may need to be changed.
  - report
    - Tell the Jacoco cli that we want it to generate a report for us based on a .exec file.
  - target/jacoco.exec
    - The path to the .exec file that maven built us earlier. 
  - --html
    - flag the report command, telling it we want the report in the form of an html
  - ./report
    - Tell the jacoco cli where we want the html file to end up.
  - --sourcefiles src/main/java
    - Tell the jacoco cli where our source files are, these are the .java files that haven't been compiled yet. The cli needs these files to properly generate the report.
  - --classfiles target/classes
    - Tell the jacoco cli where our compiled .class files are located. The cli needs these files to properly generate the report.

## Common Errors

Here is a list of common errors you might run into and what the fix is for each error. The first line will be the error, the second will be the solution.

### mvn clean test jacoco:report

- The goal you specified requires a project to execute but there is no POM in this directory
  - You are not running this command in the proper directory. Navigate to the directory that contains the project pom.xml file and try again. If this error persists then there is probably something wrong with your maven set up and not jacoco.
- other versions of this command may not properly generate the .exec file. 
  - If you notice it is not generating, be sure to verify your syntax on the command. If you are still having issues the jacoco plugin or maven build locations in the pom.xml may have been changed.

### java -jar ../../jacococli.jar report... 

- Error: Unable to access jarfile ../../jacococli.jar
  - Most likely the path to your jacococli.jar file was inputted wrong. Be sure to check where your jar file is and update accordingly.
  - If you still have this issue, your .jar file may be corrupted. Please re-download the jacoco installation.
- Exception in thread "main" java.io.FileNotFoundException: target (Access is denied)
  - Most likely the path to your jacoco.exec file is either missing or incorrect.
- My html isn't being generated
  - Check that your syntax is correct on the --html ./report section
- My html won't let me access the actual method implementation coverage
  - Most likely you either forgot to include the "--sourcefiles src/main/java" section or your path you are passing it is wrong.
  - Keep in mind that the --sourcefiles flag will not throw an error if it cannot find the source files.
- My report is being generated on package files like "org.apache.maven.wrapper".
  - Most likely the path you are providing to "--classfiles" is not correct. Insure the path is to the classes directory that maven builds for you upon compilation.

### Other potential fixes

- Be sure your JAVA_HOME and java path environment variables are set properly.
- Be sure that maven is fully completing it's compilation. Failed tests are okay.
- Jacoco's documentation <https://www.jacoco.org/jacoco/trunk/doc/>
