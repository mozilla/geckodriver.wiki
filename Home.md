Welcome to the geckodriver wiki!

# Examples

## Selenium with Java bindings
    import org.junit.Test;
    import org.openqa.selenium.By;
    import org.openqa.selenium.Keys;
    import org.openqa.selenium.WebDriver;
    import org.openqa.selenium.firefox.FirefoxDriver;
    import org.openqa.selenium.support.ui.WebDriverWait;
    
    import static org.openqa.selenium.support.ui.ExpectedConditions.titleContains;
    
    public class GeckoDriver {
    
        @Test
        public void findMarionetteOnGithub() {
            WebDriver driver = new FirefoxDriver();    //Open Firefox
            WebDriverWait wait = new WebDriverWait(driver, 10);
            driver.get("https://github.com");    //Open github
            driver.findElement(By.className("header-search-input")).sendKeys("geckodriver" + Keys.RETURN);    //Type into the search bar
            wait.until(titleContains("Search"));    //Wait for the search results page
            driver.findElement(By.linkText("mozilla/geckodriver")).click();    //Open the geckodriver project
            wait.until(titleContains("mozilla/geckodriver"));    //Wait for the project page
            System.out.println(driver.findElement(By.cssSelector("article>p")).getText());
            driver.quit();    //Close Firefox
        }
    }