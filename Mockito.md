**Need for Mocking:**<br>
          &nbsp;&nbsp;&nbsp;&nbsp;Inorder to test a particular unit of code in Isolation, we need mocking<br>

**Stubbing Vs Mocking:**
|Stubbing|Mocking|
|--------|-------|
|1. It was Used in the past,but no longer used|1.Its the advanced form of Stubbing|
|2.Dummy implementation of the Dependency Method(Method calls made by the MethodTobeTested internally)|2.Creating Objects to simulate the behaviour of real objects|
|3.**Disadvantages:**<br> &nbsp;&nbsp;&nbsp;&nbsp;i)Maintenance of Stub is difficult-Adding or changing logic needs to be updated frequently<br>&nbsp;&nbsp;&nbsp;&nbsp;ii)Different data needs to be returned on dynamic needs is difficult to implement|3.**Advantages:**<br>i)When a method is not mocked but if its invoked it will return a default value ii)It offers more functionality than Stubbing<br>iii)We can know how many times a particular mock method has been invoked<br>|

**Mockito Requirements:**<br>

         <!-- To support Mockito -->
         <dependency>
               <groupId>org.mockito</groupId>
               <artifactId>mockito-all</artifactId>
               <version>1.10.19</version>
               <scope>test</scope>
         </dependency>
         <!-- To support Hamcrest Syntax for assertThat function-->
         <dependency>
               <groupId>org.hamcrest</groupId>
               <artifactId>hamcrest-library</artifactId>
               <version>1.3</version>
               <scope>test</scope>
         </dependency>


**Prerequisites:**

|Configure Static Imports for Mockito Packages|
|------------------------------------|
|org.junit.Assert |
|org.mockito.BDDMockito |
|org.mockito.Mockito |
|org.hamcrest.Matchers |
|org.hamcrest.CoreMatchers |

**Mocking involves 3 Steps:**

|Steps | Example|
|-------------------------|-------|
|**Step 1:** Stubbing(Mocking) | TodoService todoServiceMock = **mock**(TodoServic.class) |
|**Step 2:** Setting Expectations(when,thenReturn,thenThrow) | **when**(todoServiceMock.retriveTodos("Dummy"))**.thenReturn**(todos));|
|**Step 3:** Verifying(verify,matchers etc) |**verify**(todoServiceMock).deleteTodo("Learn To Dance")|

**Step 1:Different Ways of Mocking:**<br>
|Methods|Examples|
|-----------|----------------|
|Annotations|**@Mock**<br>TodoService todoServiceMock;|
|Static Functions|TodoService todoServiceMock = **mock**(TodoServic.class)|

**Step 2:Setting Expectations:**<br>
|Setting Expectations |Description|Example|   
|---------------------|----|-----|
|when().thenReturn()|When method is invoked returns value1(all times)|**when**(methodInvocation)<br>.**thenReturn**(value1)|
|when().thenReturn().thenReturn()|When method is invoked returns<br> value1(1st time)<br> value2(2nd time)|**when**(methodInvocation)<br>.**thenReturn**(value1).thenReturn(value2)|
|when(method(anyInt())).thenReturn()|When method is invoked with any Integer,then return value1(all times)|**when**(methodInvocation(anyInt()))<br>.**thenReturn**(value1)|
|when(method(anyInt()).thenThrow())|When method is invoked with any Integer,then it throws UserDefinedException |**when**(methodInvocation(anyInt())<br>.**thenThrow**(<br>new RuntimeException("Error Msg")<br>)|
|when(method(any(*.class))).thenReturn(1)|When method is invoked with Order class object,then Return value1(alltimes)|**when**(methodInvocation(**any**(Order.class))).**thenReturn**(1)|
|given().willReturn()|i)Its a BDD Style of when().thenReturn()<br>ii)When method is invoked returns value1(all times)|**given**(methodInvocation)<br>.**willReturn**(value1)|
|stub().toReturn()|||
|doNothing().when().methodName()|i)When a Method is called <br> return nothing (all times)|**doNothing()<br>.when(mock)**<br>.methodName()|
|doThrow().when().methodName()|i)i)When a Method is called <br> throw Exception(all times)|**doThrow()<br>.when(mock)**<br>.methodName()|
|doNothing().doThrow().when().methodName()|i)When a Method is called <br> return nothing (1st time)<br> return Exception(2nd time)<br>|**doNothing()<br>.doThrow(Exception.class)<br>.when(mock)**<br>.methodName()|

**Step 3:Verifying:**
  
|Usage|Example|Reason|
|-----|---|---|
|final **InOrder** inOrderObj = **inOrder**(mockName);<br>inOrderObj.verify(mockName).methodName(value)|i)**Inorder Verifier - Single Mock**,its used to maintain the order of execution of Verify method<br>|final **InOrder** singleInOrder=**inOrder**(daoMock);<br>singleInOrder.**verify**(daoMock).fetchBookById(1);<br>singleInOrder.verify(daoMock).fetchBookById(2);|
|final **InOrder** inOrderObj = **inOrder**(mockName);<br>inOrderObj.verify(mockName).methodName(value)|i)**Inorder Verifier - Multi Mock**,its used to maintain the order of execution of Verify method even with multiple mocks<br>|final **InOrder** multipleInOrder=**inOrder**(daoMock,logger1Mock,logger2Mock);<br>multipleInOrder.**verify**(daoMock).fetchBookById(1);<br>multipleInOrder.**verify**(daoMock).fetchBookById(2);<br>multipleInOrder.**verify**(logger1Mock).logToOut(anyString());<br>multipleInorder.**verify**(logger2Mock).logToErr(anyString());<br>|
|**verify**(mockName)<br>.dependentMethod(paramValueToCheck)|Verify whether the DependentMethod has been called with a Particular Parameter|**verify**(todoServiceMock)<br>.deleteTodo("Learn To Dance")|
|**then**(mockName)<br>.**should**()<br>.dependentMethod(paramValueToCheck)|i)Its the BDD Syntax of Verify.<br>ii)Verify whether the DependentMethod has been called with a Particular Parameter|**then**(todoServiceMock)<br>.**should**()<br>.deleteTodo("Learn To Dance")|
|**verify**(mockName,**never**())<br>.dependentMethod(paramValueToCheck)|Verify whether the DependentMethod has not been called with that Particular Parameter|**verify**(todoServiceMock,**never()**)<br>.deleteTodo("Learn To Dance")|
|**then**(mockName)<br>.**should(never**())<br>.dependentMethod(paramValueToCheck)|i)Its the BDD Syntax of Verify..never()<br>ii)Verify whether the DependentMethod has not been called with that Particular Parameter|**then**(todoServiceMock)<br>.**should(never())**<br>.deleteTodo("Learn To Dance")|
|**verify**(mockName,**times**())<br>.dependentMethod(paramValueToCheck)|Verify whether the DependentMethod has been called with that Particular Parameter ,'n' Number of times|**verify**(todoServiceMock,**times(1)**)<br>.deleteTodo("Learn To Dance")|
|**verify**(mockName,**atLeastOnce**())<br>.dependentMethod(paramValueToCheck)|Verify whether the DependentMethod has been called with that Particular Parameter atleast Once|**verify**(todoServiceMock,**atLeastOnce()**)<br>.deleteTodo("Learn To Dance")|
|**verify**(mockName,**atLeast**(numberOfTimes))<br>.dependentMethod(paramValueToCheck)|Verify whether the DependentMethod has been called with that Particular Parameter atleast certain number of times|**verify**(todoServiceMock,**atLeast(5)**)<br>.deleteTodo("Learn To Dance")|
|**verifyNoMoreInteractions**(mockName)|Once all Verify() methods succeed,if we need to check that no more dependent method invocations happens,then we need to use this|verify(mock1).method1(value);//Succedded<br>verify(mock1).method2(value);//Succedded<br>verify(mock2).method3(value);//Succedded<br>verify(mock2).method4(value);//Succedded<br>**verifyNoMoreInteractions**(mock1);//Verifies mock1 has no invocations other than method1 & method2<br>**verifyNoMoreInteractions**(mock2);//Verifies mock2 has no invocations other than method3 & method4<br>|

**Argument Captors:**<br>

There are 3 Steps for Capturing the value of an Argument.It varies when its executed once and multiple times<br>

**Method executed only once:**
|Steps |Syntax|
|------|------|
|Step 1:Declare Argument Captor| **ArgumentCaptor<String>** stringArgumentCaptor =**ArgumentCaptor.forClass(**String.class**)**; |
|Step 2:Declare Argument Captor on Specific Method call|then(mock).should().deleteTodo(**stringArgumentCaptor.capture()**);|
|Step 3:Capture Argument|assertThat(**stringArgumentCaptor.getValue()**,is("Learn to Dance"));|

**Method executed 'n' number of times:**
|Steps |Syntax|
|------|------|
|Step 1:Declare Argument Captor| **ArgumentCaptor<String>** stringArgumentCaptor =**ArgumentCaptor.forClass(**String.class**)**; |
|Step 2:Declare Argument Captor on Specific Method call|then(mock).should(**times(2)**).deleteTodo(**stringArgumentCaptor.capture()**);|
|Step 3:Capture Argument|assertThat(**stringArgumentCaptor.getAllValues()**.size(),is(2));|

**Annotation Vs Static function:**<br>
|Annotation|Annotation Example|Static function|
|----------|---------------|---------------|
|@RunWith<br>(MockitoJUnitRunner.class)|i)It will make sure all Mocks are created and Autowired into InjectMocks properly<br>ii)1 junit class can have only 1 @RunWith junitRunner<br>ii)it will run before and after the test cases are run|@Before<br>public void setup(){<br> &nbsp;&nbsp;&nbsp;&nbsp;**MockitoAnnotations.initMocks(this)**;<br>}|
|@Rule|i)Its the most preferred format than JunitRunner.class<br>ii)While using @Rule ,you can remove the @RunWith a annotation from code<br>ii)It will support multiple JunitRunner at the same time<br>ii)Just like MockitoJunitRunner,it will also run before and after the test classes are run|**@Rule**<br>public MockitoRule mockitoRule=MockitoJunit.rule();<br>//Its the equivalent of @RunWith(MockitoJUnitRunner.class)|
|@Mock|i)It will make sure the whole class is **completely mocked**<br><br>import org.mock.Mock;<br>**@RunWith(MockitoJunitRunner.class)**<br>public class MockitoTest{<br>&nbsp;&nbsp;&nbsp;&nbsp;**@Mock**<br>&nbsp;&nbsp;&nbsp;&nbsp;TodoService todoServiceMock;<br>}|TodoService todoServiceMock=mock(TodoService.class);|
|@Spy|i)It will make sure the class is **partially mocked**<br>ii)Spy is used in legacy system,where we don't have access to certain dependencies.<br><br>import static org.mockito.Mockito.spy;<br>**@Spy**<br>List arrayListSpy;<br>|List arrayListSpy=spy(ArrayList.class)|
|@InjectMock|import org.mock.Mock;<br>**@RunWith(MockitoJunitRunner.class)**<br>public class MockitoTest{<br>&nbsp;&nbsp;&nbsp;&nbsp;**@Mock**<br>&nbsp;&nbsp;&nbsp;&nbsp;TodoService todoServiceMock;<br>&nbsp;&nbsp;&nbsp;&nbsp;**@InjectMock**<br>&nbsp;&nbsp;&nbsp;&nbsp;TodoBusinessImpl todoBusImpl;<br>}|TodoService todoServiceMock=mock(TodoService.class);<br>TodoBusinessImpl todoBusImpl=new TodoBusinessImpl **(todoServiceMock)** ;|
|@Captor|import org.mock.Mock;<br>**@RunWith(MockitoJunitRunner.class)**<br>public class MockitoTest{<br>&nbsp;&nbsp;&nbsp;&nbsp;**@Captor**<br>&nbsp;&nbsp; ArgumentCaptor\<String\> strArg;<br>}|ArgumentCaptor\<String\> stringArgumentCaptor=ArgumentCaptor.forClass(String.class); ||

**Argument Matchers:**<br>

|Arguments|Example|Explanation|
|---|----|------------|
|argThat(lambda)|**argThat**(argument->argument.equals(42))|Pass Executable Parameter|
|isNull()|<br>when(obj.method(**isNull()**))<br>.thenThrow(IllegalArgumentException.class);<br><br>obj.hasBookWithId(null);|Check whether null parameter is passed|
|Custom Arguments|public static class MyArgument implements ArgumentMatcher\<Integer\>{<br>&nbsp;&nbsp;&nbsp;&nbsp;@Override<br>&nbsp;&nbsp;&nbsp;&nbsp;public boolean matches(Integer argument){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return argument!=null && argument>0;<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>}||


**Best Practices:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)F.I.R.S.T Principle -**F**ast **I**ndependent **R**epeatable **S**elfValidating **T**imely<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Test Doubles-Mocking the real object and a stunt double is helping to perform the unit Test<br>

**Mockito Vs EasyMock:**<br>

|Mockito|EasyMock|
|-------|--------|
|It has **nice-mock** feature,i.e when not mocked returns default value|It doesn't have that feature|

**Disadvantages of Mockito:**<br>

1.Can't mock a static method<br>
2.Can't mock Constructors<br>
3.Can't mock equals() ,hashCode()<br>
4.Can't mock final Methods/Class<br>
5.Can't mock Private methods<br>
