**Uses of Unit Test:**<br>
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
        <!-- To Support Parameterized Tests -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-params</artifactId>
            <version>5.5.2</version>
            <scope>test</scope>
        </dependency>


|Conditions |Explanation         |Exampl|
|-----------|--------------------|--|
|assertTrue(booleanCondition)|Checks condition is True|**assertTrue**(BMI.isValid(10))|
|assertFalse(boolanCondition)|Checks condition is False|**assertFalse**(BMI.isValid(10))|
|assertThrows(Exception.class,Executable)|Checks returned Executable is an Exception|import org.junit.jupiter.api.function.Executable;<br> Executable executable=()-> BMI.isValid(100,0.0);<br>**assertThrows**(ArithmeticException.class,executable);|
|assertAll(assert_Cond1,assert_Cond2)|Check all the subconditions specified even if it fails<br>This is mostly used in **Object comparison**| **assertAll**(<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;()->assertEquals(1.82,BMI.getHeight()),<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;()->assertEquals(98.0,BMI.getWeight())<br>)<br>|
|assertNull| It validates whether the return Value is Null| **assertNull**(BMICalculator.findCoderWithWorstBMI(coders))<br>|
|assertArrayEquals(expArr,receivedArr)|Comparing 2 Arrays|double[] expectedBMIScores={18.52,29.59,19.53};<br>double[] receivedBMIScores=BMI.getScores(coders);<br>**assertArrayEquals**(expectedBMIScores,receivedBMIScores);<br>|

**Annotations used:**

|Annotations|Usage|Example|
|--|--|--|
|@Test|Mark the method as TestMethod|**@Test**<br>void testIsDietRecommended(){<br>&nbsp;&nbsp;&nbsp;&nbsp;assertTrue(BMICalculator.isDietRecommended(89,1.72));<br>}|
|@BeforeEach|Execute the Method **before every** Test method|**@BeforeEach**<br>public void setup(){<br>&nbsp;&nbsp;&nbsp;&nbsp;dietPlanner=new DietPlanner(20,30,50);<br>}<br>|
|@AfterEach|Execute the Method **After every** Test method|**@AfterEach**<br>public void afterSetup(){<br>&nbsp;&nbsp;&nbsp;&nbsp;System.out.println("After Each Case");<br>}|
|@BeforeAll|Execute the method **only once** before the Test Class is executed,<br> It should be applied over **Static** Method|**@BeforeAll**<br>public static void setupAll(){<br>&nbsp;&nbsp;&nbsp;&nbsp;System.out.println("Before All");<br>}<br>|
|@AfterAll|Execute the method **only once** after the Test Class is executed,<br> It should be applied over **Static** Method|**@AfterAll**<br>public static void afterSetupAll(){<br>&nbsp;&nbsp;&nbsp;&nbsp;System.out.println("After All");<br>}<br>|
|@ParameterizedTest|To test a Method by passing dynamic parameters|
|@ValueSource|To test a Method by hardcoding different Possible Values<br> **Ex:** @ValueSource(doubles= {89.0,95.0,110.0})| **@ParameterizedTest**<br>**@ValueSource(doubles={89.0,95.0,110.0})**<br>public void testParameters(Double param){<br>&nbsp;&nbsp;&nbsp;&nbsp;double w=param;<br>&nbsp;&nbsp;&nbsp;&nbsp;double h=1.72;<br>&nbsp;&nbsp;&nbsp;&nbsp;boolean expected=BMIClass.isTest(w,h);<br>&nbsp;&nbsp;&nbsp;&nbsp;assertTrue(expected);<br>}<br> |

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
      

      