# Setup for using Virtual Mock Objects

## Case 1: Extend DJUnitTestCase<br>
Extend DJUnitTestCase simply.<br>
For example.<br>
```java
import jp.co.dgic.testing.framework.DJUnitTestCase;

public class HelloWorldTest extends DJUnitTestCase {
    @BeforeEach
    protected void setUp() throws Exception {
        super.setUp();
    }

    public void testMain() {
        //
        // write your test.
        //
    }
}
```

## Case 2: Extend your own TestCase.<br>
Extend your own TestCase, and create delegate methods of MockObjectManager.<br>
For example.<br>
```java
import jp.co.dgic.testing.common.virtualmock.MockObjectManager;

public class TestCaseForVirtualMock extends YouOwnTestCase {
    @BeforeEach
    protected void setUp() throws Exception {
        super.setUp();
        MockObjectManager.initialize(); // <=required
    }

    public static void addReturnNull(String arg0, String arg1) {
        MockObjectManager.addReturnNull(arg0, arg1);
    }

    public static void addReturnValue(String arg0, String arg1) {
        MockObjectManager.addReturnValue(arg0, arg1);
    }

    public static void addReturnValue(String arg0, String arg1, Object arg2) {
        MockObjectManager.addReturnValue(arg0, arg1, arg2);
    }

    public static void assertArgumentPassed(String arg0, String arg1, int arg2, Object arg3) {
        MockObjectManager.assertArgumentPassed(arg0, arg1, arg2, arg3);
    }

    public static void assertCalled(String arg0, String arg1) {
        MockObjectManager.assertCalled(arg0, arg1);
    }

    public static void assertNotCalled(String arg0, String arg1) {
        MockObjectManager.assertNotCalled(arg0, arg1);
    }

    public static Object getArgument(String arg0, String arg1, int arg2) {
        return MockObjectManager.getArgument(arg0, arg1, arg2);
    }

    public static Object getArgument(String arg0, String arg1, int arg2,
            int arg3) {
        return MockObjectManager.getArgument(arg0, arg1, arg2, arg3);
    }

    public static int getCallCount(String arg0, String arg1) {
        return MockObjectManager.getCallCount(arg0, arg1);
    }

    public static boolean isCalled(String arg0, String arg1) {
        return MockObjectManager.isCalled(arg0, arg1);
    }

    public static void setReturnNullAt(String arg0, String arg1, int arg2) {
        MockObjectManager.setReturnNullAt(arg0, arg1, arg2);
    }

    public static void setReturnNullAtAllTimes(String arg0, String arg1) {
        MockObjectManager.setReturnNullAtAllTimes(arg0, arg1);
    }

    public static void setReturnValueAt(String arg0, String arg1, int arg2) {
        MockObjectManager.setReturnValueAt(arg0, arg1, arg2);
    }

    public static void setReturnValueAt(String arg0, String arg1, int arg2,
            Object arg3) {
        MockObjectManager.setReturnValueAt(arg0, arg1, arg2, arg3);
    }

    public static void setReturnValueAtAllTimes(String arg0, String arg1) {
        MockObjectManager.setReturnValueAtAllTimes(arg0, arg1);
    }

    public static void setReturnValueAtAllTimes(String arg0, String arg1, Object arg2) {
        MockObjectManager.setReturnValueAtAllTimes(arg0, arg1, arg2);
    }
}
```