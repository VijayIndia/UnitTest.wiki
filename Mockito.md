**Need for Mocking:**<br>
          &nbsp;&nbsp;&nbsp;&nbsp;Inorder to test a particular unit of code in Isolation, we need mocking<br>

**Stubbing Vs Mocking:**
|Stubbing|Mocking|
|--------|-------|
|1. It was Used in the past,but no longer used|1.Its the advanced form of Stubbing|
|2.Dummy implementation of the Dependency Method(Method calls made by the MethodTobeTested internally)|2.Creating Objects to simulate the behaviour of real objects|
|3.**Disadvantages:**<br> &nbsp;&nbsp;&nbsp;&nbsp;i)Maintenance of Stub is difficult-Adding or changing logic needs to be updated frequently<br>&nbsp;&nbsp;&nbsp;&nbsp;ii)Different data needs to be returned on dynamic needs is difficult to implement|3.**Advantages:**<br>i)When a method is not mocked but if its invoked it will return a default value ii)It offers more functionality than Stubbing<br>iii)We can know how many times a particular mock method has been invoked<br>|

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
|Setting Expectations |Example|Description|   
|---------------------|----|-----|
|when().thenReturn()|**when**(methodInvocation)<br>.**thenReturn**(value1)|When method is invoked returns value1(all times)|        
|when().thenReturn().thenReturn()|**when**(methodInvocation)<br>.**thenReturn**(value1).thenReturn(value2)|When method is invoked returns value1(1st time)<br> value2(2nd time)|
|when(method(anyInt())).thenReturn()|**when**(methodInvocation(anyInt()))<br>.**thenReturn**(value1)|When method is invoked with any Integer,then return value1(all times)|
|when(method(anyInt()).thenThrow())|**when**(methodInvocation(anyInt())<br>.**thenThrow**(<br>new RuntimeException("Error Msg")<br>)|When method is invoked with any Integer,then it throws UserDefinedException |
|given().willReturn()|**given**(methodInvocation)<br>.**willReturn**(value1)|i)Its a BDD Style of when().thenReturn()<br>ii)When method is invoked returns value1(all times)|

**Step 3:Verifying:**
  
|Usage|Example|Reason|
|-----|---|---|
|**verify**(mockName)<br>.dependentMethod(paramValueToCheck)|**verify**(todoServiceMock)<br>.deleteTodo("Learn To Dance")|Verify whether the DependentMethod has been called with a Particular Parameter|
|**verify**(mockName,**never**())<br>.dependentMethod(paramValueToCheck)|**verify**(todoServiceMock,**never()**)<br>.deleteTodo("Learn To Dance")|Verify whether the DependentMethod has not been called with that Particular Parameter|
|**verify**(mockName,**times**())<br>.dependentMethod(paramValueToCheck)|**verify**(todoServiceMock,**times(1)**)<br>.deleteTodo("Learn To Dance")|Verify whether the DependentMethod has been called with that Particular Parameter ,'n' Number of times|
|**verify**(mockName,**atLeastOnce**())<br>.dependentMethod(paramValueToCheck)|**verify**(todoServiceMock,**atLeastOnce()**)<br>.deleteTodo("Learn To Dance")|Verify whether the DependentMethod has been called with that Particular Parameter at least Once|
|**verify**(mockName,**atLeast**(numberOfTimes))<br>.dependentMethod(paramValueToCheck)|**verify**(todoServiceMock,**atLeast(5)**)<br>.deleteTodo("Learn To Dance")|Verify whether the DependentMethod has been called with that Particular Parameter at least certain number of times|

We cover the following scenarios

i)Stubs

ii)Spy

iii)Basic Mocking

iv)Verification

v)Matchers

vi)Argument Captures

vii)MockitoJunitRunner

viii)MockitoJunitRule
 

**Mockito Vs EasyMock:**<br>

|Mockito|EasyMock|
|-------|--------|
|It has **nice-mock** feature,i.e when not mocked returns default value|It doesn't have that feature|

