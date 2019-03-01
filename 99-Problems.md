#### `Eureka`客户端(fyl-user-service)无法调用`Controller`方法，莫名其妙跳到 `/login`
由于之前在父pom.xml中引入了
```
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
```
导致`security`在没有配置任何拦截的情况下执行默认拦截器。去掉引用，然后 `maven-reimport`即可
总结：starter不能乱用。会自动加载某些功能。