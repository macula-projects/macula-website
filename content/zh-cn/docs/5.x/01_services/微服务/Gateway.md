---
aliases: ["/docs/01_services/微服务/gateway/"]
title: "Macula Boot Starter Cloud Gateway"
linkTitle: "Gateway"
weight: 3
manual_content: true

source_repository: "https://github.com/macula-projects/macula-boot"
source_branch: "5.x"
source_commit: "73fe857ab8a08455c49701557de563d752386bbb"
source_paths: ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/pom.xml", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffAutoConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSecurityConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSessionEndpoints.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffRouteBoundaryFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/RedisBffSessionRepository.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/ProtectUrlsEndpointFilter.java", "macula-boot-examples/macula-example-gateway/src/main/resources/static/crypto-demo/request.js", "macula-boot-examples/macula-example-gateway/src/main/resources/static/crypto-demo/crypto-client.js"]
source_refs: [{"repository": "https://github.com/macula-projects/macula-boot", "branch": "5.x", "commit": "de40118a4d1519a7ac3d47373064a89dc5229a63", "paths": ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/pom.xml", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayAutoConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/JwtConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/AddJwtGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/BodyGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/CryptoGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/RmOpaqueTokenEndpointFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/security/CachingReactiveOpaqueTokenIntrospector.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/security/ResourceServerConfiguration.java"]}, {"repository": "https://github.com/macula-projects/macula-boot", "branch": "5.x", "commit": "73fe857ab8a08455c49701557de563d752386bbb", "paths": ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/pom.xml", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffAutoConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSecurityConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSessionEndpoints.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffRouteBoundaryFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/RedisBffSessionRepository.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/ProtectUrlsEndpointFilter.java", "macula-boot-examples/macula-example-gateway/src/main/resources/static/crypto-demo/request.js", "macula-boot-examples/macula-example-gateway/src/main/resources/static/crypto-demo/crypto-client.js"]}]
---

## 概览

Gateway 提供 Token 认证和 URL 授权、HTTP / WebSocket 路由、内部 JWT、接口加解密与签名。当前 5.x 分支快照也支持 SPA BFF 和保护清单加密。

## 组件坐标

```xml

<dependency>
    <groupId>dev.macula.boot</groupId>
    <artifactId>macula-boot-starter-cloud-alibaba</artifactId>
    <version>${macula.version}</version>
</dependency>

<dependency>
<groupId>dev.macula.boot</groupId>
<artifactId>macula-boot-starter-cloud-alibaba-scg</artifactId>
<version>${macula.version}</version>
</dependency>
```

## 使用配置

### 配置示例

#### 网关 application.yml

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: system-api
          uri: lb://system-service
          predicates:
            - Path=/system/**
          filters:
            - StripPrefix=1
  security:
    oauth2:
      resourceserver:
        opaquetoken:
          client-id: ${IAM_CLIENT_ID}
          client-secret: ${IAM_CLIENT_SECRET}
          introspection-uri: http://127.0.0.1:9010/oauth2/introspect
  redis:																# 网关自己的redis配置
    database: 0
    host: 127.0.0.1
    port: 6379
    system:															# macula-cloud的system模块的redis配置
      database: 0
      host: 127.0.0.1
      port: 6379
macula:
  gateway:
    max-cached-body-size: 10MB
    jwt:
      key-store: ${GATEWAY_KEY_STORE}
      key-store-type: ${GATEWAY_KEY_STORE_TYPE:JKS}
      key-store-password: ${GATEWAY_KEY_STORE_PASSWORD}
      key-alias: ${GATEWAY_KEY_ALIAS:jose}
      # key-password 未配置时沿用 KeyStore 密码
    sign-switch: true                       # 接口签名全局开关，默认true
    force-sign: false                       # 是否强制校验指定URL的接口签名，默认false
    crypto-switch: true           			# 接口加解密全局开关，默认true
    force-crypto: false           			# 是否强制校验指定URL的接口要不要加解密，默认false
    protect-urls: 						    # 需要保护的URL，前端可通过/gateway/protect/urls获取
      force-crypto: false                  # 保护清单加密迁移完成后可启用
      crypto:                               # 加密
        - /system/xxx/**
        - /mall/api/v1/xxx/**
      sign:                                 # 签名
        - /system/xxx/*
        - /mall/api/v1/**
    security:
      ignore-urls: /usr/xxx,/bbb/xxx  		# 忽略认证的路径，Ant Path格式
      only-auth-urls: /usr/xx, /bbb/xxx 	# 仅需认证无需鉴权的路径
```

#### SPA BFF application.yml

在基础网关配置上合并其中一种入口配置。普通浏览器在 IAM 登记标准 Web（`WEB_SERVER + BROWSER`）机密客户端，启用授权码与 PKCE S256，客户端认证使用 `client_secret_basic`。需要会话续期时同时启用 `refresh_token` 并确认 IAM 为该客户端签发 Refresh Token。

**单入口**

```yaml
macula:
  gateway:
    bff:
      enabled: true
      origin: https://app.example.com
      idle-timeout: 30m
      absolute-timeout: 8h
      oauth:
        client-id: orders-web
        client-secret: ${BFF_CLIENT_SECRET}
        authorization-uri: https://iam.example.com/oauth2/authorize
        token-uri: https://iam.example.com/oauth2/token
        scopes: [profile]
```

**多入口**

```yaml
macula:
  gateway:
    bff:
      enabled: true
      idle-timeout: 30m
      absolute-timeout: 8h
      clients:
        admin:
          origin: https://admin.example.com
          oauth:
            client-id: admin-web
            client-secret: ${BFF_ADMIN_CLIENT_SECRET}
            authorization-uri: https://iam.example.com/oauth2/authorize
            token-uri: https://iam.example.com/oauth2/token
            scopes: [profile]
        orders:
          origin: https://orders.example.com
          oauth:
            client-id: orders-web
            client-secret: ${BFF_ORDERS_CLIENT_SECRET}
            authorization-uri: https://iam.example.com/oauth2/authorize
            token-uri: https://iam.example.com/oauth2/token
            scopes: [profile]
```

IAM 回调 URI 为每个公开 Origin 加上 `/bff/oauth2/callback`，含实际协议、主机和非默认端口。浏览器访问 `authorization-uri`，网关访问 `token-uri`。按实际授权填写 `scopes`，省略 `openid`。启用 BFF 时只选单入口或多入口之一，缺少必填项或 Origin 重复会导致启动失败。登记名使用小写字母、数字和连字符，用于生成独立 Cookie。空闲和绝对时限默认分别为 30 分钟、8 小时，适用于所有入口。

本机 HTTP 联调使用回环 Origin 和回环 IAM 授权地址，并在 IAM 精确登记回环回调。若网关通过本地 Compose 网络访问 HTTP Token 端点，在 `macula.gateway.bff.local-http-token-host` 指定内部 IAM 服务名，并以该主机配置 `token-uri`。生产入口使用 HTTPS。

### JWT 签名材料

网关在 `macula.gateway.jwt` 下支持 `key-store`（默认 `classpath:jwk/jose.jks`，file/classpath）、`key-store-type`（默认 JKS）、`key-store-password`、`key-alias`（默认 jose）、可选 `key-password`。默认加载保留原资源和密码约定；5.x 签名资源仍由应用提供，不在 Starter 新增私钥。生产应配置独立 RSA 私钥，使用公开内置材料存在身份伪造风险。显式资源、密码或别名错误时启动失败，不回退。

JWKSource 与 JwtEncoder 分别按类型退让，自定义编码器仍可依赖默认 source。密码不进入配置对象 toString 或加载异常。可通过对应 Spring 环境变量覆盖配置，真实凭据不写入仓库。

## 核心功能

### SPA BFF 与 Bearer 共用网关

一套 Gateway 可同时服务多个 SPA 和直接携带 Bearer Token 的客户端。已有 HTTP 路由复用同一套业务路径、URL 授权和内部 JWT 转接。浏览器带同源 Cookie，网关从服务端会话读取并按需续期 OAuth Token。直接接入的客户端仍可在请求头发送 Bearer Token。两条用户链路通过授权后，网关都向下游发送自己签发的内部 JWT。WebSocket 和本地管理端点各自使用独立入口。

自建 Gateway 在应用 POM 中引入 `org.springframework.security:spring-security-oauth2-client`，版本由 Boot 管理。按[配置示例](#spa-bff-applicationyml)登记 IAM Client。入口代理同源提供 SPA，并将 `/bff/**`、业务 API 及启用接口保护时的 `/gateway/protect/key`、`/gateway/protect/urls` 代理到 Gateway。保留公开 Host（含非默认端口）和原有业务路径，清理客户端提交的转发头。

| 浏览器操作 | 契约 |
| --- | --- |
| 顶层导航到 `GET /bff/login` | IAM 登录后回到 `/bff/oauth2/callback`，Gateway 换票并设置 HttpOnly 会话 Cookie |
| `GET /bff/session` | 读取当前用户和 `csrf`。未登录或会话结束返回 401，临时依赖失败返回 503 |
| 同源调用业务 API | 浏览器自动发送 Cookie，写请求加 `X-BFF-CSRF`，使用会话接口返回的值。缺少或错误的 CSRF 返回 403 |
| `POST /bff/logout` | 携带同一 CSRF 头，结束当前入口会话 |

多副本使用同一套登记及共享网关 Redis。会话按公开 Origin 与 OAuth Client ID 隔离，业务转发时移除 Cookie。未登记 Host 访问 BFF 专用端点返回 404。多个 SPA 在同一浏览器联调时，可用不同 HTTPS 端口验证会话独立，Vite 代理使用 `changeOrigin: false`。生产中需要浏览器主机级 Cookie 隔离时使用不同域名。切换单入口至多入口，或变更登记名、Origin、Client 后，用户应重新登录。

### Token认证

将oauth2的token转换为JWT传递给微服务，微服务通过JWT获取用户信息和角色信息。

1. 前端访问gateway接口，在HTTP请求头添加` Authorization Bear xxxxx`
2. gateway收到token后，调用iam服务器的introspect url返回用户信息和角色信息（同时会以token有效期来缓存用户信息）
3. 通过AddJwtFilter将用户信息和角色信息转为JWT Token放入请求头给后续的微服务的安全模块校验认证（JWT也会缓存）

### AK/SK认证

将hmac的签名等信息转为JWT传递给微服务，微服务通过JWT获取用户信息和角色信息。

1. 如果请求携带hmac信息，则校验签名，根据appId检查应用，如果应用有租户ID，则设置到租户上下文
2. 通过AddJwtFilter生成JWT，具体同上

### URL安全

根据用户的角色和URL所需角色对比，控制URL权限。

1. macula-cloud-system模块在维护菜单、角色等信息后会定时将URL和角色关系缓存到redis

2. gateway根据请求URL匹配redis中的URL角色关系找出访问该URL所需角色

3. 根据当前用户的角色列表是否满足上一步的角色要求决定是否放行

{{% alert title="提示" color="primary" %}}

可以配置URL是否认证或者鉴权

{{% /alert %}}



### 定制JWT的Claims

框架开放了JwtClaimsCustomizer接口，可以用来添加你自己的Claim

```java
@Bean
JwtClaimsCustomizer jwtClaimsCustomizer() {
    return builder -> {
        builder.claim("sal", "demo");
        builder.claim("abc", "aaa");
    };
}
```



### 接口的加解密和签名

网关要支持接口加解密和签名的话，首先要实现CryptoService，加解密所需方法。比如接入密钥服务系统。

```java
/**
 * {@code CryptoService} 接口加解密服务
 *
 * @author rain
 * @since 2023/3/22 19:36
 */
public interface CryptoService {

    /**
     * 获取用于加密前端生成的SM4Key的公钥
     *
     * @return 公钥
     */
    String getSm2PublicKey();

    /**
     * 解密前端传过来经过非对称加密的SM4 KEY
     *
     * @param key 加密过的sm4 key
     * @return SM4KEY明文
     */
    String decryptSm4Key(String key);

    /**
     * 加密数据
     *
     * @param plainText 明文
     * @param sm4Key    加密的密钥
     * @return base64密文
     */
    String encrypt(String plainText, String sm4Key);

    /**
     * 解密数据
     *
     * @param secretText base64密文
     * @param sm4Key     解密的密钥
     * @return 明文
     */
    String decrypt(String secretText, String sm4Key);

}
```

本地加解密实现示例如下：

```java
/**
 * {@code CryptoLocaleServiceImpl} 本地加解密服务
 *
 * @author rain
 * @since 2023/3/23 22:01
 */
@Component
@Slf4j
public class CryptoLocaleServiceImpl implements CryptoService, InitializingBean {
    private SM2 sm2;

    @Override
    public String getSm2PublicKey() {
        return HexUtil.encodeHexStr(sm2.getPublicKey().getEncoded());
    }

    @Override
    public String decryptSm4Key(String key) {
        return sm2.decryptStr(key, KeyType.PrivateKey);
    }

    @Override
    public String encrypt(String plainText, String sm4Key) {
        return SmUtil.sm4(sm4Key.getBytes(StandardCharsets.UTF_8)).encryptBase64(plainText);
    }

    @Override
    public String decrypt(String secretText, String sm4Key) {
        return SmUtil.sm4(sm4Key.getBytes(StandardCharsets.UTF_8)).decryptStr(secretText);
    }

    @Override
    public void afterPropertiesSet() throws Exception {
        KeyPair pair = SecureUtil.generateKeyPair("SM2");
        sm2 = SmUtil.sm2(pair.getPrivate(), pair.getPublic());
        if (log.isDebugEnabled()) {
            log.debug("sm2 public key: {}", HexUtil.encodeHexStr(sm2.getPublicKey().getEncoded()));
            log.debug("sm2 private key: {}", HexUtil.encodeHexStr(sm2.getPrivateKey().getEncoded()));
            log.debug("sm4 encrypted key: {}", sm2.encryptBase64("1234567890abcdef", KeyType.PublicKey));
        }
    }
}
```

#### 前端流程

| 端点 | 返回内容 |
| --- | --- |
| `GET /gateway/protect/key` | `Result.data` 中的 SM2 公钥 |
| `GET /gateway/protect/urls` | 加密模式下 `Result.data` 为 SM4 密文，解密后为 `{ crypto: [], sign: [] }` |

先取 SM2 公钥，用它封装随机 SM4 密钥。获取清单时同时发送 `sm4-key` 和 `sym-alg: SM4`，再解密 `Result.data`。业务保护规则匹配使用网关改写前的入口路径。

| 清单请求 | 默认兼容模式 | 强制模式 |
| --- | --- | --- |
| 两个加密头均省略 | 返回明文清单 | `API_CRYPTO_KEY_NOT_EXIST` |
| 两个加密头有效 | 返回加密清单 | 返回加密清单 |
| 加密参数无效或处理失败 | `API_CRYPTO_ERROR` | `API_CRYPTO_ERROR` |

清单响应使用 `Cache-Control: no-store`。清单开关 `macula.gateway.protect-urls.force-crypto` 独立于业务接口的 `macula.gateway.force-crypto`。迁移时先上线支持加密清单的 Gateway，再升级前端并验证其读取密文，最后开启强制模式。需要跨域时，将 `sm4-key` 和 `sym-alg` 加入允许头。多副本应为 CryptoService 配置共享 SM2 密钥，或保证公钥请求和相应加密请求到达同一实例。

前端可复用 [Axios 请求封装](https://github.com/macula-projects/macula-boot/tree/73fe857ab8a08455c49701557de563d752386bbb/macula-boot-examples/macula-example-gateway/src/main/resources/static/crypto-demo)。封装默认请求加密清单，并为当前标签页复用短期 SM4 会话密钥。

- 请求加密
    - 前端对GET的Query参数param1=value1&param2=value2用上述随机串key进行SM4加密（注意param要排序）
    - 前端对POST的JSON Body用上述key进行SM4加密
    - 前端GET请求的加密参数附加在URL?data=xxx中，POST请求的加密参数也是以JSON格式放在data这个key中
    - 加密后以Base64编码（GET请求要encodeURI，Base64含有+=/等符号）
    - 请求头添加sym-alg，标识加密算法SM4
- 请求签名（加密后的，非空参数值才参与签名）
    - 生成当前时间戳，为UTC 1970年1月1日0时开始的毫秒数(Unix 时间戳)
    - 随机生成nonce随机串，注意要保证随机唯一性
    - GET请求签名sha256(path+param1=value1&param2=value2...+key+timestamp+nonce)
    - POST请求签名sha256(POST签名体 = path+param1=value1&param2=value2...+SHA-256=sha256(body))
      +key+timestamp+nonce)
    - SHA256是16进制字符串格式
    - timestamp、signature、nonce、algorithm（默认SHA-256）放入Header
    - 签名算法支持MD2、MD5、SHA-1、SHA-256
- 响应解密
    - 响应体的加密内容在JSON串的data这个key中，使用SM4解密

#### 后端流程

- 验证签名
    - 后端根据URL规则和macula.gateway.force-sign判断是否强制验证签名
    - 后端根据验签规则验证签名，不通过则返回错误
- 请求解密
    - 后端根据macula.gateway.force-crypto判断是否强制加解密，如果请求URL在列表中但是没有携带sm4-key则返回错误
    - 后端解密请求数据，然后将加密的返回数据替换Result的data
- 响应加密
    - 根据需要对响应加密，放入Result的data字段中

### 配置System的Redis

网关的URL与角色对应关系数据、应用数据是缓存在macula-cloud的system模块的redis中，需要配置system的redis。利用多redis配置方式来进行配置：

```java
/**
 * {@code RedisConfiguration} Redis配置
 *
 * @author rain
 * @since 2023/4/21 11:50
 */
@Configuration
public class RedisConfiguration {
    @Bean
    @ConfigurationProperties(prefix = "spring.redis")
    public RedisProperties redisProperties() {
        return new RedisProperties();
    }

    @Bean
    @ConfigurationProperties(prefix = "spring.redis.system")
    public RedisProperties sysRedisProperties() {
        return new RedisProperties();
    }

    @Primary
    @Bean(destroyMethod = "shutdown")
    public RedissonClient redissonClient(ApplicationContext ctx, RedisProperties redisProperties) throws Exception {
        Config config = RedissonConfigBuilder.create().build(ctx, redisProperties, new RedissonProperties());
        return Redisson.create(config);
    }

    @Bean(destroyMethod = "shutdown")
    public RedissonClient sysRedissonClient(ApplicationContext ctx, RedisProperties sysRedisProperties)
        throws Exception {
        Config config = RedissonConfigBuilder.create().build(ctx, sysRedisProperties, new RedissonProperties());
        return Redisson.create(config);
    }

    @Bean(name = "sysRedisTemplate")
    public RedisTemplate<String, Object> sysRedisTemplate(
        @Qualifier("sysRedissonClient") RedissonClient sysRedissonClient) {
        //数据泛型类型
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        //设置连接工厂（Jedis或Lettuce）
        template.setConnectionFactory(new RedissonConnectionFactory(sysRedissonClient));

        //设置key的序列化方式---String
        template.setKeySerializer(RedisSerializer.string());
        template.setHashKeySerializer(RedisSerializer.string());
        //初始化RedisTemplate的参数设置
        template.afterPropertiesSet();
        return template;
    }
}
```

### 开启CORS

```yaml
spring:
  cloud:
    gateway:
      globalcors:  												# 全局CORS配置，适用于所有路由
        cors-configurations:
          '[/**]':  											# 匹配所有路径的请求，这里的'/**'表示所有路径
            allowed-origin-patterns: "*"  # 允许所有来源（使用通配符*），可根据需要限制特定域名
            allowed-methods: "*"  				# 允许所有HTTP方法（GET, POST, PUT, DELETE等），可以指定具体的方法
            allowed-headers: "*"  				# 允许所有请求头，或指定特定请求头
            allow-credentials: true  			# 是否允许客户端发送cookie或其他凭证
            max-age: 1800  								# 预检请求的缓存时间，单位为秒（1800秒=30分钟），在这个时间内，浏览器可以缓存CORS的预检请求结果，不必每次都发送预检请求
        add-to-simple-url-handler-mapping: true  # 是否将CORS配置应用于简单的URL处理器映射（通常用于非路由路径）
```

### 签名材料与缓存边界

签名配置见[使用配置](#使用配置)。

`macula.gateway.max-cached-body-size` 默认 10MB（10 MiB），必须为正且不超过 int 字节容量；限制首次聚合的签名 / 加密 POST、PUT、PATCH 请求，包括未知 Content-Length 的分块请求；已有缓存直接沿用，首次聚合超限返回 HTTP 413。Opaque 身份缓存读取时检查 exp，TTL 使用剩余有效期，无 exp 时最多 5 分钟；阻塞 Redis 调度到 boundedElastic。密钥和请求/响应明文不再写日志。

派生 JWT 键只在原前缀后增加 `id:` / `u:`，保留 5.x 的租户 `a` 段，区分 JWT_ID 与主体名。旧未分类键不回读，按原 TTL 自然过期；撤销继续调用同一 buildKey。应用隔离沿用各网关独立缓存的部署方式。5.x 的 Token 清理入口继续使用本分支协议，不使用 latest 的专用 API Key 回调。

### 签名与缓存验证

| 场景 | 预期结果与定位 |
| --- | --- |
| 独立 KeyStore | 网关成功启动，JWK 公钥与下游验签一致；资源、密码、别名错误应启动失败，先检查挂载路径与配置来源。 |
| 超限加密 / 签名请求 | 首次聚合超过 `max-cached-body-size` 返回 HTTP 413；调大限额前检查业务请求大小与网关内存。 |
| 已到期的 opaque Token | 缓存命中也不能继续复用过期身份；检查 Token 的 `exp` 与内省响应。 |
| 升级后的派生 JWT 缓存 | 使用带 `id:` / `u:` 分类的新键；旧键自然过期，无需通过清空整个 Redis 升级。 |

## 依赖引入

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-gateway</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-loadbalancer</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
    </dependency>

    <dependency>
        <groupId>dev.macula.boot</groupId>
        <artifactId>macula-boot-starter-redis</artifactId>
    </dependency>

    <dependency>
        <groupId>dev.macula.boot</groupId>
        <artifactId>macula-boot-commons</artifactId>
    </dependency>

    <dependency>
        <groupId>com.nimbusds</groupId>
        <artifactId>oauth2-oidc-sdk</artifactId>
    </dependency>

    <dependency>
        <groupId>com.github.ben-manes.caffeine</groupId>
        <artifactId>caffeine</artifactId>
    </dependency>
</dependencies>
```

## 版权说明

- oauth2-oidc-sdk：https://github.com/hidglobal/oauth-2.0-sdk-with-openid-connect-extensions/blob/master/LICENSE.txt
- caffeine：https://github.com/ben-manes/caffeine/blob/master/LICENSE
- spring-cloud-gateway：https://github.com/spring-cloud/spring-cloud-gateway/blob/main/LICENSE.txt
