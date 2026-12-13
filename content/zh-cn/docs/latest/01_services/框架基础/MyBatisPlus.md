---
title: "Macula Boot Starter MyBatis Plus"
linkTitle: "MyBatisPlus"
weight: 3
source_path: "macula-boot-starters/macula-boot-starter-mybatis-plus/README.md"
source_paths: ["macula-boot-starters/macula-boot-starter-mybatis-plus/README.md"]
source_branch: "main"
source_commit: "3fbd28dc74d683055d27b81929971c0e45047878"
manual_content: true
source_refs: [{"repository": "https://github.com/macula-projects/macula-boot", "branch": "main", "commit": "5ff9b5c8e6166449ced7512cd3bf74a672aa922e", "paths": ["macula-boot-commons/src/main/java/dev/macula/boot/context/TenantContextHolder.java", "macula-boot-starters/macula-boot-starter-mybatis-plus/src/main/java/dev/macula/boot/starter/mp/config/MyBatisPlusAutoConfiguration.java", "macula-boot-starters/macula-boot-starter-security/src/main/java/dev/macula/boot/starter/security/utils/SecurityUtils.java", "macula-boot-starters/macula-boot-starter-web/src/main/java/dev/macula/boot/starter/web/filter/TenantFilter.java", "macula-boot-starters/macula-boot-starter-mybatis-plus/src/main/java/dev/macula/boot/starter/mp/config/MyBatisPlusProperties.java"]}, {"repository": "https://github.com/macula-projects/macula-boot", "branch": "main", "commit": "250bb889cb452d2d4182fab61602bab634cdf75b", "paths": ["macula-boot-starters/macula-boot-starter-mybatis-plus/README.md", "macula-boot-starters/macula-boot-starter-mybatis-plus/pom.xml", "macula-boot-starters/macula-boot-starter-mybatis-plus/src/main/java/dev/macula/boot/starter/mp/config/MyBatisPlusAutoConfiguration.java", "macula-boot-starters/macula-boot-starter-mybatis-plus/src/main/java/dev/macula/boot/starter/mp/handler/MyDataPermissionHandler.java", "macula-boot-starters/macula-boot-starter-mybatis-plus/src/main/java/dev/macula/boot/starter/mp/utils/SecurityUtils.java"]}, {"repository": "https://github.com/macula-projects/macula-boot", "branch": "main", "commit": "dee061283c4bda7fa2050c84711fe150c16e2316", "paths": ["macula-boot-starters/macula-boot-starter-mybatis-plus/README.md", "macula-boot-starters/macula-boot-starter-mybatis-plus/src/main/java/dev/macula/boot/starter/mp/entity/BaseEntity.java"]}]
---

## 概览

该模块主要使用alibaba druid作为数据源工具，mybatis-plus作为数据库操作框架

## 组件坐标

下列坐标以继承 [Macula Boot Parent](/docs/latest/00_introduce/概述/#依赖基线) 为前提，由 Parent 管理版本；无需重复声明版本。独立接入时按该节显式定义版本和依赖管理。

```xml

<dependency>
    <groupId>dev.macula.boot</groupId>
    <artifactId>macula-boot-starter-mybatis-plus</artifactId>
</dependency>
```

## 使用配置

### 配置示例

以下集中列出本页涉及的配置。可选能力按需保留，环境值按实际部署填写。

#### application.yml

```yaml
macula:
  mybatis-plus:
    tenant-enable: true
    data-permission-enable: true
    max-limit: 1000
    tenant-id: 1                            # 默认租户 ID，YAML 使用整数，不加 L
    tenant-suffixes: [tenant, TENANT]        # 需要租户隔离的表名后缀
    audit:
      create-by-name: createBy                # 创建人，默认createBy
      create-time-name: createTime            # 创建时间，默认createTime
      last-update-by-name: lastUpdateBy       # 最后更新人，默认lastUpdateBy
      last-update-time-name: lastUpdateTime   # 最后更新时间，默认lastUpdateTime
mybatis-plus:
  # MyBatis-Plus 3.5.2 起无需 type-enums-package；旧版配置示意：
  # type-enums-package: com.example.business.enums
  mapper-locations: classpath:/dev/macula/**/mapper/*Mapper.xml
```

### 关键配置

默认自动加载MyBatisPlusAutoConfiguration，已经开启了EnableTransactionManagement事务注解
可配置属性：

配置前缀为 `macula.mybatis-plus`；数据库连接使用 `spring.datasource.*`，MyBatis-Plus 原生选项使用 `mybatis-plus.*`。

| 属性 | 默认值 | 说明 |
| --- | --- | --- |
| `tenant-enable` | `true` | 开启租户拦截器 |
| `tenant-id` | `1` | 默认租户 ID |
| `tenant-suffixes` | `[tenant, TENANT]` | 参与租户过滤的表名后缀 |
| `data-permission-enable` | `true` | 开启数据权限拦截器 |
| `max-limit` | `1000` | 分页单页记录数上限 |
| `audit.create-by-name` / `audit.create-time-name` | `createBy` / `createTime` | 创建人 / 创建时间的 Java 属性名 |
| `audit.last-update-by-name` / `audit.last-update-time-name` | `lastUpdateBy` / `lastUpdateTime` | 更新人 / 更新时间的 Java 属性名 |

## 核心功能

### 阿里druid数据源配置

数据源的配置请参考[druid-spring-boot-starter 官方文档](https://github.com/alibaba/druid/tree/master/druid-spring-boot-starter)

### BaseEntity

默认提供自增主键和创建、更新审计字段。若数据库字段与默认约定不同，可实现自己的基础实体，并配置相应审计属性。以下为 BaseEntity 源码节选，省略包名与导入。

```java
@Getter
@Setter
public class BaseEntity implements Serializable {

    @Serial
    private static final long serialVersionUID = 1L;

    @JsonSerialize(using = ToStringSerializer.class)
    @Schema(description = "主键id")
    @TableId(value = "id", type = IdType.AUTO)
    private Long id;

    @Schema(description = "创建人")
    @TableField(fill = FieldFill.INSERT)
    private String createBy;

    @Schema(description = "创建时间")
    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;

    @Schema(description = "更新人")
    @TableField(fill = FieldFill.INSERT_UPDATE)
    private String lastUpdateBy;

    @Schema(description = "更新时间")
    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime lastUpdateTime;

}
```

### 主键策略

@TableId注解用于设置主键字段，通过IdType设置采用的主键策略，具体可以参考[官方文档](https://baomidou.com/pages/223848/#tableid)

#### （1）自动增长（默认）

IdType.AUTO：使用数据库自增长ID

#### （2）数据库序列

IdType.INPUT： 如果要使用数据库的序列，要使用@KeySequence注解，同时要定义IKeyGenerator实现类并注册到Spring

#### （3）分配ID

IdType.ASSIGN_ID和ASSIGN_UUID：分别使用雪花算法和 UUID，如要自定义雪花算法，则需要实现IdentifierGenerator接口，并且注册到Spring，但是不能与IKeyGenerator同时注册。

### 逻辑删除

通过@TableLogic注解标识逻辑删除字段，具体可参考[官方文档](https://baomidou.com/pages/6b03c5/#%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95)

### 通用枚举

配置见本页[配置示例](#配置示例)。

定义业务枚举并按 MyBatis-Plus 的枚举映射规则使用，具体参考[官方文档](https://baomidou.com/pages/8390a4/)。当前版本无需配置 `type-enums-package`，集中示例仅以注释保留旧版写法。

### 复杂查询

默认情况下自定义SQL的XML配置文件放在src/main/resources/mapper/*.xml目录下，不要放在src/main/java目录下，有可能编译的时候会忽略xml等资
源文件。如果不是放在/mapper目录下，需要单独配置：

配置见本页[配置示例](#配置示例)。

### 默认开启插件

#### 租户插件

{{< process-diagram name="tenant-boundaries" title="租户泳道图：平台登记、网关归属校验、认证租户、授权临时切换与数据插件" >}}

启用 `macula.mybatis-plus.tenant-enable` 后，插件为匹配 `tenant-suffixes` 的表添加租户条件；其他表不参与。当前默认后缀为 `tenant`、`TENANT`，不能假定所有表都会自动隔离。租户 ID 按以下顺序选择：

| 优先级 | 读取位置 | 含义 |
| --- | --- | --- |
| 1 | `TenantContextHolder.getCurrentTenantId()` | 仅已认证且非匿名 ROOT 可采用的临时租户 |
| 2 | `SecurityUtils.getTenantId()` | 登录 / AK/SK 认证后，内部 JWT 携带的默认业务租户 |
| 3 | `macula.mybatis-plus.tenant-id` | 前两者为空时的配置兜底值，默认 `1` |

OAuth Client 的租户配置决定登录关联的租户；AK/SK 应用的认证租户决定认证后的业务租户。应用归属租户另用于网关接入隔离，不由此插件选择或改变。概念关系见[请求链路](/docs/latest/00_introduce/请求链路/#租户边界)。

已认证 ROOT 在业务确认目标租户权限后，可临时切换。下面是同步业务方法内的示意代码；`targetTenantId` 必须先经过业务授权，不能直接信任请求参数：

```java
import dev.macula.boot.context.TenantContextHolder;

Long previousTenantId = TenantContextHolder.getCurrentTenantId();
try {
    TenantContextHolder.setCurrentTenantId(targetTenantId);
    // 当前身份为已认证 ROOT 时，命中租户表规则的 SQL 优先使用 targetTenantId。
    orderService.processForTenant();
} finally {
    if (previousTenantId == null) {
        TenantContextHolder.clearCurrentTenantId();
    } else {
        TenantContextHolder.setCurrentTenantId(previousTenantId);
    }
}
```

临时切换遵守以下边界：

- **身份**：Holder 不修改 Token，也不执行目标租户授权。
- **恢复**：嵌套调用恢复原值，最外层没有原值时清除，避免线程复用带入旧值。
- **传播**：异步和跨服务分别处理上下文，不能假定一次设置自动传遍服务链路。

Web Starter 当前优先读取 `tenantId` Header，再读取同名请求参数。需要注意：

- 参数解析和插件选租户都不校验访问权，业务须先确认目标租户权限。
- 不允许切换的接口应拒绝外部覆盖，并使用认证租户。
- 配置兜底值只用于缺少上下文时选值，不代表认证或授权结果。

#### 数据权限插件

在Mapper的方法上使用注解@DataPermission即可实现该方法按照用户角色关联的数据权限过滤数据。

```java

@Mapper
public interface SysUserMapper extends BaseMapper<SysUser> {
    @DataPermission(deptAlias = "u", userAlias = "u")
    Page<UserBO> listUserPages(Page<UserBO> page, UserPageQuery queryParams);
}
```

@DataPermission的定义和包含的属性如下：

```java

@Documented
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.METHOD})
public @interface DataPermission {
    // 部门ID所在表别名
    String deptAlias() default "";

    // 部门ID字段
    String deptIdColumnName() default "dept_id";

    // 用户ID所在表别名
    String userAlias() default "";

    // 用户ID字段
    String userIdColumnName() default "create_by";
}
```

数据权限范围定义如下：

```java
/**
 * {@code DataScopeEnum} 数据权限范围
 */
public enum DataScopeEnum implements IBaseEnum<Integer> {
    /**
     * value 越小，数据权限范围越大
     */
    ALL(0, "所有数据"), DEPT_AND_SUB(1, "部门及子部门数据"), DEPT(2, "本部门数据"), SELF(3, "本人数据"),
    DEFAULT(9, "默认范围");

    @Getter
    private Integer value;

    @Getter
    private String label;

    DataScopeEnum(Integer value, String label) {
        this.value = value;
        this.label = label;
    }
}
```

从原理来说，实际上是通过实现DataPermissionHandler，对具体的SQL语句根据用户的数据权限重新按照部门ID或者用户ID生成新的SQL语句过滤数据。

##### 数据权限用户名约定

SELF 用户名仅接受 `[A-Za-z0-9_]+`；空值或非法字符生成 `1 = 0`，不会删除字符后继续查询。合法值使用单引号 SQL 字面量。原 WHERE 与权限条件分别加括号，避免 OR 分支绕过；ALL / DEFAULT 策略保持原行为。

#### 分页插件

引入PaginationInnerInterceptor分页拦截器，返回IPage<T>接口，具体可参考[官方文档](https://baomidou.com/pages/97710a)

默认设置了最大返回记录数不能超过1000条。

在定义需要分页的API时，可以基于下面的类定义分页的属性，该基类用于查询请求入参，然后在Service实现中构造Mapper需要的Page实例。

```java
/**
 * {@code BasePageQuery} 带分页查询的基类
 *
 * @author rain
 * @since 2022/12/21 13:47
 */
@Data
@Schema
public class BasePageQuery {
    @Schema(description = "页码", example = "1")
    private int pageNum = 1;

    @Schema(description = "每页记录数", example = "10")
    private int pageSize = 10;
}

    @Override
    public IPage<UserVO> listUserPages(UserPageQuery queryParams) {

        // 查询数据
        Page<UserBO> userBoPage =
            this.baseMapper.listUserPages(new Page<>(queryParams.getPageNum(), queryParams.getPageSize()), queryParams);

        // 实体转换
        return userConverter.bo2Vo(userBoPage);
    }
```

#### 乐观锁插件

引入OptimisticLockerInnerInterceptor乐观锁插件，更新具有@Version注解的实体时会自动加上version=xx条件，这种情况下需要判断update的返回值是否大于等于 1或者是否是true，以判断更新是否成功，具体可参考[官方文档](https://baomidou.com/pages/0d93c0)

#### 防全表更新与删除插件

具体可参考[官方文档](https://baomidou.com/pages/f9a237)

#### 自动填充审计字段

默认的审计字段名称是createTime, lastUpdateTime, createBy, lastUpdateBy。数据库中的字段请转换为下划线。该名称由配置属性决定。
如果你先于MyBatisPlusAutoConfiguration定义MetaObjectHandler，则会使用你定义的类。

#### Duration类型映射

将数据库中的**BIGINT**或者**INTEGER**映射为**Duration**，数据库中的单位是秒。

#### 字段加解密

请参考 [Crypto章节](/docs/latest/01_services/框架基础/crypto/)

### 验证与排障

| 检查 | 预期与定位方法 |
| --- | --- |
| 基础映射 | 在开发库完成一次新增、按 ID 查询与修改，核对表名、列名、主键回填和审计字段。 |
| 隔离与范围 | 验证无临时值时使用认证租户、有授权临时值时优先使用该值、结束后恢复原值；确认表名命中 tenant-suffixes，未经授权的租户覆盖被后端拒绝。 |
| 查询异常 | 先核对 mapper 扫描与 mapper-locations，再检查 SQL 和参数；只在范围明确的测试环境查看脱敏 SQL。 |
| 事务与迁移 | 异常回滚后不应留下部分业务写入；分别验证空库初始化与已有库升级，不能通过重跑 V1 清库验收。 |

### 租户切换身份限制

只有已认证且非匿名的 ROOT 可以采用 Holder 中的临时租户；非 ROOT 忽略提示，继续按认证租户、配置兜底选择，不因提示本身返回 403。Holder 不执行目标租户授权，不修改 JWT。

## 依赖引入

```xml

<dependencies>
    <!-- macula-boot-commons -->
    <dependency>
        <groupId>dev.macula.boot</groupId>
        <artifactId>macula-boot-commons</artifactId>
    </dependency>

    <!-- crypto -->
    <dependency>
        <groupId>dev.macula.boot</groupId>
        <artifactId>macula-boot-starter-crypto</artifactId>
    </dependency>

    <!-- MySql -->
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- Druid -->
    <dependency>
        <groupId>com.alibaba</groupId>
        <artifactId>druid-spring-boot-starter</artifactId>
    </dependency>

    <!-- MyBatis -->
    <dependency>
        <groupId>com.baomidou</groupId>
        <artifactId>mybatis-plus-spring-boot4-starter</artifactId>
    </dependency>

    <dependency>
        <groupId>dev.macula.boot</groupId>
        <artifactId>macula-boot-starter-security</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

## 版权说明

- mybatis-plus：https://github.com/baomidou/mybatis-plus/blob/3.0/LICENSE
- mysql-connector-java：https://github.com/mysql/mysql-connector-j/blob/release/8.0/LICENSE
