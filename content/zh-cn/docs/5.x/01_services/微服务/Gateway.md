---
aliases: ["/docs/01_services/微服务/gateway/"]
title: "Macula Boot Starter Cloud Gateway"
linkTitle: "Gateway"
weight: 3
manual_content: true

source_repository: "https://github.com/macula-projects/macula-boot"
source_branch: "5.x"
source_commit: "585decc5a475d0a6c81ac0dcdc4d430e7389e684"
source_paths: ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/pom.xml", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffAutoConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSecurityConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSessionEndpoints.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffRouteBoundaryFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/RedisBffSessionRepository.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/ProtectUrlsEndpointFilter.java", "macula-boot-examples/macula-example-gateway/src/main/resources/static/crypto-demo/request.js", "macula-boot-examples/macula-example-gateway/src/main/resources/static/crypto-demo/crypto-client.js"]
source_refs: [{"repository": "https://github.com/macula-projects/macula-boot", "branch": "5.x", "commit": "de40118a4d1519a7ac3d47373064a89dc5229a63", "paths": ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/pom.xml", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayAutoConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/JwtConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/AddJwtGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/BodyGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/CryptoGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/RmOpaqueTokenEndpointFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/security/CachingReactiveOpaqueTokenIntrospector.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/security/ResourceServerConfiguration.java"]}, {"repository": "https://github.com/macula-projects/macula-boot", "branch": "5.x", "commit": "73fe857ab8a08455c49701557de563d752386bbb", "paths": ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/pom.xml", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffAutoConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSecurityConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSessionEndpoints.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffRouteBoundaryFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/RedisBffSessionRepository.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/ProtectUrlsEndpointFilter.java", "macula-boot-examples/macula-example-gateway/src/main/resources/static/crypto-demo/request.js", "macula-boot-examples/macula-example-gateway/src/main/resources/static/crypto-demo/crypto-client.js"]}, {"repository": "https://github.com/macula-projects/macula-boot", "branch": "5.x", "commit": "73fe857ab8a08455c49701557de563d752386bbb", "paths": ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/JwtConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/AddJwtGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/NimbusJwkSetEndpointFilter.java", "macula-boot-starters/macula-boot-starter-security/src/main/java/dev/macula/boot/starter/security/config/ResourceServerConfiguration.java", "macula-boot-examples/macula-example-gateway/src/main/resources/jwk/jose.jks"]}, {"repository": "https://github.com/macula-projects/macula-boot", "branch": "5.x", "commit": "a402f24c53a126e96851f825ecc6aa7ba48fc304", "paths": ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/pom.xml", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffAutoConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffRequestBoundaryFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSessionEndpoints.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSessionAuthenticationConverter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSessionService.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffOAuth2LoginHandlers.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffRouteBoundaryFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/RedisBffSessionRepository.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/security/jwt/SigningKeyProvider.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/security/jwt/KeyStoreSigningKeyProvider.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffClientRegistration.java"]}, {"repository": "https://github.com/macula-projects/macula-boot", "branch": "5.x", "commit": "585decc5a475d0a6c81ac0dcdc4d430e7389e684", "paths": ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffOAuth2LoginHandlers.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSessionService.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/RedisBffSessionRepository.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/test/java/dev/macula/boot/starter/cloud/gateway/bff/BffGatewayIT.java"]}]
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
        - id: business-api
          uri: lb://business-service
          predicates:
            - Path=/api/**
          filters:
            - StripPrefix=1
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

<span id="jwt-签名材料"></span>

### JWT 签名材料与 JWKS

Gateway 使用 JKS 中的 RSA 私钥签发内部 RS256 JWT，并通过 `GET /oauth2/jwks` 发布对应的公钥，供下游服务验签。

Macula Boot `5.x` 保留兼容默认值。应用未显式设置时，Gateway 从应用运行时 classpath 加载 `jwk/jose.jks`，使用 `jose` 别名和历史默认密码。该文件须由应用提供，分支上的示例与项目模板附带演示文件。使用此路径会记录启动告警。生产部署应显式配置独立私钥库与密码。文件、密码或私钥条目错误会导致启动失败。

#### 生成并检查 JKS

在有 JDK 的受控机器上运行 `keytool`。下例将一对 RSA 密钥和自签名证书写入同一 `PrivateKeyEntry`。使用新的文件名，保留原私钥库以便回滚。

```bash
umask 077
keytool -genkeypair \
  -alias jose \
  -keyalg RSA -keysize 3072 -sigalg SHA256withRSA \
  -validity 365 \
  -dname "CN=application-gateway-jwt" \
  -storetype JKS -keystore gateway-jwt.jks

keytool -list -v -alias jose -storetype JKS -keystore gateway-jwt.jks
```

按提示输入私钥库密码。私钥条目密码提示直接回车时使用同一密码，对应 YAML 中省略 `key-password`。检查输出中的别名为 `jose`、条目类型为 `PrivateKeyEntry`、公钥算法为 RSA。自签名证书随私钥条目保存，供 Gateway 提取公钥，网关对下游 JWT 使用 RS256 签名。HTTPS 监听证书由部署单独配置。命令选项见 [JDK keytool 文档](https://docs.oracle.com/en/java/javase/21/docs/specs/man/keytool.html)。

#### 网关 JWT application.yml

将下列配置合并到网关的 `application.yml`。已有 `spring.security.oauth2.resourceserver.opaquetoken` 配置照常用来访问 IAM，在同一 `resourceserver` 节点下添加 `jwt`。

```yaml
macula:
  gateway:
    jwt:
      key-store: file:/run/secrets/macula/gateway-jwt.jks
      key-store-type: JKS
      key-store-password: ${GATEWAY_KEY_STORE_PASSWORD}
      key-alias: jose
      # 仅在 JKS 私钥条目密码独立时取消注释，并注入对应环境变量。
      # key-password: ${GATEWAY_KEY_PASSWORD}
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://127.0.0.1:9010
```

使用这段配置时，部署环境需提供 YAML 引用的密码。

#### JKS 挂载与密码注入

将上一步生成的 `gateway-jwt.jks` 放到部署目录的 `secrets/` 下，保留 Gateway 运行账号的读取权限。将下列挂载和密码配置合并到现有 `compose.yaml`。

```yaml
services:
  application-gateway:
    volumes:
      - ./secrets/gateway-jwt.jks:/run/secrets/macula/gateway-jwt.jks:ro
    environment:
      GATEWAY_KEY_STORE_PASSWORD: ${GATEWAY_KEY_STORE_PASSWORD:?请注入 JKS 密码}
      # 独立条目密码场景下，同时启用网关 YAML 中的 key-password。
      # GATEWAY_KEY_PASSWORD: ${GATEWAY_KEY_PASSWORD:?请注入私钥条目密码}
```

`GATEWAY_KEY_STORE_PASSWORD` 由部署环境注入，填生成 JKS 时输入的私钥库密码。直接运行 JVM 时仍从部署环境注入密码，在网关的 `application.yml` 中把 `key-store` 改为 JVM 进程可读的绝对路径，例如 `file:/etc/macula/gateway-jwt.jks`。

<span id="下游-bff--service-applicationyml"></span>

#### 下游 JWKS 验签配置

在各下游应用的 `application.yml` 中，将 `jwk-set-uri` 配置为从下游可访问的应用网关地址。示例使用 Compose 服务名 `application-gateway` 和容器内端口 `8080`。

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          jwk-set-uri: http://application-gateway:8080/oauth2/jwks
          # 确认实际 JWT 的 iss 一致后，可启用签发者校验
          # issuer-uri: http://127.0.0.1:9010
```

#### 配置项与生效条件

| 配置项 | 用法 |
| --- | --- |
| `macula.gateway.jwt.key-store` | 取值为 Gateway 进程看到的资源位置。打包资源可用 `classpath:jwk/gateway-jwt.jks` |
| `macula.gateway.jwt.key-store-type` | 默认 `JKS`。使用 PKCS#12 文件时设为 `PKCS12`，以实际生成格式为准 |
| `macula.gateway.jwt.key-store-password` | 读取私钥库的密码，示例从 `GATEWAY_KEY_STORE_PASSWORD` 注入 |
| `macula.gateway.jwt.key-alias` | 默认 `jose`，必须与 RSA 私钥条目别名一致 |
| `macula.gateway.jwt.key-password` | JKS 的私钥条目使用独立密码时才取消示例中的注释，并通过 `GATEWAY_KEY_PASSWORD` 注入。省略该属性时沿用私钥库密码 |
| 网关 `spring.security.oauth2.resourceserver.jwt.issuer-uri` | 认证身份未带 `iss` 时用于填充，默认 `http://127.0.0.1:9010`。身份已带 `iss` 时保留原值 |

同一网关的多个副本使用同一份签名密钥和别名。设置下游 `issuer-uri` 会校验实际 JWT 的 `iss`，启用前确认所有接入身份的签发者符合预期。Gateway 验证外部 Token 仍使用 IAM 的 `opaquetoken.introspection-uri`。

#### 自定义签名密钥来源

`5.x` 当前分支可提供 `SigningKeyProvider` Bean，从密钥来源返回含 RSA 私钥的 `RSAKey`。默认 JWKSource 和编码器共用该密钥。应用也可通过 `JWKSource<SecurityContext>` 或 `JwtEncoder` Bean 覆盖对应装配。仅替换编码器时，默认 JWKSource 仍会初始化，所发布的公钥必须能验证编码器实际签发的 JWT。

#### 验证与更换签名密钥

1. 启动 Gateway。从下游网络请求 `GET /oauth2/jwks`，确认 JSON 的 `keys` 中有 RSA 公钥，例如 `kty`、`n`、`e`，且没有私钥参数 `d`。负载均衡后面的各副本应发布相同公钥。
2. 用已授权的外部身份通过 Gateway 调用一个受保护业务接口，确认下游验签和业务授权成功。以业务请求成功作为联调验收结果。
3. 若启动即失败，核对挂载路径、权限、格式、两种密码和别名。若仅下游返回 401，核对 JWKS 指向的 Gateway、当前公钥和下游公钥缓存；启用了签发者验证时，同时核对实际 `iss`。

默认加载器在启动时读取私钥库，替换文件后需要重启。默认 JWKS 只发布当前公钥，同一网关的旧、新密钥混跑时可能验签失败。更换密钥时协调切换网关副本，只处理受影响的派生 JWT 缓存，并确认下游公钥缓存已更新。派生 JWT 保存在网关 Redis，默认有效期为 30 天，重启后可能仍命中旧签名。回滚也要同步处理这两处缓存并复验真实请求。

### SPA BFF application.yml

在基础网关配置上合并其中一种入口配置。普通浏览器在 IAM 登记标准 Web（`WEB_SERVER + BROWSER`）机密客户端，启用授权码，默认使用 PKCE S256。客户端认证使用 `client_secret_basic`。需要会话续期时同时启用 `refresh_token` 并确认 IAM 为该客户端签发 Refresh Token。

> 当前 5.x 分支支持按客户端设置 `pkce-enabled`。旧版网关固定使用 PKCE S256，接入不支持 PKCE 的 OAuth 服务前，先升级到包含该开关的版本。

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
        pkce-enabled: true  # 默认开启，仅对不支持 PKCE 的旧 OAuth 服务设为 false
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
            pkce-enabled: true
            authorization-uri: https://iam.example.com/oauth2/authorize
            token-uri: https://iam.example.com/oauth2/token
            scopes: [profile]
        orders:
          origin: https://orders.example.com
          oauth:
            client-id: orders-web
            client-secret: ${BFF_ORDERS_CLIENT_SECRET}
            # pkce-enabled: false  # 仅 orders 对接不支持 PKCE 的旧服务时取消注释
            authorization-uri: https://iam.example.com/oauth2/authorize
            token-uri: https://iam.example.com/oauth2/token
            scopes: [profile]
```

#### IAM 登记与网关配置参数

| 配置 | 填写方式 |
| --- | --- |
| 入口与回调 | `origin` 填浏览器访问 SPA 的公开协议、主机和非默认端口。IAM 回调填完整的 `<origin>/bff/oauth2/callback`，例如 `https://admin.example.com/bff/oauth2/callback` |
| 单入口与多入口 | 单入口用顶层 `origin` 和 `oauth`。多入口用 `clients.<name>` 分别登记 SPA。两种写法二选一。登记名使用小写字母、数字和连字符。混配、缺少必填项或入口重复会导致启动失败 |
| `oauth.authorization-uri` | IAM 授权地址，由浏览器访问 |
| `oauth.token-uri` | IAM 换票和刷新地址，由网关访问 |
| `oauth.client-id` / `oauth.client-secret` | IAM 为该站点登记的机密客户端凭据，配置在网关端 |
| `oauth.pkce-enabled` | 默认 `true`，使用 S256。单入口配置 `macula.gateway.bff.oauth.pkce-enabled`，多入口用 `macula.gateway.bff.clients.<name>.oauth.pkce-enabled` 分别设置 |
| `oauth.scopes` | 填写 IAM 为该客户端授权的 Scope，例如 `profile`。省略 `openid` |
| `idle-timeout` / `absolute-timeout` | 空闲时限默认 30 分钟，绝对时限默认 8 小时。空闲时限必须为正，绝对时限须大于等于空闲时限，且最长 7 天。对所有登记生效 |

自建网关在应用 POM 引入 `org.springframework.security:spring-security-oauth2-client`，版本由 Macula Boot 管理。按基础网关示例配置 `spring.security.oauth2.resourceserver.opaquetoken`，用于 IAM 内省。这里使用资源服务器登记的内省凭据。上方 `bff.oauth` 则使用各 SPA 的授权码客户端凭据。

#### 兼容不支持 PKCE 的 OAuth 服务

只有对接不支持 PKCE 的旧服务时，才将该客户端的 `pkce-enabled` 设为 `false`。例如，多入口示例中只取消 `orders` 下的注释，`admin` 仍使用 S256。前端登录、回调和 API 调用方式保持不变。

| 环节 | 默认开启 | 显式关闭 |
| --- | --- | --- |
| 浏览器跳转到授权端点 | 携带 `code_challenge` 和 `code_challenge_method=S256` | 省略这两个参数 |
| 网关向 Token 端点换码 | 提交 `code_verifier` | 省略该参数，仍用 `client_secret_basic` 认证 |

即使关闭 PKCE，也必须配置客户端密钥。网关始终校验登录 Cookie 和一次性 `state`，换码失败不会自动关闭 PKCE。关闭后，授权服务器无法通过 PKCE 校验授权码与本次登录的绑定关系，存在授权码注入风险。旧服务支持 S256 后应恢复默认值。

先升级所有网关副本，再统一切换指定客户端的开关。登录和回调使用不同模式会返回 401，用户需重新登录。已建立的会话不受影响。回退到固定使用 PKCE 的版本前，先恢复默认值并等待 5 分钟，让未完成的登录事务过期。

#### 同源部署与本地联调

SPA 部署在 `https://app.example.com` 时，页面里的 `fetch('/api/orders')` 请求的是 `https://app.example.com/api/orders`。将前端域名解析到入口代理，由代理按路径选择静态文件或内网 Gateway。SPA 无需配置网关域名或为这些 API 开启跨域访问。生产环境用 [Nginx](#生产环境用-nginx-转发)，本地开发用 [Vite](#本地开发用-vite-转发)。

| 浏览器访问的路径 | 前端域名的转发规则 |
| --- | --- |
| `/`、`/assets/*` | 从 SPA 发布目录读取文件。刷新 `/orders/42` 等前端路由时回退到 `index.html` |
| `/bff/**` | 登录、OAuth 回调、会话查询和登出原样转发给 Gateway 的 BFF 端点，无需为它们配置业务路由 |
| `/api/orders` | 原样转发给 Gateway。按[网关基础配置](#网关-applicationyml)的 `Path=/api/**` 匹配，由 `StripPrefix=1` 去掉 `/api`，业务服务收到 `/orders` |
| 接口保护端点 | 启用接口保护时，将 `GET /gateway/protect/key` 和 `GET /gateway/protect/urls` 这两个元数据请求转给同一套 Gateway |

##### 生产环境用 Nginx 转发

以下配置放在 Nginx 的 `http` 块中。示例由 Nginx 直接终止 HTTPS，按实际环境替换域名、证书、SPA 打包目录和网关内网地址。入口只接受已登记的前端域名。

```nginx
# 访问日志省略查询串，避免记录回调中的 code 和 state
log_format spa '$remote_addr "$request_method $uri" $status';

server {
    listen 443 ssl;
    server_name app.example.com;
    if ($host != app.example.com) { return 421; }
    ssl_certificate     /etc/nginx/tls/app.example.com.crt;
    ssl_certificate_key /etc/nginx/tls/app.example.com.key;
    root /srv/app/dist;
    access_log /var/log/nginx/spa.access.log spa;

    # 保留浏览器访问的公开 Host，包括非默认端口
    proxy_set_header Host $http_host;
    proxy_set_header Forwarded "";
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Host $http_host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Port $server_port;
    proxy_set_header X-Forwarded-Prefix "";

    location ^~ /bff/ { proxy_pass http://application-gateway:8080; }
    location ^~ /api/ { proxy_pass http://application-gateway:8080; }

    # 启用接口保护时保留以下两条
    location = /gateway/protect/key  { proxy_pass http://application-gateway:8080; }
    location = /gateway/protect/urls { proxy_pass http://application-gateway:8080; }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

- 为了**保留路径和查询参数**，示例中的 `proxy_pass` 只写上游地址，末尾不加 `/`。业务入口若为 `/system/**`，就代理 `/system/`，前端也请求 `/system/...`。只有页面可以回退到 `index.html`。
- **将 IAM 回调登记在前端域名下**，例如 `https://app.example.com/bff/oauth2/callback`。浏览器将 `code` 和 `state` 带回前端域名，Nginx 转给 Gateway，再把 `Set-Cookie` 和 `Location` 返回浏览器。保留请求中的 `Origin`、`Cookie` 和 `X-BFF-CSRF`，不要把浏览器重定向到网关内网地址。
- 多入口部署时，**为每个前端域名分别配置静态目录和相同的代理规则**。Gateway 按公开 `Host` 选择对应的 `clients.<name>`。各网关副本使用相同登记和共享 Redis，登录事务与会话按公开 Origin 和 OAuth Client ID 隔离。需要浏览器隔离 Cookie 时使用不同主机名。
- **在最外层代理校验公开域名**，清理客户端传入的 `Forwarded` 和 `X-Forwarded-*`。如果 HTTPS 在 CLB 终止，由受信入口重建并传递公开协议、主机、端口和客户端地址，避免内层 Nginx 用内网连接信息覆盖它们。

##### 本地开发用 Vite 转发

将以下规则合并到 `vite.config.ts`。用 `http://127.0.0.1:5173` 打开 SPA，网关的 `origin` 填相同地址，IAM 登记 `http://127.0.0.1:5173/bff/oauth2/callback`。前端继续使用生产环境的相对路径。

```typescript
import { defineConfig } from 'vite'

const gateway = { target: 'http://127.0.0.1:8080', changeOrigin: false }

export default defineConfig({
  server: {
    host: '127.0.0.1',
    port: 5173,
    strictPort: true,
    proxy: {
      '/bff/': gateway,
      '/api/': gateway,
      '^/gateway/protect/(key|urls)([?]|$)': gateway, // 启用接口保护时
    },
  },
})
```

`changeOrigin: false` 让 Gateway 收到 `Host: 127.0.0.1:5173`。保持浏览器地址、`origin`、回调地址的主机名一致，避免混用 `localhost` 和 `127.0.0.1`。本地 HTTP 的 SPA 和 IAM 授权地址使用回环地址。若网关在 Compose 内通过 HTTP 访问 IAM Token 端点，用 `macula.gateway.bff.local-http-token-host` 指定该内部服务名，并使 `token-uri` 使用同一主机。

**验证转发**时，在浏览器的网络面板检查 `GET /bff/session`。未登录时应返回 401，登录后应返回包含 `user` 和 `csrf` 的 JSON。收到 `200 text/html` 时检查是否命中了 SPA 回退规则，收到 404 时检查转发路径、公开 `Host` 和 BFF 登记。再按[前端接入示例](#前端接入示例)验证业务读写。

## 核心功能

### SPA BFF 与 Bearer 共用网关

一套 Gateway 可同时服务多个 SPA 和直接携带 Bearer Token 的客户端。已有 HTTP 路由复用同一套业务路径、URL 授权和内部 JWT 转接。浏览器带同源 Cookie，网关从服务端会话读取并按需续期 OAuth Token。直接接入的客户端仍可在请求头发送 Bearer Token。两条用户链路通过授权后，网关都向下游发送自己签发的内部 JWT。WebSocket 和本地管理端点各自使用独立入口。

先[登记 SPA 入口](#spa-bff-applicationyml)，再[配置前端域名转发](#同源部署与本地联调)。未登记的 Host 访问 BFF 专用端点时返回 404。切换单入口至多入口，或变更登记名、Origin、Client 后，用户应重新登录。

#### 登录、会话与业务请求时序

{{< process-diagram name="gateway-spa-bff-sequence" title="SPA 经 Gateway BFF 登录、建立会话并调用业务 API 的时序" >}}

图中展示默认开启 PKCE 的流程。[兼容旧 OAuth 服务](#兼容不支持-pkce-的-oauth-服务)时省略 PKCE 参数，网关仍管理并校验 `state`。IAM 将授权码回调到网关，由网关换票、把 OAuth Token 保存在会话中，再设置 HttpOnly Cookie 并跳回 SPA 的 Origin 根路径。浏览器后续携带会话 Cookie。Gateway 从会话取出 Access Token，必要时使用 Refresh Token 续期，再执行资源服务器认证与路由授权。成功转发时，下游接收网关签发的内部 JWT，Cookie 和 CSRF 头留在网关入口。

#### 前端接入示例

将现有前端 API 地址改为同源相对路径，例如 `/api/orders`。这些请求使用浏览器自动附带的 Cookie。对 BFF 同源请求移除原来注入 `Authorization` 或 `access_token` 的客户端逻辑。客户端从会话接口取得 CSRF 值，并在当前页面内存中保存。刷新页面时重新读取会话。

| 操作 | 前端行为 |
| --- | --- |
| 登录 | 用顶层页面导航进入 `GET /bff/login`，让浏览器完成 IAM 跳转。回调由网关处理，成功后跳回当前站点的 `/` |
| 恢复会话 | 同源调用 `GET /bff/session`。成功体为 JSON `{ "user": "...", "csrf": "..." }`。401 时显示登录入口，503 时提示稍后重试 |
| 调用业务接口 | 用现有 HTTP 路由。GET、HEAD 随请求携带会话 Cookie，写请求须另加 `X-BFF-CSRF`。业务接口拒绝时，根据接口返回处理权限或会话状态 |
| 退出 | 同源 `POST /bff/logout`，携带 `X-BFF-CSRF`。返回 204 后清空 SPA 登录状态 |

下面的原生 JavaScript 可以放入 SPA 的请求模块。应用启动时调用 `loadSession()`，登录按钮调用 `login()`。示例用订单路径演示读取和提交，接入时替换为实际业务 API。

```javascript
let session = null;

async function request(path, options = {}) {
    const response = await fetch(path, {
        ...options,
        mode: 'same-origin',
        credentials: 'same-origin',
    });
    if (!response.ok) {
        const error = new Error(`请求失败，HTTP ${response.status}`);
        error.status = response.status;
        throw error;
    }
    return response;
}

export function login() {
    window.location.assign('/bff/login');
}

export async function loadSession() {
    try {
        session = await (await request('/bff/session')).json();
        return session.user;
    } catch (error) {
        if (error.status === 401) {
            session = null;
            return null;
        }
        throw error;
    }
}

export async function listOrders() {
    return (await request('/api/orders')).json();
}

export async function createOrder(order) {
    if (!session) throw new Error('请先登录');
    return (await request('/api/orders', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'X-BFF-CSRF': session.csrf,
        },
        body: JSON.stringify(order),
    })).json();
}

export async function logout() {
    if (!session) return;
    await request('/bff/logout', {
        method: 'POST',
        headers: { 'X-BFF-CSRF': session.csrf },
    });
    session = null;
}
```

业务接口返回 401 时，可重新查询 `/bff/session` 判断会话是否失效。403 时分别检查 CSRF 与业务权限。写请求失败后由用户确认是否重试，避免自动重复提交。按以下场景联调。

| 场景 | 预期与定位 |
| --- | --- |
| 首次打开与刷新 | 未登录时会话查询返回 401。登录回站后返回用户和 CSRF，刷新页面后可重新读取 |
| 回调失败或登录页 404 | 回调核对 IAM 登记的 URI、BFF Origin 和入口代理 Host。404 核对 BFF 开关和 `/bff/**` 代理规则 |
| 同源业务请求 | 有权限的读请求正常通过。对同一写请求，缺失或错误的 CSRF 返回 403 |
| 多入口与退出 | 两个 SPA 分别完成登录。一个站点登出后，该会话查询返回 401，另一个站点仍可访问 |

### Token认证

将oauth2的token转换为JWT传递给微服务，微服务通过JWT获取用户信息和角色信息。

1. 前端访问gateway接口，在HTTP请求头添加 `Authorization: Bearer <access_token>`
2. gateway收到token后，调用iam服务器的introspect url返回用户信息和角色信息（同时会以token有效期来缓存用户信息）
3. 通过AddJwtFilter将用户信息和角色信息转为JWT Token放入请求头给后续的微服务的安全模块校验认证（JWT也会缓存）

签名密钥和下游验签配置见 [JWT 签名材料与 JWKS](#jwt-签名材料与-jwks)。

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

<span id="签名材料与缓存边界"></span>

### 请求体与认证缓存

`macula.gateway.max-cached-body-size` 默认 10MB（10 MiB），必须为正且不超过 int 字节容量；限制首次聚合的签名 / 加密 POST、PUT、PATCH 请求，包括未知 Content-Length 的分块请求；已有缓存直接沿用，首次聚合超限返回 HTTP 413。Opaque 身份缓存读取时检查 exp，TTL 使用剩余有效期，无 exp 时最多 5 分钟；阻塞 Redis 调度到 boundedElastic。密钥和请求/响应明文不再写日志。

派生 JWT 键只在原前缀后增加 `id:` / `u:`，保留 5.x 的租户 `a` 段，区分 JWT_ID 与主体名。旧未分类键不回读，按原 TTL 自然过期；撤销继续调用同一 buildKey。应用隔离沿用各网关独立缓存的部署方式。5.x 的 Token 清理入口继续使用本分支协议，不使用 latest 的专用 API Key 回调。

### 签名与缓存验证

| 场景 | 预期结果与定位 |
| --- | --- |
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
