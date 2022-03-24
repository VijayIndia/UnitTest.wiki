We would know the following features
1)Junit5 Support
1)Different Kinds of Mocking <br>
2)Mocking with & without Annotation<br>
3)Mocking an Instance Method<br>
4)Mock Static Methods<br>
4.1)Partial Mocking for Static Method<br>
5)Mocking Private or Scope Variables<br>
6)Differentiate between Two Different mock variables
7)Mock a Variable in a Scope(inside a Method):
7)Mock Constructors<br>
4)Unit Test Private Methods<br>
5)Suppressing a Constructor Method<br>
6)Suppressing a Static Block<br>

**Junit5 Support:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PowerMock doesn't support Junit5 as on 11 May 2020(https://github.com/powermock/powermock/issues/929)<br>
**Different Kinds of Mocking:**<br>
             `Engine engineMock=PowerMockito.mock(Engine.class);// Whole Class is mocked `<br>
             `Car car=PowerMockito.spy(new Car());// Partial Class is mocked `

**Mocking With & Without Annotation:**<br>

          |-------------------------------|-------------------------------------------------------------------|
          |With Annotation                |Without Annotation                                                 |
          |-------------------------------|-------------------------------------------------------------------|
          |  @Mock                        |    Engine engineMock=PowerMockito.mock(Engine.class)              |
          |  Engine engineMock;           |                                                                   |
          | ------------------------------|-------------------------------------------------------------------| 
          |  @Mock                        |                                                                   |
          |  Engine engineMock;           |    Engine engineMock=PowerMockito.mock(Engine.class)              |
          |                               |    Car car=new Car(engineMock);                                   |
          |  @InjectMock                  |                                                                   |
          |  Car car;                     |                                                                   |
          |-------------------------------|-------------------------------------------------------------------|
**Mocking a Instance Method:**<br>
            `Engine engineMock=PowerMockito.mock(Engine.class);//Whole Class is mocked`
            `PowerMockito.when(engine.start()).thenReturn(Engine.STARTED_OK);//Particular Instance method of that class is mocked`
 
**Mocking a Static Method:**<br>
**Step 1:** Add PowerMock-Module-Junit.jar<br>
**Step 2:** PowerMockito.mockStatic(Engine.class);<br>
**Step 3:** Add PowerMockRunner.class <br>
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`@RunWith(PowerMockRunner.class)`<br>
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`public class CarTest{`<br>
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`}`<br>
**Step 4:** Add @PrepareForTest(ClassName)<br>
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`@RunWith(PowerMockRunner.class)`<br>
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`@PrepareForTest(Engine.class)`<br>
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`public class CarTest{`<br>
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`}`<br>        

**Partial Mocking for Static Method:**<br>
            `Car car=PowerMockito.spy(new Car());//Partial Mocking is referred to as Spy`<br>
             `PowerMockito.when(car.getEngineType()).thenReturn(Engine.Type.DIESEL);`

**Mocking Private Variables:**<br>
              
              @Mock
              private Engine engine;

              @InjectMock
              private Car car;

**Differentiate between Two Different mock variables:**     
              public class CarTest{
                   @Mock(name="engine1")
                   private Engine engine1;
                   
                   @Mock(name="engine2") 
                   private Engine engine2;

                   public Car(){
                      this.engine1=engine1;
                      this.engine2=engine2;
                   } 
              }
**Mock a Variable in a Scope(inside a Method):**

**Step 1:** Add the Following jars<br>

   org.mockito:mockito-core:3.3.0<br>
   org.powermock.powermock-core:2.0.0<br>
   org.powermock:powermock-api-mockito2:2.0.0<br>
   org.powermock:powermock-module-junit4:2.0.0<br>
   org.powermock:powermock-module-junit4-rule:2.0.0<br>

**Step 2:** @PrepareForTest(Car.class)<br>
**Step 3:** Mock the Engine class<br>
         &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Engine engineMock=PowerMockito.mock(Engine.class);`<br>
**Step 4:**<br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`PowerMock.expectNew(Engine.class).andReturn(engineMock);`<br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`PowerMock.replay(Engine.class);`<br>
**Step 5:**<br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PowerMockito.when(engine.start()).thenReturn(Engine.STARTED_OK);`<br>

**Suppressing a Constructor Method:**

 **Step 1:** @RunWith(PowerMockRunner.class)<br>
 **Step 2:** @PrepareForTest(Car.class)<br>
 **Step 3:** PowerMockito.suppress(PowerMockito.constructor(Vehicle.class))<br>
 **Step 4:** Engine engine = PowerMockito.mock(Engine.class)<br>

**Suppressing a Static Block:**

**Step 1:** @RunWith(PowerMockRunner.class)<br>
**Step 2:** @SuppressStaticInitializationFor("com.example.training.Vehicle");

Mocking a static Method Steps(latest):

**Step 1:** Add the Following jars<br>

   org.mockito:mockito-core:3.3.0<br>
   org.powermock.powermock-core:2.0.0<br>
   org.powermock:powermock-api-mockito2:2.0.0<br>
   org.powermock:powermock-module-junit4:2.0.0<br>
   org.powermock:powermock-module-junit4-rule:2.0.0<br>

**Step 2:**
        Add @RunWith(PowerMockRunner.class)<br>
        Add @PrepareForTest(StaticClass.class)<br>

Ex:<br>
    @RunWith(PowerMockRunner.class)<br>
    @PrepareForTest(StaticClass.class)<br> 
    public class TestClass <br>       


Step 3:<br>
Inside testMethod<br>
       @Test<br>
       public void testMethod()<br>
        {<br>
           PowerMockito.mockStatic(StaticClass.class);//Class which contains static method<br>
           PowerMockito.when(StaticClass.staticMethod()).thenReturn(mockValue);<br>
        }<br>
  