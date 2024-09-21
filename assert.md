# Check "Method is called", etc.
If you use "TestCase for VMO"(ex. [DJUnitTestCase](vmosetup)), can use following methods.
<table>
    <thead>
    <tr>
      <th>Method Name</th><th>Usage</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>assertCalled</td>
      <td>Check "The method was called"
          <ul><b>assertCalled("jp.co.dgic.Sample", "doSomething");</b></ul>
      </td>
    </tr>
    <tr>
      <td>assertNotCalled</td>
      <td>Check "The Was NOT method called"
          <ul><b>assertNotCalled("jp.co.dgic.Sample", "doSomething");</b></ul>
      </td>
    </tr>
    <tr>
      <td>assertArgumentPassed</td>
      <td>Check "The method was called" and "Argument value"
          <ul><b>assertArgumentPassed("jp.co.dgic.Sample", "doSomething", 0, new Integer(10));</b></ul>
      </td>
    </tr>
  </tbody>
</table>

## Sample of assertCalled and assertNotCalled
**Method Summary**

`void assertCalled(String className, String methodName);`<br>
`void assertNotCalled(String className, String methodName);`<br>

**Sample codes.**
```java
// MethodCall(Test target)
public class MethodCall {
    public static void main(String[] args) {
        int x = 100;
        
        for (int y = 1; y <= 5; y++) {
            System.out.println("[x=" + x + ", y=" + y + "] : x / y = " + divide(x, y));
        }
    }

    private static int divide(int x, int y) {
        return x / y;
    }

    private static int multiply(int x, int y) {
        return x * y;
    }
}
```
```java
// MethodCallTest(TestCase)
import jp.co.dgic.testing.framework.DJUnitTestCase;

public class MethodCallTest extends DJUnitTestCase {

    // omit

    public void test001() {
        System.out.println("[test001]");
        MethodCall.main(null);
        
        assertCalled("MethodCall", "divide");

        // "assertCalled" is same as following test.
        int count = getCallCount("MethodCall", "divide");
        assertTrue(count > 0);
    }

    public void test002() {
        System.out.println("[test002]");
        MethodCall.main(null);
        
        assertNotCalled("MethodCall", "multiply");

        // "assertNotCalled" is same as following test.
        int count = getCallCount("MethodCall", "multiply");
        assertTrue(count == 0);
    }
}
```
**Results**
```console
[test001]
[x=100, y=1] : x / y = 100
[x=100, y=2] : x / y = 50
[x=100, y=3] : x / y = 33
[x=100, y=4] : x / y = 25
[x=100, y=5] : x / y = 20
[test002]
[x=100, y=1] : x / y = 100
[x=100, y=2] : x / y = 50
[x=100, y=3] : x / y = 33
[x=100, y=4] : x / y = 25
[x=100, y=5] : x / y = 20
```

## Sample of assertArgumentPassed
**Method Summary**

`void assertArgumentPassed(String className, String methodNamem int argumentIndex, Object argumentValue);`

**Sample codes.**
```java
// MethodCall(Test target)
public class MethodCall {
    public static void main(String[] args) {
        int x = 100;
        
        for (int y = 1; y <= 5; y++) {
            System.out.println("[x=" + x + ", y=" + y + "] : x / y = " + divide(x, y));
        }
    }
    
    private static int divide(int x, int y) {
        return x / y;
    }
    
    private static int multiply(int x, int y) {
        return x * y;
    }
}
```
```java
// MethodCallTest(TestCase)
import jp.co.dgic.testing.framework.DJUnitTestCase;

public class MethodCallTest extends DJUnitTestCase {

    // omit

    public void test001() {
        System.out.println("[test001]");
        MethodCall.main(null);
        
        assertArgumentPassed("MethodCall", "divide", 0, new Integer(100));

        // "assertArgumentPassed" is same as following test.
        assertCalled("MethodCall", "divide");
        Integer arg0 = (Integer) getArgument("MethodCall", "divide", 0);
        assertEquals(100, arg0.intValue());
    }
}
```
**Results**
```console
[test001]
[x=100, y=1] : x / y = 100
[x=100, y=2] : x / y = 50
[x=100, y=3] : x / y = 33
[x=100, y=4] : x / y = 25
[x=100, y=5] : x / y = 20
```