# -Acebook: Getting Started

Armed with your newly acquired knowledge of Java and Intellij (thanks JavaBuzz), you're ready to start building out -acebook.

The repo can be found here: https://github.com/makersacademy/acebook-java-template

The readme provides the following instruction to get you started:

• This is a java/springboot project to be developed on.

• It uses:
  - `maven` to build the project
  - `webpack` to bundle the javacript
  - `thymeleaf` to serve `index.html`
  - `react` to make requests to the api and render the component views

• Set Up Instructions

- Fork and clone this repository to your machine
- Use an IDE, like `intellij`, and select the project directory to load into the editor
- run the main application
- visit `localhost:8080`

• To Do

- Add in your card wall
- Document more setup instructions if needed
- Document behaviour of your application
- Document how to run tests

So far so easy...

## THE REALITY

You may encounter a few additional setup hurdles to overcome.

The most common issue our team faced when setting up the project was having the correct Java version installed. This repo needs Java8 in order to work, as Lombok (a tool that generates getters, setters, constructors, toString, hash, equals, and other things) doesn't get along with Java9 or Java10 very well.

### Check your Java Version:

`java -version`

### Removing Java10:

- If Java10 was installed using Homebrew, run the following command in the terminal:
- `brew cask uninstall java`

- If you did not install using Homebrew, open your terminal and type in the following two lines:
- `sudo rm -fr /Library/Internet\ Plug-Ins/JavaAppletPlugin.plugin`
- `sudo rm -fr /Library/PreferencePanes/JavaControlPanel.prefpane`
- Remove the JDK:
- `cd /Library/Java/JavaVirtualMachines`
- Then use “ls” at the prompt to see if there is anything in there. If there is, type in the following (and use the TAB key to make the shell complete the file name):
- `sudo rm -rf jdk1`

### Getting Java8:
 
(if you removed it or never had it)
- `brew cask install java8`

### See -acebook in action:

- You should now be able run the Application in IntelliJ, go to http://localhost:8080/ and see the bare bones of acebook! Hooray!
- You may need to re-download the repo at this stage if you're still encountering any issues
- If you're not able to run the Application from IntelliJ, try running it from the command line:
- `java -jar target/acebook-template-1.0-SNAPSHOT.jar`

Now get ready to build out those user stories! 
(The following tutorial may prove useful:
https://spring.io/guides/tutorials/react-and-spring-data-rest/)




