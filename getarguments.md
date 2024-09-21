# Get "Arguments" and "Called counts"
If you use "TestCase for VMO"(ex. [DJUnitTestCase](vmosetup)), can use following methods.
<table>
    <thead>
    <tr>
      <th>Method Name</th><th>Usage</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>getArgument</td>
      <td>Get argument for method called at the first time
          <ul><b>getArgument("jp.co.dgic.Sample", "doSomething", 0);</b></ul>
        Get argument for method called at the number of times of specification
          <ul><b>getArgument("jp.co.dgic.Sample", "doSomething", 0, 0);</b></ul><b>
      </td>
    </tr>
    <tr>
      <td>getCallCount</td>
      <td>Get "How many times the method was called."
          <ul><b>getCallCount("jp.co.dgic.Sample", "doSomething");</b></ul><b>
      </td>
    </tr>
  </tbody>
</table>

## Sample of getArgument
**Method Summary**

`Object getArgument(String className, String methodName, int argumentIndex);`<br>
`Object getArgument(String className, String methodName, int methodIndex, int argumentIndex);`<br>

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
        
        // Index of x is 0.
        Integer arg0 = (Integer) getArgument("MethodCall", "divide", 0);
        
        // Index of y is 1.
        Integer arg1 = (Integer) getArgument("MethodCall", "divide", 1);
        
        System.out.println("1st argument is " + arg0);
        System.out.println("2nd argument is " + arg1);
    }

    public void test002() {
        System.out.println("[test002]");
        MethodCall.main(null);
        
        // Index of 3rd call is 2, Index of x is 0.
        Integer arg0 = (Integer) getArgument("MethodCall", "divide", 2, 0);
        
        // Index of 3rd call is 2, Index of y is 1.
        Integer arg1 = (Integer) getArgument("MethodCall", "divide", 2, 1);
        
        System.out.println("1st argument is " + arg0);
        System.out.println("2nd argument is " + arg1);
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
1st argument is 100
2nd argument is 1
[test002]
[x=100, y=1] : x / y = 100
[x=100, y=2] : x / y = 50
[x=100, y=3] : x / y = 33
[x=100, y=4] : x / y = 25
[x=100, y=5] : x / y = 20
1st argument is 100
2nd argument is 3
```

## Sample of getCallCount
**Method Summary**

`int getCallCount(String className, String methodName);`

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

        int count = getCallCount("MethodCall", "divide");
        
        System.out.print("MethodCall.devide() was called ");
        System.out.println(count + " times.");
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
MethodCall.devide() was called 5 times.
```