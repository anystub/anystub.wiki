Welcome to the anystub wiki!


## anystub and SpringBoot
There are a fantastic opportunity for those who use SpringBoot. For your tests you can created your stubbed without creating whole contextApplication manually.

For example you have /// BusinessClass invokes ( Processor (invokes Processor_N)*)? SourceSystem ///. and your SourceSystem is @Component. It means you have @Bean sourceSystem. Thanks SpringBoot you can redefine the bean in your tests.

``` java

@RunWith(SpringRunner.class)
@SpringBootTest
public class WorkerTest {

    @Autowired
    Worker worker;

    @Test
    public void xxTest() throws IOException {
        assertEquals("fixed", worker.get());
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

It doesn't matter how much processors you have. in the test you will use stubbed SourceSystem