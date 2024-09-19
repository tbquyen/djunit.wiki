# Test methods for using Virtual Mock Objects
If you use "TestCase for VMO"(ex. [DJUnitTestCase](vmosetup)), can use following methods.
<table>
  <thead>
  <tr>
    <th>Method Name</th><th>Summary</th>
  </tr>
  </thead>
  <tbody>
  <tr>
    <td>addReturnValue</td><td rowspan="6">Change "Method's Return Value"</td>
  </tr>
  <tr>
    <td>setReturnValueAt</td>
  </tr>
  <tr>
    <td>setReturnValueAtAllTimes</td>
  </tr>
  <tr>
    <td>addReturnNull</td>
  </tr>
  <tr>
    <td>setReturnNullAt</td>
  </tr>
  <tr>
    <td>setReturnNullAtAllTimes</td>
  </tr>
  <tr>
    <td>getArgument</td><td>Get "Arguments" at method called</td>
  </tr>
  <tr>
    <td>getCallCount</td><td>Get "Counts" of Method call</td>
  </tr>
  <tr>
    <td>assertArgumentPassed</td><td>Check "Method is called" and "argument"</td>
  </tr>
  <tr>
    <td>assertCalled</td><td>Check "Method is called"</td>
  </tr>
  <tr>
    <td>assertNotCalled</td><td>Check "Method is NOT called"</td>
  </tr>
  </tbody>
</table>