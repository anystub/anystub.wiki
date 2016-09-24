Welcome to the anystub wiki!

anystub and SpringBoot

There are a fantastic opportunity for those who uses SpringBoot. For your tests you can created your stubbed without creating whole contextApplication manually.

For example you have a business class that indirectly invokes SourceSystem is @Component. It means you have @Bean sourceSystem. 

``` java
// business class
@Component
public class Worker {
    @Autowired
    private SourceSystem sourceSystem;
    public String get() throws IOException {
        return process_response(sourceSystem.get());
    }
}

// remote access component
@Component
public class SourceSystem {
    public String get() throws IOException {
       return remote_call_invokation("http://for-example.com/remote_access");
    }
}
```
It doesn't matter how much processors you have. Thanks SpringBoot you can redefine the bean in your tests. Let's write a test with stubbed SourceSystem.

``` java
@RunWith(SpringRunner.class)
@SpringBootTest
public class WorkerTest {

    @Autowired
    Worker worker;

    @Test
    public void easyTest() throws IOException {
        base.clear();
        assertEquals("fixed", worker.get());
        assertEquals(1, base.times());
    }

    @TestConfiguration
    static class Conf {

        @Bean
        public SourceSystem sourceSystem() {
            Base base = new Base();
            base.init();

            return new SourceSystem("http://localhost:8080") {
                @Override
                public String get() throws IOException {
                    return base.request(() -> super.get(), "root");
                }
            };
        }
    }
}
```
After the first running the stub-file will be created. When you run tests next times response will be reproduced from the stub-file. request to real system will not be sent. You can add the stub-file into your repository and repeat your question at other hosts without access to real system.  
