# sell

//google
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.edge.EdgeDriver;

public class FirstSeleniumPro
{
    public static void main(String[] args)
    {
        // Initialize EdgeDriver
        WebDriver driver = new EdgeDriver();

        try
        {
            // Open Google website
            driver.get("https://www.google.com"); 

      /***     driver.get("file:///D:/DEVOPS%20LAB/EventRegistrationForm.html");****/

            // Print page title
            System.out.println("Title: " + driver.getTitle());

            // Wait for 60 seconds
            Thread.sleep(60000);
        }
        catch (Exception e)
        {
            System.out.println("Error: " + e.getMessage());
        }
        finally
        {
            // Close browser
            driver.quit();
        }
    }
}


//index.html

<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Test</title>
</head>
<body>

    <h2 id="message">Welcome to Selenium Testing</h2>

    <button id="btn" onclick="showMessage()">
        Click Me
    </button>

    <p id="result"></p>

    <script>
        function showMessage() {
            document.getElementById("result").innerHTML =
                "Button clicked successfully!";
        }
    </script>

</body>
</html>



//test.js

const { Builder, By, until } = require('selenium-webdriver');
const assert = require('assert');

async function testWebsite() {

    let driver = await new Builder()
        .forBrowser('chrome')
        .build();

    try {

        // Open HTML file
        await driver.get('file:///' +
            process.cwd().replace(/\\/g, '/') + '/index.html');

        // Find heading
        let heading = await driver.findElement(By.id('message'));

        // Get heading text
        let text = await heading.getText();

        // Check heading
        assert.strictEqual(text, 'Welcome to Selenium Testing');

        // Find button
        let button = await driver.findElement(By.id('btn'));

        // Click button
        await button.click();

        // Find result
        let result = await driver.findElement(By.id('result'));

        // Wait and check result
        await driver.wait(
            until.elementTextIs(result, 'Button clicked successfully!'),
            5000
        );

        console.log("Test Case Passed");

    }
    catch (error) {
        console.log("Test Case Failed");
        console.log(error);
    }
    finally {
        await driver.quit();
    }
}

testWebsite();


Create Folder → Open VS Code → npm init -y → npm install selenium-webdriver → Create index.html → Create test.js → node test.js

