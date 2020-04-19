Uses of Unit Test:<br>
i)Increases Developer's Confidence<br>
ii)Write Cleaner, Reusable code<br>
iii)Lower Cost Of Mistakes<br>

**Junit5:**<br>
i)It requires Java 8 or above<br>
ii)It requires the following jars<br>

        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-engine</artifactId>
            <version>5.5.2</version>
        </dependency>
        <dependency>
            <groupId>org.junit.platform</groupId>
            <artifactId>junit-platform-runner</artifactId>
            <version>1.5.2</version>
            <scope>test</scope>
        </dependency>



|Conditions |Explanation         |
|-----------|--------------------| 
|assertTrue(booleanCondition)|Checks whether the returned condition is True|
|assertFalse(boolanCondition)|Checks whether the returned condition is False|
|assertThrows(Exception.class,Executable)|Checks whether the returned Executable is an Exception<br> **Ex:** <br>org.junit.jupiter.api.function.Executable executable=()-> BMICalculator.isDietRecommended(100,0.0);<br>assertThrows(ArithmeticException.class,executable);|
|assertAll(assert_Condition_1,assert_Condition_2)|Check all the conditions specified in assertAll even if somecondition fails<br>**Ex:** <br> assertAll(<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;()->assertEquals(1.82,codeWorstBMI.getHeight()),<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;()->assertEquals(98.0,codeWorst.getWeight())<br>)|
|assertNull| It validates whether the return Value is Null<br>**Ex:** assertNull(BMICalculator.findCoderWithWorstBMI(coders))<br>|

We cover the following scenarios

i)Annotations

ii)Asserts

iii)TestSuites

iv)Exception

v)Performance

vi)Parameterized Test

**Assert:**

| Assert Condition | Usage |
| ----------- | ---------- |  
| assertEquals | Check Whether Condition -I/P & O/p matches (Data type can be int,String or any type)|
| assertTrue   | Check Whether Condition is True|
| assertFalse  | Check Whether Condition is False|

 
Junit-5 :
      

      