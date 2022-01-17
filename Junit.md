# Table Of Contents<br>
i)[Uses of Unit Test](#uses_of_unit_test)<br>
ii)[Junit5 Requirements](#junit5_requirements)<br>
iii)[Annotations](#annotations_used)<br>
iv)[Asserts](#assertion)<br>
v)[Junit4 Vs Junit5](#junit-4_Vs_junit-5)<br>
vi)[Best Practices](#Best_Practices)<br>
vii)[Advantages Vs DisAdvantages of Junit](#Advantages_Vs_Disadvantages_of_Junit)<br>
viii)[References](#reference_articles)<br>
                                             

### Uses_of_Unit_Test:<br>
i)Increases Developer's Confidence<br>
ii)Write Cleaner, Reusable code<br>
iii)Lower Cost Of Mistakes<br>


### Junit5_Requirements:<br>
i)It requires Java 8 or above<br>
ii)It supports Junit Platform (Base Platform), Junit Jupiter(New functionalities), Junit Vintage(Supporting Junit4)<br>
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

### Annotations_Used:

|Annotations|Usage|Example|
|--|--|--|
|@Test|Mark the method as TestMethod|**@Test**<br>void testIsDietRecommended(){<br>&nbsp;&nbsp;&nbsp;&nbsp;assertTrue(BMICalculator.isDietRecommended(89,1.72));<br>}|
|@BeforeEach|i)Execute the Method **before every** Test method<br>ii)Equivalent to **@Before**(Junit4)<br>iii)If needed to know what class is being loaded,we can use a Parameter **TestInfo** |**@BeforeEach**<br>public void setup(**TestInfo** info){<br>&nbsp;&nbsp;&nbsp;&nbsp;dietPlanner=new DietPlanner(20,30,50);<br>&nbsp;&nbsp;&nbsp;&nbsp;System.out.println("info->"+info.getDisplayName())<br>}<br>|
|@AfterEach|i)Execute the Method **After every** Test method<br>ii)Equivalent to **@After**(Junit4)|**@AfterEach**<br>public void afterSetup(){<br>&nbsp;&nbsp;&nbsp;&nbsp;System.out.println("After Each Case");<br>}|
|@BeforeAll|i)Execute the method **only once** before the Test Class is executed,<br> It should be applied over **Static** Method<br>iii)Equal to **@BeforeClass**(Junit4)|**@BeforeAll**<br>public static void setupAll(){<br>&nbsp;&nbsp;&nbsp;&nbsp;System.out.println("Before All");<br>}<br>|
|@AfterAll|i)Execute the method **only once** after the Test Class is executed,<br> ii)It should be applied over **Static** Method<br>iii)Equal to **@AfterClass**(Junit4)|**@AfterAll**<br>public static void afterSetupAll(){<br>&nbsp;&nbsp;&nbsp;&nbsp;System.out.println("After All");<br>}<br>|
|@ParameterizedTest|1.To test a Method by passing dynamic parameters<br>2.We can name the Parameters using **@ParameterizedTest(name="")**|
|@ValueSource|i)To test a Method for **1 Parameter** with different Possible Values<br>ii)It supports the datatype such as ints,doubles,longs,strings| **@ParameterizedTest**<br>**@ValueSource(doubles={89.0,95.0,110.0})**<br>public void testParameters(Double param){<br>&nbsp;&nbsp;&nbsp;&nbsp;double w=param;<br>&nbsp;&nbsp;&nbsp;&nbsp;double h=1.72;<br>&nbsp;&nbsp;&nbsp;&nbsp;boolean expected=BMIClass.isTest(w,h);<br>&nbsp;&nbsp;&nbsp;&nbsp;assertTrue(expected);<br>}<br> |
|@CsvSource|i)To test a Method for **Multiple Parameter** with different Possible Values<br>ii)We can test parameters of different types together as well Ex:{String,Int}|**@ParameterizedTest(name ="weight={0},height={1}")**<br>**@CsvSource(value={"89.0,1.72","95.0,1.75","110.0,1.78"})**<br>public void testParameters(Double weight,Double height){<br>&nbsp;&nbsp;&nbsp;&nbsp;double w=weight;<br>&nbsp;&nbsp;&nbsp;&nbsp;double h=height;<br>&nbsp;&nbsp;&nbsp;&nbsp;boolean expected=BMIClass.isTest(w,h);<br>&nbsp;&nbsp;&nbsp;&nbsp;assertTrue(expected);<br>}|
|@CsvFileSource|i)To test a Method for Multiple Parameter<br> ii)To test with large number of Possible Values<br>iii)Large number of Values can be imported from **CSV file**|i)CSV file need to be added in src/test/resources<br><br>**@ParameterizedTest(name ="weight={0},height={1}")**<br>**@CsvFileSource(resources="/test.csv",numLinesToSkip=1)**<br>public void testParameters(Double weight,Double height){<br>&nbsp;&nbsp;&nbsp;&nbsp;double w=weight;<br>&nbsp;&nbsp;&nbsp;&nbsp;double h=height;<br>&nbsp;&nbsp;&nbsp;&nbsp;boolean expected=BMIClass.isTest(w,h);<br>&nbsp;&nbsp;&nbsp;&nbsp;assertTrue(expected);<br>}|
|@RepeatedTest|i)It can be used to Repeat the Same testcase multiple times<br>ii)This can be used for scenarios such as<br> &nbsp;&nbsp;&nbsp;a)Random Variables<br>&nbsp;&nbsp;&nbsp;b)Multi-Threading<br>&nbsp;&nbsp;&nbsp;c)Method changes its state|**@RepeatedTest(value=10,name=RepeatedTest.LONG_DISPLAY_NAME)**<br>void testIsDietRecommended_Repeated(){<br>&nbsp;&nbsp;&nbsp;assertTrue(BMICalculator.isDiet(Math.random()*89,1.72));<br>}<br>|
|@Nested|i)Its used inorder to Group the TestCase Methods based on testedMethod(under src/main/*)<br>ii)It uses innerclass concept to group testcases|public class BMICalculatorTest {<br>&nbsp;&nbsp;&nbsp;&nbsp;**@Nested**<br>&nbsp;&nbsp;&nbsp;&nbsp;class isDietRecommended{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; @Test<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;void test(){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// fail("Nothing Yet Implemented");<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp; **@Nested**<br>&nbsp;&nbsp;&nbsp;&nbsp; class findCoderWithWorstBMI{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; @Test<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;void test(){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// fail("Nothing Yet Implemented");<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>}| 
|@DisplayName|To rename the TestCase name|@Test<br>**@Displayed(name="prodTestCase")**<br>public void testExecuteOnlyInProdEnvironment(){<br>}<br>|
|@Disabled|i)To mark a TestCase as disabled<br>ii)Its equivalent to **@Ignore**(Junit4)<br>iii)It can also be used to disable a class |@Test<br>**@Disabled("Run only in Prod")**<br>public void testExecuteOnlyInProdEnvironment(){<br>}<br>|


### Assertion:

|Conditions |Explanation         |Example|
|-----------|--------------------|--|
|assertEquals()|i)Check Whether Condition -I/P & O/p matches<br>ii)Supports Data type such as int,String or any type)|**assertEquals**("Vijay","Vijay")|
|assertThat(expected,is(actual))|i)Its Equivalent of assertEquals in BDD Style<br>i)Check Whether Condition -I/P & O/p matches<br>|**assertThat**(list.size(),**is**(2))|
|assertThat(expected,is(equalTo(actual)))|i)Its Equivalent of assertEquals in BDD Style<br>i)Check Whether Condition -I/P & O/p matches<br>|**assertThat**(list,**is(equalTo**(actualList))|
|assertThat(expected,hasSize())|i)It requires hamcrest-library.jar to be added|**assertThat**(scores,**hasSize**(4))|
|assertThat(expected,hasItems())|i)It requires hamcrest-library.jar to be added|**assertThat**(scores,**hasItems**(100,101))|
|assertThat(expected,everyItem(greaterThan()))|i)It requires hamcrest-library.jar to be added|**assertThat**(scores,**everyItem(greaterThan**(4)))|
|assertThat(expected,everyItem(lessThan()))|i)It requires hamcrest-library.jar to be added|**assertThat**(scores,**everyItem(lessThan**(4)))|
|assertThat(expected,isEmptyString())|i)It requires hamcrest-library.jar to be added|**assertThat**(scores,**isEmptyString()**)|
|assertThat(expected,isEmptyOrNullString())|i)It requires hamcrest-library.jar to be added|**assertThat**(scores,**isEmptyOrNullString()**)|
|assertThat(expected,arrayWithSize())|i)It requires hamcrest-library.jar to be added|**assertThat**(marksArr,**arrayWithSize**(3))|
|assertThat(expected,arrayContaining())|i)It requires hamcrest-library.jar to be added<br>ii)It expects the elements to be present in the provided order|**assertThat**(marksArr,**arrayContaining**(100,98,97))|
|assertThat(expected,arrayContainingInAnyOrder())|i)It requires hamcrest-library.jar to be added<br>|**assertThat**(marksArr,**arrayContainingInAnyOrder**(100,98,97))|
|assertTrue(booleanCondition)|Checks condition is True|**assertTrue**(BMI.isValid(10))|
|assertFalse(boolanCondition)|Checks condition is False|**assertFalse**(BMI.isValid(10))|
|assertThrows(Exception.class,Executable)|Checks returned Executable is an Exception|import org.junit.jupiter.api.function.Executable;<br> Executable executable=()-> BMI.isValid(100,0.0);<br>**assertThrows**(ArithmeticException.class,executable);|
|assertAll(assert_Cond1,assert_Cond2)|1.Check all the subconditions specified even if it fails<br>2.This is mostly used in **Object comparison**| **assertAll**(<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;()->assertEquals(1.82,BMI.getHeight()),<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;()->assertEquals(98.0,BMI.getWeight())<br>)<br>|
|assertNull| It validates whether the return Value is Null| **assertNull**(BMICalculator.findCoderWithWorstBMI(coders))<br>|
|assertNotNull| It validates whether the return Value is Not Null| **assertNotNull**(BMICalculator.findCoderWithWorstBMI(coders))<br>|
|assertArrayEquals(expArr,receivedArr)|Comparing 2 Arrays|double[] expectedBMIScores={18.52,29.59,19.53};<br>double[] receivedBMIScores=BMI.getScores(coders);<br>**assertArrayEquals**(expectedBMIScores,receivedBMIScores);<br>|
|assertIterableEquals()|It will check whether the order of elements and values are equal|**assertIterableEquals**(arrList,arrList2);|
|assertTimeout(Duration,executable)|i)Performance Testing of a Method can be tested|**@Test**<br>public void testFindCodersWithWorstBMI(){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;List<Coder> coders=new ArrayList<>();<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for(int i=0;i<10000;i++){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;coders.add(new Coder(i+1.0,10.0+i));<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Executable executable=()->BMI.findCoders(coders);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**assertTimeout**(Duration.ofMillis(20),executable);<br>}<br>|
|assumeTrue|i)This will not fail the TestCase but it will throw the Exception <br>ii)It will prevent the testcase from executing based on this condition<br>|**@Test**<br>public void testExecuteOnlyInProdEnvironment(){<br>**assumeTrue**(this.environment.equals("prod"));<br>List<Coder> coders=new ArrayList<>();<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for(int i=0;i<10000;i++){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;coders.add(new Coder(i+1.0,10.0+i));<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Executable executable=()->BMI.findCoders(coders);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;assertTimeout(Duration.ofMillis(20),executable);<br>}<br>}|


### Junit-4_Vs_Junit-5:

|Junit-5|Junit-4|
|-------|-------|
|@BeforeEach|@Before|
|@AfterEach|@After|
|@BeforeAll|@BeforeClass|
|@AfterAll|@AfterClass|
|@Disabled|@Ignore|
|@Tag|@Category|
|'public' access -Not Mandatory|'public' -required|
|assertThrows(Exception.class,executable)|@Test(expected=Exception.class)|
|assertTimeout(Duration.ofMillis(),executable)|@Test(timeout=1)|
|It supports Java8 features such as Lambda,Streams|--|

### Best_Practices:<br>
i)Each Unit Test should be readable within 30 seconds<br>
ii)Should Fail only when there is a bug in Code<br>
 
### Advantages_Vs_Disadvantages_of_Junit:<br>
**Working Scenarios:**<br>
i)Able to test Static & Instance methods<br>
ii)Able to test the methods by passing parameters and receive return values as a primitive types & object<br>
iii)Logging inside the testing method will be still be logging succesfully<br>

**Scenarios which won't work:**<br>
i)When the testing method is calling Dependency injected objects, the dependency injected object will be null<br>
ii)DB Invocation or External API's can't be invoked for testing purpose as webServer or entire application won't be running while testing unit test cases<br>
iii)For Annotated class, Junit TestCase isn't working as like plain java class<br>

### Reference_Articles:
http://xunitpatterns.com/
      

      