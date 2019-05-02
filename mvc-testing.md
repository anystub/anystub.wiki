`  
import static org.springframework.security.test.web.servlet.setup.SecurityMockMvcConfigurers.*;
  
@TestConfiguration
    public static class TConfig {

        @Bean
        public MockMvc mockMvc(WebApplicationContext context) {
            return MockMvcBuilders
                    .webAppContextSetup(context)
                    .apply(springSecurity())
                    .build();
        }
...`

`
  <dependency>
            <groupId>org.springframework.security</groupId>
            <artifactId>spring-security-test</artifactId>
            <scope>test</scope>
        </dependency>
`

`
@Configuration
public class LocalSecurityConfiguration extends WebSecurityConfigurerAdapter {

    @Override
    protected void configure(final HttpSecurity http) throws Exception {
        http.authorizeRequests().anyRequest().permitAll().and().csrf().disable();
    }

}
`