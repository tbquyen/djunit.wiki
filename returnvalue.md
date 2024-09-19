# Change "Method's Return Value"
If you use "TestCase for VMO"(ex. [DJUnitTestCase](vmosetup)), can use following methods.
<table>
    <thead>
    <tr>
      <th>Method Name</th><th>Usage</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td>addReturnValue</td>
      <td>If "doSomething" method has a return value
          <ul><b>addReturnValue("jp.co.dgic.Sample", "doSomething", new Integer(1));</b></ul>
        If "doSomething" method has NO return value(Return value Type is "void")
          <ul><b>addReturnValue("jp.co.dgic.Sample", "doSomething");</b></ul><b>
      </b></td>
    </tr>
    <tr>
      <td>setReturnValueAt</td>
      <td>If "doSomething" method has a return value
          <ul><b>addReturnValueAt("jp.co.dgic.Sample", "doSomething", 3, new Integer(1));</b></ul>
        If "doSomething" method has NO return value(Return value Type is "void")
          <ul><b>addReturnValueAt("jp.co.dgic.Sample", "doSomething", 3);</b></ul><b>
      </b></td>
    </tr>
    <tr>
      <td>setReturnValueAtAllTimes</td>
      <td>If "doSomething" method has a return value
          <ul><b>addReturnValueAtAllTimes("jp.co.dgic.Sample", "doSomething", new Integer(1));</b></ul>
        If "doSomething" method has NO return value(Return value Type is "void")
          <ul><b>addReturnValueAtAllTimes("jp.co.dgic.Sample", "doSomething");</b></ul><b>
      </b></td>
    </tr>
    <tr>
      <td>addReturnNull</td><td>Same as addReturnValue</td>
    </tr>
    <tr>
      <td>setReturnNullAt</td><td>Same as addReturnValueAt</td>
    </tr>
    <tr>
      <td>setReturnNullAtAllTimes</td><td>Same as addReturnValueAtAllTimes</td>
    </tr>
  </tbody>
</table>

## Sample of addReturnValue
**Method Summary**

`void addReturnValue(String className, String methodName, Object value);`

**Sample codes.**

```java
// HelloWorld(Test target)
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println(sayHello());
    }
    
    private static String sayHello() {
        return "HelloWorld.";
    }
}
```
```java
// HelloWorldTest(TestCase)
import jp.co.dgic.testing.framework.DJUnitTestCase;

public class HelloWorldTest extends DJUnitTestCase {
    // omit

    public void test001() {
        System.out.println("[test001]");
        HelloWorld.main(null);
    }

    public void test002() {
        addReturnValue("HelloWorld", "sayHello", "Good morning World.");
        
        System.out.println("[test002]");
        HelloWorld.main(null);
    }

    public void test003() {
        addReturnValue("HelloWorld", "sayHello", "bye.");
        
        System.out.println("[test003]");
        HelloWorld.main(null);
    }
}
```

**Results**
```console
[test001]
HelloWorld.
[test002]
Good morning World.
[test003]
bye.
```

**Other sample**<br>
HelloWorld.sayHello() is called 5 times.
```java
// HelloWorld(Test target)
public class HelloWorld {
    public static void main(String[] args) {
        for (int i = 0; i < 5; i++) {
            System.out.println(sayHello());
        }
    }
    
    private static String sayHello() {
        return "HelloWorld.";
    }
}
```
```java
// HelloWorldTest(TestCase)
import jp.co.dgic.testing.framework.DJUnitTestCase;

public class HelloWorldTest extends DJUnitTestCase {
    // omit
    
    public void test001() {
        System.out.println("[test001]");
        HelloWorld.main(null);
    }

    public void test002() {
        addReturnValue("HelloWorld", "sayHello", "Hello(1)");
        addReturnValue("HelloWorld", "sayHello", "Hello(2)");
        
        System.out.println("[test002]");
        HelloWorld.main(null);
    }

    public void test003() {
        addReturnValue("HelloWorld", "sayHello", "Hello(1)");
        addReturnValue("HelloWorld", "sayHello", "Hello(2)");
        addReturnValue("HelloWorld", "sayHello", "Hello(3)");
        addReturnValue("HelloWorld", "sayHello", "Hello(4)");
        
        System.out.println("[test003]");
        HelloWorld.main(null);
    }
}
```
**Results**
```console
[test001]
HelloWorld.
HelloWorld.
HelloWorld.
HelloWorld.
HelloWorld.
[test002]
Hello(1)
Hello(2)
HelloWorld.
HelloWorld.
HelloWorld.
[test003]
Hello(1)
Hello(2)
Hello(3)
Hello(4)
HelloWorld.
```

## Sample of setReturnValueAt and setReturnValueAtAllTimes

**Method Summary**

`void setReturnValueAt(String className, String methodName, int index, Object value);`<br>
`void setReturnValueAtAllTimes(String className, String methodName, Object value);`

**Sample codes.**<br>
HelloWorld.sayHello() is called 5 times.
```java
// HelloWorld(Test target)
public class HelloWorld {
    public static void main(String[] args) {
        for (int i = 0; i < 5; i++) {
            System.out.println(sayHello());
        }
    }
    
    private static String sayHello() {
        return "HelloWorld.";
    }
}
```
```java
// HelloWorldTest(TestCase)
import jp.co.dgic.testing.framework.DJUnitTestCase;

public class HelloWorldTest extends DJUnitTestCase {
    // omit
    
    public void test001() {
        System.out.println("[test001]");
        HelloWorld.main(null);
    }

    public void test002() {
        setReturnValueAt("HelloWorld", "sayHello", 1, "Hello(2)");
        setReturnValueAt("HelloWorld", "sayHello", 3, "Hello(4)");
        
        System.out.println("[test002]");
        HelloWorld.main(null);
    }

    public void test003() {
        setReturnValueAtAllTimes("HelloWorld", "sayHello", "Hello At All Times.");
        
        System.out.println("[test003]");
        HelloWorld.main(null);
    }
}
```

**Results**
```console
[test001]
HelloWorld.
HelloWorld.
HelloWorld.
HelloWorld.
HelloWorld.
[test002]
HelloWorld.
Hello(2)
HelloWorld.
Hello(4)
HelloWorld.
[test003]
Hello At All Times.
Hello At All Times.
Hello At All Times.
Hello At All Times.
Hello At All Times.
```

## Sample of ReturnNull
**Method Summary**

`void addReturnNull(String className, String methodName);`<br>
`void setReturnNullAt(String className, String methodName, int index);`<br>
`void setReturnNullAtAllTimes(String className, String methodName);`<br>

**Sample codes.**<br>
HelloWorld.sayHello() is called 5 times.
```java
// HelloWorld(Test target)
public class HelloWorld {
    public static void main(String[] args) {
        for (int i = 0; i < 5; i++) {
            System.out.println(sayHello());
        }
    }
    
    private static String sayHello() {
        return "HelloWorld.";
    }
}
```
```java
// HelloWorldTest(TestCase)
import jp.co.dgic.testing.framework.DJUnitTestCase;

public class HelloWorldTest extends DJUnitTestCase {
    // omit
    
    public void test001() {
        addReturnNull("HelloWorld", "sayHello");

        System.out.println("[test001]");
        HelloWorld.main(null);
    }

    public void test002() {
        setReturnNullAt("HelloWorld", "sayHello", 1);
        setReturnNullAt("HelloWorld", "sayHello", 3);
        
        System.out.println("[test002]");
        HelloWorld.main(null);
    }

    public void test003() {
        setReturnNullAtAllTimes("HelloWorld", "sayHello");
        
        System.out.println("[test003]");
        HelloWorld.main(null);
    }
}
```

**Results**
```console
[test001]
null
HelloWorld.
HelloWorld.
HelloWorld.
HelloWorld.
[test002]
HelloWorld.
null
HelloWorld.
null
HelloWorld.
[test003]
null
null
null
null
null
```