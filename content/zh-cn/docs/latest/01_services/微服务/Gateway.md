---
title: "Macula Boot Starter Gateway"
linkTitle: "Gateway"
weight: 3
manual_content: true

source_repository: "https://github.com/macula-projects/macula-boot"
source_branch: "main"
source_commit: "dee061283c4bda7fa2050c84711fe150c16e2316"
source_paths: ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/pom.xml", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffAutoConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSecurityConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSessionEndpoints.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffRouteBoundaryFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/RedisBffSessionRepository.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/ProtectUrlsEndpointFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/ApiKeyGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/ForwardedHeadersWebFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/mfa/SensitiveMfaGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/mfa/SensitiveMfaIamClient.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/security/ResourceServerAuthorizationManager.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/KongApiGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/AddJwtGlobalFilter.java", "macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/request.js", "macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/crypto-client.js"]
source_refs: [{"repository": "https://github.com/macula-projects/macula-boot", "branch": "main", "commit": "a0178da198a79cbbf66f7b9354d2c8711703e81e", "paths": ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/security/ResourceServerConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/security/ResourceServerAuthorizationManager.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/KongApiGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/utils/KongApiUtils.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/ApiKeyAuthenticationFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/AddJwtGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/JwtConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/NimbusJwkSetEndpointFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayAutoConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/pom.xml", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/crypto/CryptoService.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/constants/GatewayConstants.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/SignCheckGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/CryptoGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/ProtectUrlsEndpointFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/RmOpaqueTokenEndpointFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/GrayscalePublishGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/TraceIdGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/BodyGlobalFilter.java"]}, {"repository": "https://github.com/macula-projects/macula-boot", "branch": "main", "commit": "5ff9b5c8e6166449ced7512cd3bf74a672aa922e", "paths": ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/utils/KongApiUtils.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/AddJwtGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/RmOpaqueTokenEndpointFilter.java"]}, {"repository": "https://github.com/macula-projects/macula-cloud", "branch": "main", "commit": "291e80dc296587cc1ec4f4979aa6fdb3bd087054", "paths": ["macula-cloud-system/README.md", "macula-cloud-system/src/main/java/dev/macula/cloud/system/service/impl/SysApplicationServiceImpl.java", "macula-cloud-system/src/main/java/dev/macula/cloud/system/service/impl/SysTenantServiceImpl.java", "macula-cloud-system/src/main/resources/db/migration/V12__application_auth_tenant.sql", "macula-cloud-iam/src/main/java/dev/macula/cloud/iam/service/userdetails/SysUserDetailsServiceImpl.java", "macula-cloud-iam/src/main/java/dev/macula/cloud/iam/protocol/oauth2/CustomOAuth2TokenCustomizer.java", "macula-cloud-system/src/main/java/dev/macula/cloud/system/form/OAuth2ClientForm.java"]}, {"repository": "https://github.com/macula-projects/macula-boot", "branch": "main", "commit": "dee061283c4bda7fa2050c84711fe150c16e2316", "paths": ["macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/crypto-client.js", "macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/request.js", "macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/vendor/README.md"]}, {"repository": "https://github.com/macula-projects/macula-boot", "branch": "main", "commit": "250bb889cb452d2d4182fab61602bab634cdf75b", "paths": ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/pom.xml", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayAutoConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/JwtConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/AddJwtGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/BodyGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/CryptoGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/RmOpaqueTokenEndpointFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/security/CachingReactiveOpaqueTokenIntrospector.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/security/ResourceServerConfiguration.java"]}, {"repository": "https://github.com/macula-projects/macula-cloud", "branch": "main", "commit": "99559523f228ddfab0a43778f86531f1009a07d1", "paths": ["macula-cloud-iam/docs/integration/sensitive-mfa.md"]}, {"repository": "https://github.com/macula-projects/macula-boot", "branch": "main", "commit": "dee061283c4bda7fa2050c84711fe150c16e2316", "paths": ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/pom.xml", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffAutoConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSecurityConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSessionEndpoints.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffRouteBoundaryFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/RedisBffSessionRepository.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/ProtectUrlsEndpointFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/ApiKeyGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/ForwardedHeadersWebFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/mfa/SensitiveMfaGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/mfa/SensitiveMfaIamClient.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/security/ResourceServerAuthorizationManager.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/KongApiGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/AddJwtGlobalFilter.java", "macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/request.js", "macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/crypto-client.js"]}, {"repository": "https://github.com/macula-projects/macula-boot", "branch": "main", "commit": "9727bfbb631b5aa6ec021469683b7cb453455aac", "paths": ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/GatewayProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/config/JwtConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/AddJwtGlobalFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/NimbusJwkSetEndpointFilter.java", "macula-boot-starters/macula-boot-starter-security/src/main/java/dev/macula/boot/starter/security/config/ResourceServerConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/security/jwt/SigningKeyProvider.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/security/jwt/KeyStoreSigningKeyProvider.java"]}, {"repository": "https://github.com/macula-projects/macula-boot", "branch": "main", "commit": "fcb6fae4eb3d659d9bf3f911342a9e9632d3b937", "paths": ["macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/pom.xml", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/README.md", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffProperties.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffAutoConfiguration.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffRequestBoundaryFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSessionEndpoints.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSessionAuthenticationConverter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffSessionService.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffOAuth2LoginHandlers.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffRouteBoundaryFilter.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/RedisBffSessionRepository.java", "macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/bff/BffClientRegistration.java"]}]
---

## 概览

Gateway 是应用的统一入口，基于 Spring Cloud Gateway WebFlux 提供路由转发、入口认证与授权、接口加解密和签名、调用链关联及灰度标签传递。它既承担安全控制，也承担网关的流量转发与集成职责。

| 能力 | 内容 |
| --- | --- |
| 路由 | HTTP / WebSocket 转发、服务发现、路径过滤与 CORS |
| 认证授权 | Token、AK/SK、API Key，角色 / 菜单 / URL 规则 |
| 内部身份 | 签发内部 JWT，提供 JWK 公钥集供微服务验签 |
| 接口保护 | CryptoService 扩展、SM2 / SM4、请求签名与 nonce 检查 |
| 运行支撑 | 网关与 System Redis、Token 缓存移除、Trace ID 响应头 |
| 灰度接入 | 接收并传递 grayversion 标签，配合云平台负载均衡 |

下游 BFF / Service 继续使用 Security Starter 做 JWT 验签与细粒度授权，整体分层见[请求链路](/docs/latest/00_introduce/请求链路/)。本页保留 Gateway 完整能力的接入与使用说明。

## 组件坐标

按实际云平台选择一种 SCG Starter：Alibaba / Nacos 或 Tencent / Polaris，不同时引入。

```xml
<!-- Alibaba / Nacos：与下方 Tencent 方案择一 -->
<dependency>
    <groupId>dev.macula.boot</groupId>
    <artifactId>macula-boot-starter-cloud-alibaba-scg</artifactId>
</dependency>

<!-- Tencent / Polaris：与上方 Alibaba 方案择一 -->
<dependency>
    <groupId>dev.macula.boot</groupId>
    <artifactId>macula-boot-starter-cloud-tencent-scg</artifactId>
</dependency>
```

两个 SCG Starter 均组合共享的 `macula-boot-starter-cloud-gateway`。继承 Macula Boot Parent 或导入相应 BOM 管理版本；完整云接入见 [Alibaba](/docs/latest/01_services/微服务/alibaba/) / [Tencent](/docs/latest/01_services/微服务/tencent/)。

## 使用配置

### 配置示例

以下集中列出本页涉及的配置。不同应用、文件或替代方案分别标注，请按场景选用。

#### 网关 application.yml

```yaml
server:
  port: ${GATEWAY_PORT:8080}
  forward-headers-strategy: none
spring:
  application:
    # 启用 AK/SK 时，名称须能匹配平台中实际登记的租户编码前缀
    name: ${APP_NAME:application-gateway}
  data:
    redis:
      host: ${REDIS_HOST:127.0.0.1}
      port: ${REDIS_PORT:6379}
      password: ${REDIS_PASSWORD:}
      # 独立 System Redis 可选；需配合“独立 System Redis”的 Java Bean
      system:
        host: ${SYSTEM_REDIS_HOST:127.0.0.1}
        port: ${SYSTEM_REDIS_PORT:6379}
        password: ${SYSTEM_REDIS_PASSWORD}
  cloud:
    gateway:
      server:
        webflux:
          # 如需跨域，按实际来源配置 globalcors，避免照搬通配来源
          # globalcors:
          #   cors-configurations:
          #     "[/**]":
          #       allowed-origins: ["https://admin.example.com"]
          #       allowed-methods: [GET, POST, PUT, PATCH, DELETE, OPTIONS]
          #       allowed-headers: [Authorization, Content-Type]
          # 启用标准转发头时，填可直连 Gateway 的受控代理地址正则
          # trusted-proxies: '192[.]0[.]2[.]10'
          routes:
            - id: business-api
              uri: lb://business-service
              predicates:
                - Path=/api/**
              filters:
                - StripPrefix=1
            - id: business-websocket
              uri: lb:ws://message-service
              predicates:
                - Path=/ws/**
              filters:
                - StripPrefix=1
  security:
    oauth2:
      resourceserver:
        opaquetoken:
          client-id: ${IAM_CLIENT_ID}
          client-secret: ${IAM_CLIENT_SECRET}
          introspection-uri: ${IAM_INTROSPECTION_URI}
  reactor:
    context-propagation: auto
macula:
  gateway:
    max-cached-body-size: 10MB
    # 接口保护可选；启用时还需提供 CryptoService Bean
    sign-switch: true
    crypto-switch: true
    force-sign: true
    force-crypto: true
    protect-urls:
      force-crypto: false  # 完成前端迁移后可强制返回密文清单
      sensitive:
        mobile:
          - /api/customers/mobile/**
      sign:
        - /api/**
      crypto:
        - /api/**
    security:
      ignore-urls: []
    forwarded-headers:
      enabled: false
      public-origins: [https://app.example.com]
    trace-id-response-header-enabled: true
    rm-opaque-token:
      enabled: true
    rm-opaque-token-endpoint: /gateway/rm/opaqueToken
    apikey:
      enabled: true
    # 灰度能力按需开启
    gray:
      enabled: true
  cloud:
    gray:
      enabled: true
```

<span id="jwt-签名材料"></span>

### JWT 签名材料与 JWKS

Gateway 使用 JKS 中的 RSA 私钥签发内部 RS256 JWT，并通过 `GET /oauth2/jwks` 发布对应的公钥，供下游服务验签。

`latest` 对应 Macula Boot `main`。默认 `KeyStoreSigningKeyProvider` 要求显式设置 `key-store` 和非空 `key-store-password`。Gateway Starter 已移除自带的 `jwk/jose.jks`。升级旧环境时，先为应用部署独立的私钥库和密码；缺失配置、资源不可读或私钥条目错误都会导致启动失败。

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

应用可提供 `SigningKeyProvider` Bean，启动时返回含 RSA 私钥的 `RSAKey`，默认 JWKSource 和编码器共用该密钥。应用直接提供 `JWKSource<SecurityContext>` 时，由它提供签名与公钥发布所需的密钥。仅替换 `JwtEncoder` 时，默认 JWKSource 仍须能装配，且其发布的公钥必须能验证编码器实际签发的 JWT。

#### 验证与更换签名密钥

1. 启动 Gateway。从下游网络请求 `GET /oauth2/jwks`，确认 JSON 的 `keys` 中有 RSA 公钥，例如 `kty`、`n`、`e`，且没有私钥参数 `d`。负载均衡后面的各副本应发布相同公钥。
2. 用已授权的外部身份通过 Gateway 调用一个受保护业务接口，确认下游验签和业务授权成功。以业务请求成功作为联调验收结果。
3. 若启动即失败，核对挂载路径、权限、格式、两种密码和别名。若仅下游返回 401，核对 JWKS 指向的 Gateway、当前公钥和下游公钥缓存；启用了签发者验证时，同时核对实际 `iss`。

默认加载器在启动时读取私钥库，替换文件后需要重启。默认 JWKS 只发布当前公钥，同一网关的旧、新密钥混跑时可能验签失败。更换密钥时协调切换网关副本，只处理受影响的派生 JWT 缓存，并确认下游公钥缓存已更新。派生 JWT 保存在网关 Redis，默认有效期为 30 天，重启后可能仍命中旧签名。回滚也要同步处理这两处缓存并复验真实请求。

### SPA BFF application.yml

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

#### IAM 登记与网关配置参数

| 配置 | 填写方式 |
| --- | --- |
| 入口与回调 | `origin` 填浏览器访问 SPA 的公开协议、主机和非默认端口。IAM 回调填完整的 `<origin>/bff/oauth2/callback`，例如 `https://admin.example.com/bff/oauth2/callback` |
| 单入口与多入口 | 单入口用顶层 `origin` 和 `oauth`。多入口用 `clients.<name>` 分别登记 SPA。两种写法二选一。登记名使用小写字母、数字和连字符。混配、缺少必填项或入口重复会导致启动失败 |
| `oauth.authorization-uri` | IAM 授权地址，由浏览器访问 |
| `oauth.token-uri` | IAM 换票和刷新地址，由网关访问 |
| `oauth.client-id` / `oauth.client-secret` | IAM 为该站点登记的机密客户端凭据，配置在网关端 |
| `oauth.scopes` | 填写 IAM 为该客户端授权的 Scope，例如 `profile`。省略 `openid` |
| `idle-timeout` / `absolute-timeout` | 空闲时限默认 30 分钟，绝对时限默认 8 小时。空闲时限必须为正，绝对时限须大于等于空闲时限，且最长 7 天。对所有登记生效 |

自建网关在应用 POM 引入 `org.springframework.security:spring-security-oauth2-client`，版本由 Macula Boot 管理。按基础网关示例配置 `spring.security.oauth2.resourceserver.opaquetoken`，用于 IAM 内省。这里使用资源服务器登记的内省凭据。上方 `bff.oauth` 则使用各 SPA 的授权码客户端凭据。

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
- **在最外层代理校验公开域名**，清理客户端传入的 `Forwarded` 和 `X-Forwarded-*`。如果 HTTPS 在 CLB 终止，由受信入口重建并传递公开协议、主机、端口和客户端地址，避免内层 Nginx 用内网连接信息覆盖它们。网关向下游传递这些信息的配置见[可信标准转发头](#可信标准转发头)。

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

### 下游 Servlet 可选配置

仅在所有可达网关都已启用标准转发头、且下游只接受可信网关访问时合并以下配置。

```yaml
server:
  forward-headers-strategy: framework
```

### 关键配置

#### 网关基础配置与开关

在网关应用中设置应用名、Redis、服务发现路由和 IAM introspection。示例中的服务名、端口与环境变量应替换为自己的部署值。

路由中的服务名对应注册中心里的应用名；注册发现及配置中心接入见 [Alibaba](/docs/latest/01_services/微服务/alibaba/) / [Tencent](/docs/latest/01_services/微服务/tencent/)。IAM Client 与凭据由平台登记，URL 权限规则按下文配置。

| 配置 | 用途 |
| --- | --- |
| `server.port` / `server.ssl.*` | 监听端口与 HTTPS 证书 |
| `spring.cloud.gateway.server.webflux.routes` | HTTP / WebSocket 路由、断言与过滤器 |
| `spring.cloud.gateway.server.webflux.globalcors` | 跨域来源、方法与请求头 |
| `spring.data.redis.*` | 网关自身的 Redis 连接 |
| `spring.security.oauth2.resourceserver.opaquetoken.*` | IAM Token introspection 地址及凭据 |
| `spring.reactor.context-propagation` | Reactor 上下文传播，配置为 auto |

Metrics、Traces、Logs 的采集及导出见 [Observability](/docs/latest/01_services/生产准备/observability/)，Collector 地址由应用部署配置提供。

下列属性前缀为 `macula.gateway`：

| 属性 | 默认值 | 说明 |
| --- | --- | --- |
| `sign-switch` / `crypto-switch` | `true` / `true` | 签名 / 加解密全局开关；对应过滤器还需 CryptoService Bean |
| `force-sign` / `force-crypto` | `true` / `false` | 是否强制校验已配置的受保护接口 |
| `protect-urls.sign` / `protect-urls.crypto` | 空列表 | 需签名 / 加密的路径 |
| `protect-urls.force-crypto` | `false` | 强制保护清单端点返回密文 |
| `protect-urls.sensitive` | 空映射 | IAM 敏感业务场景与入口路径的映射 |
| `forwarded-headers.enabled` / `public-origins` | `false` / 空列表 | 出站标准转发头开关及允许发布的公开 Origin |
| `trace-id-response-header-enabled` | `true` | 有有效 Span 时输出 `x-traceId` |
| `gray.enabled` | `false` | 启用网关灰度路由处理 |
| `apikey.enabled` | `true` | 允许业务 API Key 接入，关闭后过滤器仍会拒绝这类凭据 |
| `rm-opaque-token.enabled` | `true` | 创建 Token 缓存移除端点过滤器 |
| `rm-opaque-token-endpoint` | `/gateway/rm/opaqueToken` | 缓存移除路径 |
| `security.ignore-urls` | 空列表并合并内置白名单 | 放行认证的路径 |

灰度过滤器的创建另受 `macula.cloud.gray.enabled` 控制（默认 `true`），与 `macula.gateway.gray.enabled` 的运行开关不同。应用还需提供 `spring.application.name`，OAuth2 凭证和签名材料须由部署环境注入。

#### 接口保护配置

注册 CryptoService Bean 后，配置需要保护的**原始入口路径**。上方示例显式要求命中的接口同时提交签名和加密参数；`force-crypto` 默认是 `false`，示例将其设为 `true`：

`protect-urls.sign` 与 `protect-urls.crypto` 分别管理签名和加密范围，可以按业务配置不同清单。只有 CryptoService 存在时，接口签名、加解密及保护规则 / 公钥端点才会注册；仅设置 YAML 不会创建密钥实现。

当前过滤器中，`sign-switch` / `crypto-switch` 参与“缺少参数时是否强制拒绝”的判断；请求已携带完整签名或加密参数时仍会进入相应处理，不能将这两个配置理解为无条件跳过已提交参数的校验。

## 核心功能

### 请求处理全景

先看一条业务请求怎样穿过网关，再阅读下方对应功能。图中的 `WebFilter` 与 `GlobalFilter` 属于不同层次，不能把它们的 `order` 混排成一条链。

![Gateway 请求处理全景：WebFilter、本地端点、Spring Security、路由过滤链、下游服务与响应处理](/diagrams/gateway-filters.svg)

图中展示 Starter 默认注册的过滤器及其相对关系；应用自定义过滤器、路由配置和框架内置过滤器会共同影响实际执行链。

Spring Security 通过外层 `WebFilter` 参与请求处理；只有请求通过相关入口规则并匹配路由后，才进入 `FilteringWebHandler` 组织的网关过滤链。后者将 `GlobalFilter` 与当前路由的 `GatewayFilter` 合并，按 `Ordered` 排序。前置处理通常从小到大，响应逻辑则取决于回调、响应装饰器及写回位置。参见 [WebFlux Security](https://docs.spring.io/spring-security/reference/reactive/configuration/webflux.html) 与 [Global Filters](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/global-filters.html)。

### 入口 WebFilter 与本地端点

这里的顺序仅在外层 `WebFilter` 链中比较，`MIN` 表示 `Integer.MIN_VALUE`。

| 过滤器 | order | 职责与后续流向 |
| --- | --- | --- |
| `NimbusJwkSetEndpointFilter` | MIN + 100 | 匹配 `/oauth2/jwks`，输出公开 JWK 后直接返回；需有 JWKSource |
| `RmOpaqueTokenEndpointFilter` | MIN + 200 | 匹配缓存移除请求，按专用资源服务器 API Key 校验并处理后返回；可通过开关关闭 |
| `ProtectUrlsEndpointFilter` | MIN + 300 | 返回保护路径清单或 SM2 公钥，需有 CryptoService；匹配后就地响应 |

这些本地端点在 Spring Security 与路由过滤链之前处理，不能指望后面的 URL 授权或 HMAC GlobalFilter 替它们校验。缓存移除端点有自己的专用 API Key 检查；保护端点执行自己的来源检查，保护清单支持密文返回。未命中本地端点的请求继续向后执行。

### API Key：平台应用身份

调用方可发送 `Authorization: Bearer sk-<平台签发的APIKey>`。兼容调用可传 `access_token` Query，凭据只允许一个来源。优先使用 Header，避免 Query 凭据进入访问日志。API Key 在 Spring Security 分流后，由路由阶段的 `ApiKeyGlobalFilter` 校验。

Gateway 从 System Redis 读取 API Key 所属应用，检查归属租户、配置的来源 IP 和应用接口授权。通过后发布可信应用身份，转成带有 `authType=apikey` 的内部 JWT，原始凭据在转发前移除。认证租户优先使用应用的 `authTenantId`，未配置时使用归属租户。应用身份使用应用授权，不具备登录用户角色。

升级前确认 System 已发布租户映射、有效 API Key 记录及应用接口授权。关闭 `macula.gateway.apikey.enabled` 后，携带 API Key 的路由请求会被拒绝。定制入口请对照 [ApiKeyGlobalFilter 源码](https://github.com/macula-projects/macula-boot/blob/dee061283c4bda7fa2050c84711fe150c16e2316/macula-boot-starters/macula-boot-starter-cloud/macula-boot-starter-cloud-gateway/src/main/java/dev/macula/boot/starter/cloud/gateway/filter/ApiKeyGlobalFilter.java)。

### Token 的角色、菜单与 URL 权限

这是图中的 Spring Security 分支，由 `ResourceServerConfiguration` 配置认证，`ResourceServerAuthorizationManager` 执行 URL 授权。Token 请求按以下流程接入：

1. 客户端通过 `Authorization: Bearer <access_token>` 访问 Gateway。
2. Gateway 调用配置的 IAM introspection 接口，取得身份、角色等声明，并按 Token 有效期缓存认证信息。
3. 通过对应的 URL 访问规则后，由 AddJwtGlobalFilter 转换为内部 JWT，传给下游 Security Starter 验签。

System 维护角色、菜单、按钮与接口关联；网关读取 System Redis 中的 URL 角色规则。当前实现用 `spring.application.name:HTTP方法:请求路径` 匹配规则，再与认证身份的角色比较。

配置见本页[配置示例](#配置示例)。

除 `security.ignore-urls` 和内置放行路径外，Bearer 以及通过 BFF 会话发起的请求都执行 URL 角色授权。普通用户访问无匹配角色规则的接口会被拒绝。角色路径应排除在放行列表之外。

#### URL 角色规则迁移

升级时移除 `macula.gateway.security.only-auth-urls` 和 `macula.gateway.security.default-url-require-check`。原先只校验 Token 的业务接口和 WebSocket 握手路径，需在 System 配置对应角色并确认已发布到 Redis。示例规则为 `application-gateway:GET:/api/orders/**`。

当前 URL 角色匹配要求命中允许的正向角色且不命中反向角色；网关的 ROOT 角色有专门的放行逻辑。这不表示内层的所有注解也自动豁免 ROOT。

### SPA BFF 与 Bearer 共用网关

一套 Gateway 可同时服务多个 SPA 和直接携带 Bearer Token 的客户端。已有 HTTP 路由复用同一套业务路径、URL 授权和内部 JWT 转接。浏览器带同源 Cookie，网关从服务端会话读取并按需续期 OAuth Token。直接接入的客户端仍可在请求头发送 Bearer Token。两条用户链路通过授权后，网关都向下游发送自己签发的内部 JWT。WebSocket 和本地管理端点各自使用独立入口。

先[登记 SPA 入口](#spa-bff-applicationyml)，再[配置前端域名转发](#同源部署与本地联调)。未登记的 Host 访问 BFF 专用端点时返回 404。切换单入口至多入口，或变更登记名、Origin、Client 后，用户应重新登录。

#### 登录、会话与业务请求时序

{{< process-diagram name="gateway-spa-bff-sequence" title="SPA 经 Gateway BFF 登录、建立会话并调用业务 API 的时序" >}}

网关发起授权码流程并管理 state 与 PKCE。IAM 将授权码回调到网关，由网关换票、把 OAuth Token 保存在会话中，再设置 HttpOnly Cookie 并跳回 SPA 的 Origin 根路径。浏览器后续携带会话 Cookie。Gateway 从会话取出 Access Token，必要时使用 Refresh Token 续期，再执行资源服务器认证与路由授权。成功转发时，下游接收网关签发的内部 JWT，Cookie 和 CSRF 头留在网关入口。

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

### 可信标准转发头

在[配置示例](#配置示例)中启用后，普通 Bearer、匿名 HTTP 和 Gateway BFF 共用出站 `X-Forwarded-*` 处理。入口代理清除客户端提供的转发头，再生成可信链和公开地址。网关用 Spring Cloud Gateway 的 `trusted-proxies` 正则识别实际直连的受控代理，并根据真实对端与可信代理链解析客户端 IP。公开 scheme、主机和端口必须匹配 `public-origins` 或已启用的 BFF Origin。路径前缀由合法的入口前缀及网关实际裁剪的路径段组成。

网关发往下游时先移除原始 `Forwarded` 和 `X-Forwarded-*`，再生成标准头。应用 IP 准入仍检查网关实际连接对端。Servlet 下游应只允许可信 Gateway 访问，然后按需设置 `server.forward-headers-strategy: framework`。回滚前先关闭对应下游的头适配，或隔离要回滚的网关实例。

### 敏感接口 MFA

在 IAM 配置敏感业务策略，再通过 `protect-urls.sensitive` 将同名场景映射到网关入口路径。每个请求路径只应匹配一个场景。Gateway 先完成原有用户认证和 URL 授权，再让 IAM 判断是否需要补验，支持 Bearer 和 SPA BFF 用户会话。

1. 需要补验时返回 HTTP 403 和 `MFA_REQUIRED`，`Result.data` 包含 `mfa_token`、`expiresIn`、`factors`。
2. 前端按 IAM 约定发码或使用 TOTP。重试原业务请求时，保留原 Bearer 或 BFF 会话，并提交 `X-Macula-Mfa-Token`、`X-Macula-Mfa-Factor`、`X-Macula-Mfa-Code`。BFF 写请求继续携带 CSRF 头。
3. 校验通过后 Gateway 转发业务请求，并移除补验请求头。共享 Redis 可保存已通过的证明至 IAM 指定时限。原有 Token 校验仍先执行，IAM 限量超额返回 HTTP 429。

默认 `SensitiveMfaIamClient` 复用资源服务器内省配置的客户端凭据，调用 IAM 的 `POST /oauth2/mfa/gateway/check` 与 `POST /oauth2/mfa/gateway/verify`。应用可提供自己的同类型 Bean。跨域 Bearer 调用需允许三个补验头。发码、错误码和验收见 [IAM 敏感业务 MFA](https://github.com/macula-projects/macula-cloud/blob/99559523f228ddfab0a43778f86531f1009a07d1/macula-cloud-iam/docs/integration/sensitive-mfa.md)。

### HTTP 与 WebSocket 路由

通过 `spring.cloud.gateway.server.webflux.routes` 声明路由。基础配置中的 HTTP 路由使用 `lb://<服务名>`，WebSocket 路由使用 `lb:ws://<服务名>`，结合 Path 和 StripPrefix 过滤器转发至注册中心中的服务实例。

上面的 `StripPrefix=1` 去掉第一层入口前缀，例如 `/api/orders` 会转发为业务服务的 `/orders`。WebSocket 路由同样按自身的端点路径设置；调整路由时一起核对调用方路径与下游 Controller / WebSocket 端点。

跨域通过 `spring.cloud.gateway.server.webflux.globalcors` 配置。来源、请求头及方法按应用填写，接口保护协议使用的自定义请求头也要纳入允许范围；保护端点跨域处理还可使用 CorsConfigurationSource Bean。

### 网关过滤器链

路由匹配后，下列 `GlobalFilter` 与路由过滤器合并排序。表格列出 Macula 过滤器的**相对请求顺序**，不代表连续执行，中间仍可能插入框架或路由自带的过滤器。

| GlobalFilter | order | 做什么 / 何时生效 |
| --- | --- | --- |
| `GrayscalePublishGlobalFilter` | HIGHEST_PRECEDENCE | 读取并传递灰度标签；创建与运行分别受灰度开关控制 |
| `BodyGlobalFilter` | -10 | 对带签名、加密或 HMAC 的 POST / PUT / PATCH 请求缓存原始 Body 字节，供后续读取 |
| `SignCheckGlobalFilter` | -8 | 检查接口签名、时间戳与 nonce，验签使用实际收到的载荷；需有 CryptoService |
| `CryptoGlobalFilter` | -5 | 解密请求，安装后续写回时使用的响应加密装饰器；需有 CryptoService |
| `SensitiveMfaGlobalFilter` | -4 | 按入口路径匹配 IAM 敏感场景，完成补验后才继续 |
| `ApiKeyGlobalFilter` | 190 | 校验 API Key、应用准入及接口授权 |
| `KongApiGlobalFilter` | 200 | 校验应用 HMAC 签名、Date、应用准入及接口授权 |
| `AddJwtGlobalFilter` | 1000 | 将已确认的 Token / HMAC / API Key 身份转为内部 JWT |
| `TraceIdGlobalFilter` | LOWEST_PRECEDENCE | 注册链执行成功后的回调，在有效 Span 中补充响应 Trace ID |

`BodyGlobalFilter` 的缓存位于当前请求的 exchange 属性中，用于重复读取一次性请求流；它不是 Redis 缓存。后续签名校验与请求重写需要这些字节，因此不要在自定义过滤器中提前消费 Body 却不恢复请求流。

接口签名的 `-8` 先于解密的 `-5`，所以前端对实际发送的密文载荷签名；HMAC 的 `200` 是另一套应用认证协议，不等于接口签名。二者若与路径重写或载荷改写叠加使用，需要按实际过滤链核对签名所用的路径、Query 与 Body，不能假定各过滤器看到的请求都相同。

路由上的 `StripPrefix`、`RewritePath` 等也进入这条合并链；原始入口路径与转发路径可能不同。URL 权限、接口保护和 HMAC 允许范围应分别按对应环节的路径匹配，而不是直接复用一份重写后的路径。

框架随后负责目标 URL 构造、`lb` 服务实例解析以及 HTTP / WebSocket 转发。灰度过滤器提供标签，实际实例筛选由云平台负载均衡接入完成；`TraceIdGlobalFilter` 的数字虽排在末端，它的主要作用仍是响应侧回调，不表示必须在网络转发前完成全部 Trace 处理。

### 灰度标签传递

配置见本页[配置示例](#配置示例)。

`macula.cloud.gray.enabled` 控制灰度过滤器是否创建（默认 `true`），`macula.gateway.gray.enabled` 控制其运行行为（默认 `false`）。开启后从请求头读取 `grayversion`，设置并传递灰度上下文，再在处理后清理。

该过滤器负责入口标签接入；服务实例的筛选与负载均衡由云平台接入模块完成，Alibaba 的 Nacos 元数据与灰度选择规则见 [Alibaba](/docs/latest/01_services/微服务/alibaba/)。它本身不提供百分比放量或用户分群策略。

### 接口加解密与签名

接口保护由 `SignCheckGlobalFilter`、`CryptoGlobalFilter` 和 `ProtectUrlsEndpointFilter` 协作完成。它与上面的 AK/SK HMAC 应用认证分别处理不同协议，不能互相替代。

#### 1. 实现并注册 CryptoService

实现 `dev.macula.boot.starter.cloud.gateway.crypto.CryptoService`，作为 Spring Bean 提供公钥、SM4 密钥解密和数据加解密能力：

```java
public interface CryptoService {
    String getSm2PublicKey();
    String decryptSm4Key(String key);
    String encrypt(String plainText, String sm4Key);
    String decrypt(String secretText, String sm4Key);
}
```

可以对接独立密钥服务。下面是本地 CryptoService 实现：SM4 密钥采用 **32 位十六进制字符串**，先解码为 16 字节；SM2 公钥使用未压缩点编码，与前端约定一致。

```java
import cn.hutool.core.util.HexUtil;
import cn.hutool.crypto.SecureUtil;
import cn.hutool.crypto.SmUtil;
import cn.hutool.crypto.asymmetric.KeyType;
import cn.hutool.crypto.asymmetric.SM2;
import dev.macula.boot.starter.cloud.gateway.crypto.CryptoService;
import org.springframework.beans.factory.InitializingBean;
import org.springframework.stereotype.Component;

import java.security.KeyPair;

/**
 * {@code LocalCryptoService} 本地加解密服务
 *
 * @author rain
 * @since 5.0.0
 */
@Component
public class LocalCryptoService implements CryptoService, InitializingBean {
    private SM2 sm2;

    @Override
    public String getSm2PublicKey() {
        return HexUtil.encodeHexStr(sm2.getQ(false));
    }

    @Override
    public String decryptSm4Key(String key) {
        // TODO 缓存解密过后的密钥
        return sm2.decryptStr(key, KeyType.PrivateKey);
    }

    @Override
    public String encrypt(String plainText, String sm4Key) {
        return SmUtil.sm4(HexUtil.decodeHex(sm4Key)).encryptBase64(plainText);
    }

    @Override
    public String decrypt(String secretText, String sm4Key) {
        return SmUtil.sm4(HexUtil.decodeHex(sm4Key)).decryptStr(secretText);
    }

    @Override
    public void afterPropertiesSet() {
        KeyPair pair = SecureUtil.generateKeyPair("SM2");
        sm2 = SmUtil.sm2(pair.getPrivate(), pair.getPublic());
    }
}
```

该示例每次启动生成临时 SM2 密钥，适用于单实例联调；多实例或重启后仍需使用相同密钥的环境，应由部署环境或密钥服务统一提供密钥材料。私钥留在服务端。此实现约定 SM4 密钥是 32 位十六进制字符串，前后端统一按十六进制解码为 16 字节。

#### 2. 前端获取规则与公钥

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

#### 3. 请求加密与响应解密

| 请求 | 加密载荷约定 |
| --- | --- |
| GET / DELETE | 对原始 Query 参数文本进行 SM4 加密，将 Base64 密文放入 `?data=<密文>` |
| POST / PUT / PATCH | 对 JSON 请求体文本进行 SM4 加密，以 `{"data":"<Base64密文>"}` 发送 |

携带 `sm4-key` 与 `sym-alg: SM4`。GET / DELETE 的 Base64 值需要正确做 URL 编码，保留 `+`、`/`、`=` 等字符；参数顺序和前后端处理方式一致。

网关先解出 SM4 密钥，恢复 Query / JSON Body 后向业务服务转发；在响应阶段加密 Result 的 `data` 字段，前端用同一 SM4 密钥解密。Result 的状态字段仍用于处理请求结果，不能把整个返回 JSON 当作密文。

当前请求体解密针对 `application/json`；不要把 form-data、文件上传、任意流式响应当作已有的自动加解密能力。`sym-alg` 是协议头约定，具体算法仍由 CryptoService 实现，不会仅根据该头自动创建算法实现。

#### 4. 请求签名与 nonce 检查

需要签名的请求携带：

```http
sm4-key: <SM2加密后的SM4密钥>
timestamp: <Unix毫秒时间戳>
nonce: <本次请求的唯一随机串>
algorithm: SHA-256
signature: <签名的十六进制字符串>
```

即使只签名、不加密业务载荷，也需要 `sm4-key`，因为网关解出的密钥参与签名计算。当前默认摘要算法为 SHA-256；与 AK/SK 的 `Authorization: hmac ...` 签名串不同。

网关按当前过滤器实现构造签名原文：

```text
params = Query 按 key 排序，仅取每个 key 的第一个值，非空时用 & 连接 key=value
POST / PUT / PATCH 且请求体非空时：
  params = params + "SHA-256=" + lowercaseHex(SHA256(原始请求体字节))

plain = 原始请求路径 + params + 解密得到的SM4密钥字符串 + timestamp + nonce
signature = hex(Digest(algorithm, plain))
```

路径使用网关入口的原始路径；请求体摘要是 **十六进制**，不是 Base64。若载荷已经加密，签名计算使用实际发送的加密 Query / Body。不要额外插入未约定的分隔符，也不要让 Query 编码、参数顺序、Body 字节在签名后发生变化。

网关要求请求时间与服务器时间差小于 300 秒；检查 nonce 是否已存在于网关 Redis，并登记 300 秒。缺少必需头、时间超限、nonce 重复或摘要不匹配会返回相应失败结果。默认签名过滤器顺序为 `-8`，加解密过滤器为 `-5`，即先验证实际收到的数据，再解密转发。

#### 5. 后端处理顺序

1. 按原始 URL 与强制规则决定缺少签名 / 加密参数时是否拒绝。
2. 验证时间戳、nonce 和签名。
3. 使用 CryptoService 解密 SM4 密钥及请求内容。
4. 转发给业务微服务执行原有接口。
5. 加密响应 Result.data，前端收到后解密。

#### 6. 前端代码示例

前端采用 **Axios 请求 / 响应拦截器**，直接复用[前端协议示例目录](https://github.com/macula-projects/macula-boot/tree/main/macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo)。业务只传普通 `params` / `data`，拦截器获取公钥与保护清单，按入口路径自动决定是否加密、签名，并还原响应 `Result.data`。签名由前端生成、网关验签；当前网关不签名响应，前端没有响应验签步骤。

##### 引入协议工具与 Axios 请求封装

将下面的文件复制到前端静态资源目录，例如 `/assets/gateway-crypto/`，保留相对目录与许可证。下面的源码链接固定到已核对的提交；页面用的 `demo.js`、表单和诊断面板无需引入业务项目。

| 文件 | 用途 | 完整源码 |
| --- | --- | --- |
| `crypto-client.js` | SM2 / SM4、SHA-256 签名、Query 编码、Ant 路径匹配及 Result 处理 | [协议工具](https://github.com/macula-projects/macula-boot/blob/dee061283c4bda7fa2050c84711fe150c16e2316/macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/crypto-client.js) |
| `request.js` | 创建 Axios 实例、缓存并刷新元数据、请求加密 / 签名与响应解密 | [请求封装](https://github.com/macula-projects/macula-boot/blob/dee061283c4bda7fa2050c84711fe150c16e2316/macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/request.js) |
| `vendor/axios.min.js` | Axios 1.21.1 浏览器发行文件 | [Axios 资源](https://github.com/macula-projects/macula-boot/blob/dee061283c4bda7fa2050c84711fe150c16e2316/macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/vendor/axios.min.js) |
| `vendor/sm2.js`、`vendor/sm4.js` | sm-crypto 0.5.8 浏览器发行文件 | [SM2](https://github.com/macula-projects/macula-boot/blob/dee061283c4bda7fa2050c84711fe150c16e2316/macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/vendor/sm2.js)、[SM4](https://github.com/macula-projects/macula-boot/blob/dee061283c4bda7fa2050c84711fe150c16e2316/macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/vendor/sm4.js) |
| `vendor/README.md`、`vendor/LICENCE_MIT`、`vendor/AXIOS_LICENSE` | 第三方版本、校验值与许可证 | [资源说明](https://github.com/macula-projects/macula-boot/blob/dee061283c4bda7fa2050c84711fe150c16e2316/macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/vendor/README.md)、[国密库许可证](https://github.com/macula-projects/macula-boot/blob/dee061283c4bda7fa2050c84711fe150c16e2316/macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/vendor/LICENCE_MIT)、[Axios 许可证](https://github.com/macula-projects/macula-boot/blob/dee061283c4bda7fa2050c84711fe150c16e2316/macula-boot-examples/macula-example-alibaba-gateway/src/main/resources/static/crypto-demo/vendor/AXIOS_LICENSE) |

按依赖顺序加载，随后再执行自己的业务脚本；使用 HTTPS 或 localhost，以便调用浏览器安全随机源与 Web Crypto：

```html
<script src="/assets/gateway-crypto/vendor/axios.min.js"></script>
<script src="/assets/gateway-crypto/vendor/sm2.js"></script>
<script src="/assets/gateway-crypto/vendor/sm4.js"></script>
<script src="/assets/gateway-crypto/crypto-client.js"></script>
<script src="/assets/gateway-crypto/request.js"></script>
```

##### 创建实例与业务调用

下面代码放在上述资源加载后的业务模块中。`readAccessToken` 替换为项目现有登录态模块的读取函数；路径和字段替换为真实业务接口，并确保入口路径已配置路由、权限与保护规则。代码使用异步函数，普通脚本与模块脚本均可调用。

```javascript
// readAccessToken 由现有登录态模块提供，不在前端写死 Token 或应用 SK。
const request = globalThis.MaculaRequest.createRequest({
  baseURL: window.location.origin,
  getToken: () => readAccessToken()
});

async function loadOrder() {
  // 可选：提前加载。未提前调用时，首个业务请求会自动加载并缓存元数据。
  const { protectUrls } = await request.loadCryptoMetadata();

  // 传普通 Query；匹配 crypto/sign 清单时自动加密和签名。
  const detail = await request.get('/api/orders/detail', {
    params: { orderId: 'ORDER-001' }
  });
  return detail.data; // 拦截器返回统一 Result，data 已解密。
}

async function createOrder() {
  // 直接传 JSON 对象，不需要业务自行封装 { data: 密文 } 或添加签名头。
  const result = await request.post('/api/orders', {
    productCode: 'PRODUCT-001', quantity: 1
  });
  return result.data;
}

async function refreshGatewayKey() {
  // 网关换密钥或调整保护规则后主动刷新；不会自动重放先前的业务请求。
  await request.loadCryptoMetadata(true);
}
```

`createRequest` 直接返回 Axios 实例，支持常规的 `get` / `post` / `put` / `patch` / `delete` 调用、超时和 `AbortController.signal`。业务通过 `try/catch` 处理 HTTP、超时、取消与 Result 业务失败；不要自动重放可能产生副作用的请求。

保护方式由服务端清单决定，业务无需传入加密 / 签名开关：

| 入口路径命中情况 | 请求处理 | 响应处理 |
| --- | --- | --- |
| 同时命中 `crypto`、`sign` | 加密载荷，再对最终密文签名 | 解密成功 Result 的非空 `data` |
| 只命中 `crypto` | 加密载荷，发送 `sm4-key` / `sym-alg` | 解密成功 Result 的非空 `data` |
| 只命中 `sign` | 明文载荷参与签名，仍发送 `sm4-key`，不发送 `sym-alg` | 保持明文 |
| 都未命中 | 保留普通 Axios 参数与载荷，不附加保护头 | 保留普通响应数据，并检查返回的 Result |

封装仅向受保护、同源请求自动补充 `getToken` 返回的 Token；未命中保护清单的接口如需认证，应由现有认证逻辑提供 `Authorization`。跨源请求不自动补充 Token 或密钥，但调用方已设置的 Header 仍会保留。

匹配支持 `*`、`**`、`?` 与简单 `{变量}`，不支持 `{变量:正则}`；不支持的清单会报错。元数据使用独立 Axios 实例加载，获取并解密清单，合并并发加载。清单加密失败时可重取公钥并重试一次；持续失败会阻止业务请求。

##### 关键实现节选

以下节选来自上面链接的完整源码，用于说明协议；实际接入复制完整文件，不把节选当作完整请求封装。

SM2 使用 **C1C3C2**，为密文补回 `04` 点前缀；随机 SM4 密钥为 32 位十六进制字符串。SM4 使用 **ECB / PKCS7**，输出 Base64，与本页 `LocalCryptoService` 约定一致：

```javascript
function wrapKey(key, publicKey) {
    if (!/^04[0-9a-f]{128}$/i.test(publicKey) || !sm2.verifyPublicKey(publicKey))
        throw new Error('网关公钥格式无效，请重新加载。');
    return '04' + sm2.doEncrypt(key, publicKey, 1);
}

function encrypt(plain, key) {
    const bytes = sm4.encrypt(plain, key, { padding: 'pkcs#7', output: 'array' });
    return btoa(bytes.map((byte) => String.fromCharCode(byte)).join(''));
}
```

请求拦截器先通过 `request.getUri(config)` 得到实际 URL，再分别匹配加密与签名清单：

```javascript
const encrypted = settings.protectUrls.crypto.some((pattern) =>
    crypto.matches(pattern, url.pathname)
);
const signed = settings.protectUrls.sign.some((pattern) =>
    crypto.matches(pattern, url.pathname)
);
if (!encrypted && !signed) return config;
```

加密完成后调用 `signRequest`；JSON Body 先固定为最终发送的文本，再计算 SHA-256，并通过 `transformRequest` 保持原样发送。Query 按参数名排序、只取每个参数的首值且忽略空首值；Query 和 Body 摘要之间不额外插入 `&`：

```javascript
async function signRequest(url, body, key, timestamp, nonce) {
    const bodyHash = body == null || body === '' ? null : await sha256(body);
    const params = signingQuery(url.searchParams) + (bodyHash ? 'SHA-256=' + bodyHash : '');
    const signature = await sha256(url.pathname + params + key + timestamp + nonce);
    return { signature, bodyHash, algorithm: 'SHA-256', timestamp, nonce };
}
```

`request.js` 为当前标签页和网关 Origin 缓存有效期 5 分钟的 SM4 会话密钥，可在刷新后继续用于清单和业务保护请求。公钥变化或密钥过期时更新。每次请求仍通过以 Axios config 为键的 `WeakMap` 记录当次所用密钥，响应时按请求读取。成功 Result 的 `data` 经 `crypto.decrypt`、`crypto.decodeData` 还原；对象 / 数组解析为 JSON，普通字符串保持字符串。HTTP、超时与取消保留 Axios 错误，Result 失败会拒绝，不对未加密错误强行解密，也不自动重试；结束后清除请求上下文。

##### 接入限制与验证

加密 GET / DELETE 的参数先按 `name=value&...` 拼成明文，再整体加密；不能先对明文调用 `URLSearchParams.toString()`，否则网关重建 Query 时可能二次编码。外层 `data` 密文通过 `URLSearchParams` 编码，保留 Base64 中的 `+`、`/`、`=`。当前协议无法可靠往返 Query 中的 `&`、`+`、双引号、控制字符或非法参数名，封装会拒绝，应改用 JSON Body；也不接受预包装 `data` 或 Query 凭据 `access_token`。

受保护 GET / DELETE 不带 Body；加密 POST / PUT / PATCH 将参数放入 JSON `data`，不使用 Query。封装支持 JSON 请求与 JSON Result 响应，不覆盖文件上传、文件下载或流式接口。不要在签名后继续修改路径、Query 或 Body，也不要重复添加保护头。默认使用 Axios 的 `fetch` 适配器以禁止受保护请求重定向；生产接入省略会展示业务明文的 `onTrace` 诊断回调。

验证时分别检查普通访问、仅加密、仅签名及加密加签名四种清单组合：合法请求应在下游恢复明文，前端得到正确业务结果；篡改载荷或签名、过期时间戳和重放 nonce 应被拒绝。另检查并发请求密钥隔离、公钥刷新、HTTP / Result 失败与取消。不将前端代码验证等同于真实网关联调通过。

### AK/SK：应用 HMAC 认证

HMAC 请求在入口授权管理器中先进入系统调用分支，随后由 `KongApiGlobalFilter`（order 200）实际验签；入口放行不代表签名已经通过。系统调用通过 HMAC Authorization Header 表明应用并提交签名：

```http
Authorization: hmac username="<AK>", algorithm="hmac-sha256", signature="<Base64签名>"
Date: <当前请求的 HTTP-date>
```

这是协议结构示意，签名必须根据本次请求生成。SK 只用于生成签名，不随请求发送。

网关的 `KongApiGlobalFilter` / `KongApiUtils` 会：

1. 根据网关 `spring.application.name` 解析网关归属租户，读取 System Redis 的应用凭据，并要求应用归属租户与网关一致。
2. 检查应用来源 IP 和 System 发布的入口接口授权，两项均通过才可调用。
3. 校验 Date 的时间窗口（当前为 5 分钟）和 HMAC 签名。
4. 将通过校验的应用身份与有效认证租户交给 JWT 转换；认证租户优先取 `authTenantId`，未配置则取应用归属 `tenantId`。

GET / DELETE 的签名串包含 `date`、方法、路径及原始 Query；其他请求追加原始请求体的 SHA-256 摘要。Query 的编码、顺序和 body 字节应与实际发送内容一致。

AK/SK 的应用 URL 范围与 Token 的角色 URL 规则是两套不同判断，不能把 HMAC 认证成功理解为获得登录用户角色。

#### 应用归属与认证租户

| 字段 / 配置 | 用途 |
| --- | --- |
| 应用 `tenantId` | 平台应用的归属租户，用于管理与网关接入隔离 |
| 应用 `authTenantId` | AK/SK 认证后的默认业务租户，未配置时沿用归属租户 |
| 网关 `spring.application.name` | 必须以租户编码为前缀；忽略大小写，多个匹配取最长前缀 |

System 维护 `macula:cloud:system:tenants` Hash（租户编码 → ID）；网关直接从映射解析归属，不配置 `macula.gateway.tenant-id`。

**命名约定：网关应用名以租户编码为前缀，忽略大小写。**

- 网关 `macula-samples-gateway` 的租户编码建议为 `macula-samples`；映射 ID 为 `12` 时，网关归属租户 `12`。
- `MACULA-SAMPLES` 同样匹配，但不能登记两个仅大小写不同的租户编码。
- `macula` 与 `macula-samples` 同时匹配时，使用更长的 `macula-samples`。

应用名缺失、无映射匹配或命中值非法时，网关使用未知标记 `-1`，拒绝 AK/SK 接入。

**应用与网关必须属于同一归属租户。** 以归属 `12` 的网关为例：

- 应用归属 `12`、认证租户 `30`：归属检查通过，权限及签名也通过后，JWT 默认业务租户为 `30`。
- 应用归属 `20`、认证租户 `30`：归属不符，不能接入此网关。
- 不同认证租户仅平台 ROOT 可配置，目标租户必须存在；该配置不放宽归属隔离。

该校验适用于标准 HMAC 请求入口。opaque token 清理入口独立使用资源服务器 API Key；业务 API Key 通过独立的路由认证过滤器执行归属准入。认证结果保存在当前请求的可信属性中，再转为 JWT，不向 `TenantContextHolder` 写入临时切换值。调用方传入租户头不会改变网关归属或应用认证租户；下游业务是否允许临时切换，另按 [MyBatisPlus 租户插件](/docs/latest/01_services/框架基础/mybatisplus/#租户插件)落实。

租户映射和应用缓存须与当前 System 同步。升级次序及登记字段见[首次接入](/docs/latest/04_devmanual/首次接入macula-cloud/#1-登记业务应用)；不要在认证租户已不同于归属租户时直接回滚旧网关。

#### 应用接口授权与 IP 准入

System Redis 使用 `macula:cloud:system:app_perms:{tenantId}:{applicationId}` 发布所属应用获准访问的接口。AK/SK 和 API Key 以 `HTTP方法:/入口路径模式` 匹配改写前的路径，支持 Ant 模式。缺少规则、无匹配或缓存不可用时拒绝请求。

`permitIps` 每行一个 IPv4、IPv6 或 CIDR，最多 2000 字符。空值表示不限，配置后至少命中一条合法规则。地址缺失、未命中或存在非法规则时拒绝。检查使用网关实际连接对端，经过代理时需要按部署拓扑配置。

### 转换为内部 JWT

{{< process-diagram name="gateway-security-sequence" title="网关职责时序：外层安全、路由过滤链、HMAC 验签、JWT 转接和响应保护" >}}

这是过滤器全景图中 order 1000 的身份转接点。Bearer、SPA BFF、AK/SK 和 API Key 使用对应的入口认证和访问控制路径，通过后由 `AddJwtGlobalFilter` 写入：

```http
Authorization: Bearer <网关签发的JWT>
```

JWT 携带对应 Principal 的可信声明；Token 可带用户角色 / scope，AK/SK 和 API Key 则以应用身份为主。应用身份不能假定具有用户角色，额外声明可通过 `JwtClaimsCustomizer` 定制。

签名密钥和下游验签配置见 [JWT 签名材料与 JWKS](#jwt-签名材料与-jwks)。接口加解密使用独立的 SM2 / SM4 密钥。

### 独立 System Redis

网关自身的 Redis 保存认证缓存与签名 nonce，System Redis 提供角色与应用信息。两者独立部署时，在应用中提供两套连接及模板。集中配置中的 `spring.data.redis.system.*` 为应用手动绑定的自定义前缀，需要配合下方 Java Bean 声明。

配置见本页[配置示例](#配置示例)。

`SYSTEM_REDIS_*` 连接信息由部署环境注入。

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
    @Primary
    @ConfigurationProperties(prefix = "spring.data.redis")
    public DataRedisProperties redisProperties() {
        return new DataRedisProperties();
    }

    @Bean
    @ConfigurationProperties(prefix = "spring.data.redis.system")
    public DataRedisProperties sysRedisProperties() {
        return new DataRedisProperties();
    }

    @Primary
    @Bean(destroyMethod = "shutdown")
    public RedissonClient redissonClient(ApplicationContext ctx, DataRedisProperties redisProperties) throws Exception {
        Config config = RedissonConfigBuilder.create().build(ctx, redisProperties, new RedissonProperties());
        return Redisson.create(config);
    }

    @Bean(destroyMethod = "shutdown")
    public RedissonClient sysRedissonClient(ApplicationContext ctx, DataRedisProperties sysRedisProperties)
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

上述扩展明确提供网关自身 `redisTemplate` 和访问平台数据的 `sysRedisTemplate`。外部 Token / JWT 缓存、签名 nonce 使用网关 Redis；URL 角色、应用密钥、API Key 使用 System Redis。单 Redis 与独立 System Redis 的连接配置按工程选择，不能只新增一个前缀就假定自动创建第二连接。

### Token 缓存移除

使用 IAM 专用资源服务器 API Key，协议、System Redis 凭据与集群要求见[撤销回调](#iam-专用-api-key-撤销回调)。清理网关缓存不等于撤销 IAM Token，也不取消已经开始的请求。

### Trace ID 响应头

有 Micrometer Tracer 且存在当前有效 Span 时，网关返回 `x-traceId` 以关联入口、下游调用与日志。`macula.gateway.trace-id-response-header-enabled` 默认 `true`；无 Tracer、无当前 Span 或关闭此项时不输出空响应头。

指标、链路、日志的采集与 OTLP 导出由 [Observability](/docs/latest/01_services/生产准备/observability/) 负责。WebFlux / Gateway 使用 `spring.reactor.context-propagation: auto` 传播上下文，Trace ID 响应头开关不等于开启三类遥测导出。

响应阶段还会执行框架的代理响应写回；启用加解密时，`CryptoGlobalFilter` 安装的装饰器在写回过程中处理 Result.data。因此不能将请求侧 order 简单倒过来，当作所有响应逻辑的固定顺序。某个早期 WebFilter 或安全链直接返回时，后面的 Crypto、JWT、Trace 等 GlobalFilter 不会全部执行。

### 验证与排障

BFF 先验证同一网关接入两个 SPA 后可各自登录与退出，再用相同业务路径验证直接 Bearer 调用。敏感接口应验证首次补验、成功后转发以及 IAM 限量拒绝。可信转发头应分别检查可信代理与直连请求的下游来源和公开地址。

| 检查 | 预期与定位方法 |
| --- | --- |
| 先定位处理层 | 本地 JWK / 保护端点、安全链拒绝、路由不匹配、下游拒绝是不同位置；先用请求路径与脱敏错误定位。 |
| 入口分别验收 | 分别测试 Bearer、SPA BFF、HMAC、API Key 的合法与非法请求；某一种成功不代表其他认证分支已验证。 |
| 接口保护 | 测试缺少参数、过期时间戳、重复 nonce、修改载荷与合法签名；再验证下游收到明文及前端能解密返回数据。 |
| 转发与 JWT | 核对入口原始路径、StripPrefix 后路径、服务注册名与网关公钥来源；下游必须继续执行自己的安全检查。 |

<span id="签名材料与缓存边界"></span>

### 请求体与认证缓存

`macula.gateway.max-cached-body-size` 默认 10 MiB（10,485,760 字节），须大于零且不超过 2,147,483,647 字节。签名/加密的 POST、PUT、PATCH 请求在首次聚合时按实际字节数限制，包括未知 Content-Length 的分块流；聚合超限通过标准 HTTP 413 异常终止后续订阅。已有非 null 缓存对象按原逻辑直接传递，不转换类型、不重复读取或重新限额；普通未进入缓存分支的请求保持原行为。可用 `MACULA_GATEWAY_MAX_CACHED_BODY_SIZE` 调整，不能用 0 或负数关闭限制。过滤器不记录密钥和请求/响应明文。

Opaque Token 缓存命中仍校验 `exp`，过期缓存删除并重新内省；写入 TTL 使用从当前时间到 `exp` 的剩余时间，而非 `exp - iat`。非法 `exp` 拒绝认证；无 `exp` 时最多缓存 5 分钟。缓存键和撤销接口保持不变。

派生 JWT 的缓存键在原前缀后增加类型段：有 `JWT_ID` 使用 `id:`，否则使用 `u:`；API Key 与 HMAC 分别使用 `apikey:` 和 `hmac:` 类型段，并保留租户段。派生 JWT 缓存读写使用独立的有界调度。升级不回读旧派生键，旧值自然过期，撤销入口继续调用 `AddJwtGlobalFilter.buildKey`。应用间隔离沿用各网关独立缓存的部署方式。


### IAM 专用 API Key 撤销回调


复用 `POST /gateway/rm/opaqueToken`（由 `macula.gateway.rm-opaque-token-endpoint` 配置），请求为 `Authorization: Bearer <专用 API Key>`、JSON `{"token":"<access token>"}`。IAM 在资源服务器接入设置中维护实际 HTTPS 回调地址，首次保存生成独立 Key，与内省 OAuth client_secret 分开。成功响应沿用 `Result.success()`。

`RmOpaqueTokenEndpointFilter` 从 `sysRedisTemplate` 读取 System 发布的凭据摘要和路径，按 `spring.security.oauth2.resourceserver.opaquetoken.client-id` 绑定本网关身份。只接受单一 Header 凭据，拒绝 Query、重复 Header、错误 Key、错误资源服务器、错误路径及缺失/不可读取的缓存；失败不能降级绕过认证。清理端点仅认证 API Key；无凭据及 HMAC 请求均拒绝，没有认证关闭开关。构造器直接注入 `sysRedisTemplate`，自定义装配也须直接传入System凭据缓存连接。

System 缓存键为 `CacheConstants.IAM_CALLBACK_CREDENTIAL_PREFIX + resource_client_id`，Hash 含 `apiKeyDigest`（SHA-256十六进制）和 `path`，仅启用的真实资源服务器配置发布，禁用即删除；60秒TTL，30秒从数据库重建。此凭据不赋予普通业务 API 权限。网关的System Redis必须可读该缓存，token缓存仍使用原网关Redis；集群实例必须共享token缓存，否则需分别配置回调。

通过认证后只执行 opaque token 与关联派生 JWT 缓存清理。IAM 对账户所有待撤销access token逐个回调所有资源服务器，部分失败保留重试；这是尽力同步，允许与并发内省存在短暂不一致，不承诺版本水位或固定60秒收敛，也不取消已开始的请求。内省缓存和派生 JWT 沿用原实现。

### 签名与缓存验证

| 场景 | 预期结果与定位 |
| --- | --- |
| 超限加密 / 签名请求 | 首次聚合超过 `max-cached-body-size` 返回 HTTP 413；调大限额前检查业务请求大小与网关内存。 |
| 已到期的 opaque Token | 缓存命中也不能继续复用过期身份；检查 Token 的 `exp` 与内省响应。 |
| 升级后的派生 JWT 缓存 | 使用带 `id:` / `u:` 分类的新键；旧键自然过期，无需通过清空整个 Redis 升级。 |

## 依赖引入

以下为组件 POM 的直接依赖（不含测试依赖），用于了解依赖组成；引入上方 Starter 后由 Maven 传递解析，无需在应用中逐项重复声明。版本由父 POM / BOM 管理。

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway-server-webflux</artifactId>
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

<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing</artifactId>
</dependency>
```

## 版权说明

- oauth2-oidc-sdk：https://github.com/hidglobal/oauth-2.0-sdk-with-openid-connect-extensions/blob/master/LICENSE.txt
- caffeine：https://github.com/ben-manes/caffeine/blob/master/LICENSE
- spring-cloud-gateway：https://github.com/spring-cloud/spring-cloud-gateway/blob/main/LICENSE.txt

Macula Boot 使用 [Apache License 2.0](https://github.com/macula-projects/macula-boot/blob/3fbd28dc74d683055d27b81929971c0e45047878/LICENSE)。
