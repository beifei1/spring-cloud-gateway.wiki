##### spring-cloud-gateway-core的自动装载配置

在core中的resources/META-INF下的spring.factories,可以看到gateway共加载了如下的自动配置类

```properties
# Auto Configure
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
org.springframework.cloud.gateway.config.GatewayClassPathWarningAutoConfiguration,\
org.springframework.cloud.gateway.config.GatewayAutoConfiguration,\
org.springframework.cloud.gateway.config.GatewayLoadBalancerClientAutoConfiguration,\
org.springframework.cloud.gateway.config.GatewayNoLoadBalancerClientAutoConfiguration,\
org.springframework.cloud.gateway.config.GatewayMetricsAutoConfiguration,\
org.springframework.cloud.gateway.config.GatewayRedisAutoConfiguration,\
org.springframework.cloud.gateway.discovery.GatewayDiscoveryClientAutoConfiguration
```

**GatewayClassPathWarningAutoConfiguration**

加载检查spring-cloud是否错误的导入spring-boot-starter-web，[链接]( https://github.com/beifei1/spring-cloud-gateway/blob/2.0.x/spring-cloud-gateway-core/src/main/java/org/springframework/cloud/gateway/config/GatewayClassPathWarningAutoConfiguration.java)

**GatewayLoadBalancerClientAutoConfiguration**

加载负载均衡自动化配置 [链接](https://github.com/beifei1/spring-cloud-gateway/blob/2.0.x/spring-cloud-gateway-core/src/main/java/org/springframework/cloud/gateway/config/GatewayLoadBalancerClientAutoConfiguration.java)

**GatewayRedisAutoConfiguration**

Redis自动化配置，利用RedisRatelimit实现限流功能，gateway自身限流功能，此外还可以通过令牌桶算法自定义fitler实现限流 [链接](https://github.com/beifei1/spring-cloud-gateway/blob/2.0.x/spring-cloud-gateway-core/src/main/java/org/springframework/cloud/gateway/config/GatewayRedisAutoConfiguration.java)

**GatewayAutoConfiguration**

