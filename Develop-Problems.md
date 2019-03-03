#### 1.`Eureka`客户端(fyl-user-service)无法调用`Controller`方法，莫名其妙跳到 `/login`
由于之前在父pom.xml中引入了
```
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
```
导致`security`在没有配置任何拦截的情况下执行默认拦截器。去掉引用，然后 `maven-reimport`即可
总结：starter不能乱用。会自动加载某些功能。
#### 2.`Eureka Client`为什么注册出现错误：401?
`SpringCloud`版本问题，注意区别。新版的需要增加相应的配置类
```
@EnableWebSecurity
@Configuration
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        //关闭csrf
        http.csrf().ignoringAntMatchers("/eureka/**");
        //开启认证
        http.authorizeRequests().anyRequest().authenticated().and().httpBasic();
    }
}
```
#### 2.`Config Client`访问`CONFIG-CLIENT-SERVER/refresh`为什么会返回404?
先确定是否引入`spring-boot-starter-actuator`
```
   <dependency>
     <groupId>org.springframework.boot</groupId>
     <artifactId>spring-boot-starter-actuator</artifactId>
   </dependency>
```
`SpringBoot2.0+`方式和`SpringBoot1.0+`不一样，由于项目使用的是2.0，所以配置方式如下：`Config Server`,`Config Client`的`bootstrap.yml`都加上
```
management:
  endpoints:
    web:
      exposure:
        include: '*'
```
访问：http://localhost:8081/actuator/refresh （POST）