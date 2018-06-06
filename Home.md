Welcome to the acebook-java-template wiki!

## Setting up a Java project file with Junit testing in Intelli J


Intelli J is a development environment which is integrated for Java. It gives you suggestions when writing code, has code completion and reliable refactoring tools, making writing code more efficient.

Though, an introduction to a new IDE did come with its' challenges. Below, is a step by step guide on how to set up a FizzBuzz project for someone who is a beginner to both Intelli J and Junit, just as we were beginners at the start of this project.

## Set up Directories

* First you'll need to set up a new Project and insert your project name.
* Click Finish and you should see a blank work environment.
* If you're intending on pushing your project to GitHub it is a good idea to put the **.idea** file that has been created into a **.gitignore** file.
* You'll need to then create your sub-folders - Create a **src** directory and a **test** directory.
* Right-click on your **src** directory and you will see a drop-down menu. Click **Mark Directory As** and select **Sources Root**.
* Do the same for your test directory and select **Test Sources Root**.
* Creating a new Java Class
* Right-click on your **src** directory and hover over where it says New and select the option **Java Class**. 
* Enter the name of your class - in this case 'FizzBuzz'. This will create a **FizzBuzz.java** file and set up a basic Class structure.

```
public class FizzBuzz {
    
}
```

* Highlight the text within the file and type the **command alt + enter**. Select **Create Test** and select **Junit 5** for your Testing Library if that is the version of Junit you are using. If there is a message JUnit 5 Library Not Found in the Module, select **Fix**.

* Once this is complete a new Test file will be created with the following content.

```
import static org.junit.jupiter.api.Assertions.*;

class FizzBuzzTest {

}
```

You're now ready to start FizzBuzzing!