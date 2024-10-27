# Setup for using Virtual Mock Objects

## Configuring Java Agent for Your Project
- In cases where **`byte-buddy-agent`** is used, ensure that `DJUnit.class` is loaded **before** calling the class you intend to mock.<br>
The Java Agent is dynamically loaded as soon as `DJUnit.class` is invoked.


- In cases where you **do not use `byte-buddy-agent`**, you can add `djunit.jar` as a Java Agent by including the `-javaagent` option when running your application.

### Steps:

1. Ensure the `djunit.jar` file is added to your project's library directory.
2. Add the `-javaagent` option in the command to run your application, as shown below:

   ```bash
   -javaagent:/path/to/djunit.jar

## Case 1: Extend DJUnitTestCase<br>
Extend DJUnitTestCase simply.<br>
For example.<br>
```java
import jp.co.dgic.testing.framework.DJUnitTestCase;

public class HelloWorldTest extends DJUnitTestCase {
    public void testMain() {
        addReturnNull(HelloWorld.class, "excute");
        //
        // write your test.
        //
    }
}
```

## Case 2: Extend your own TestCase.<br>
Extend your own TestCase, and create delegate methods of DJUnit.<br>
For example.<br>
```java
import jp.co.dgic.testing.framework.DJUnit;

public class TestCaseForVirtualMock extends YouOwnTestCase {
    @BeforeEach
    protected void setUp() throws Exception {
        DJUnit.initialize(); // <=required
    }

    public void testMain() {
        DJUnit.addReturnNull(HelloWorld.class, "excute")
        //
        // write your test.
        //
    }
}
```