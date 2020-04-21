**Uses of Mocking:**<br>
          Mocking We test unit in Isolation<br>

**Terminologies:**<br>

| Terminology| Explanation|
|------------|------------|
|MethodTobeTested|Method which needs to be unit-tested|
|DependencyMethod|Method calls made by the MethodTobeTested|

**Stubbing Vs Mocking:**
|Stubbing|Mocking|
|--------|-------|
|1. It was Used in the past,but no longer used|1.Its the advanced form of Stubbing|
|2.Dummy implementation of the Dependency Method|2.Creating Objects to simulate the behaviour of real objects|
|3.**Disadvantages:**<br> &nbsp;&nbsp;&nbsp;&nbsp;i)Maintenance of Stub is difficult-Adding or changing logic needs to be updated<br>&nbsp;&nbsp;&nbsp;&nbsp;ii)Different data needs to be returned on dynamic needs|3.**Advantages:**<br>i)When a method is not mocked but if its invoked it will return a default value ii)It offers more functionality than Stubbing<br>iii)We can know how many times a particular mock method has been invoked<br>|

|Configure Static Imports for Mockito|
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
|**Step 3:** Verifying(verify,matchers etc) ||

**Ways to use Mockito:**<br>
     &nbsp;&nbsp;&nbsp;&nbsp;i)Annotation (@Mock,@InjectMocks)<br>
     &nbsp;&nbsp;&nbsp;&nbsp;ii)Static Method (Mockito.mock())<br>

|Annotations|Static Functions|
|-----------|----------------|
|**@Mock**<br>TodoService todoServiceMock;|TodoService todoServiceMock = **mock**(TodoServic.class)|
           

We cover the following scenarios

i)Stubs

ii)Spy

iii)Basic Mocking

iv)Verification

v)Matchers

vi)Argument Captures

vii)MockitoJunitRunner

viii)MockitoJunitRule
 