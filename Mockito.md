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
|2.Dummy implementation of the Dependency Method|2.|
|3.**Disadvantages:**<br> &nbsp;&nbsp;&nbsp;&nbsp;i)Maintenance of Stub is difficult-Adding or changing logic needs to be updated<br>&nbsp;&nbsp;&nbsp;&nbsp;ii)Different data needs to be returned on dynamic needs||
|4.||

**Mocking involves 3 Steps:**<br>
     &nbsp;&nbsp;&nbsp;&nbsp;i)Stubbing(Mocking)<br>
     &nbsp;&nbsp;&nbsp;&nbsp;ii)Setting Expectations(when,thenReturn,thenThrow)<br>
     &nbsp;&nbsp;&nbsp;&nbsp;iii)Verifying(verify,matchers etc)<br>

**Ways to use Mockito:**<br>
     &nbsp;&nbsp;&nbsp;&nbsp;i)Annotation (@Mock,@InjectMocks)<br>
     &nbsp;&nbsp;&nbsp;&nbsp;ii)Static Method (Mockito.mock())<br>


      

We cover the following scenarios

i)Stubs

ii)Spy

iii)Basic Mocking

iv)Verification

v)Matchers

vi)Argument Captures

vii)MockitoJunitRunner

viii)MockitoJunitRule
 