# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

[RuoYi-Vue springboot3 分支](https://gitee.com/y_project/RuoYi-Vue/tree/springboot3) v3.9.2 —— 基于 Spring Boot 3 + Vue 2 的前后端分离快速开发框架，内置 RBAC 权限管理、JWT 认证、代码生成器。
- **上游仓库：** [y_project/RuoYi-Vue](https://gitee.com/y_project/RuoYi-Vue) (Gitee)
- **本仓库：** [qq573314206/ruoyi-vue3-springboot3](https://github.com/qq573314206/ruoyi-vue3-springboot3) (GitHub)

- **后端技术栈：** Spring Boot 3.5.14, Spring Security, MyBatis 3.0.5, Redis, JWT, Druid 1.2.28, Fastjson2
- **前端技术栈：** Vue 2.6, Element UI 2.15, Vuex 3, Vue Router 3, Axios
- **环境要求：** JDK 17, Maven 3.6.3+, Node >= 8.9, MySQL 5.7+, Redis

## 模块结构

```
ruoyi-vue/
├── ruoyi-admin/              # 启动模块（入口：RuoYiApplication.java），Controller 层
├── ruoyi-common/             # 通用模块：实体类、注解（@DataScope/@RateLimiter/@Log）、枚举、常量、工具类、XSS 过滤器
├── ruoyi-framework/          # 框架模块：Security/JWT 配置、Druid/MyBatis/Redis 配置、AOP 切面（DataScope/Log/RateLimiter/DataSource）、过滤器
├── ruoyi-system/             # 业务模块：用户、角色、菜单、部门等系统管理，Service + Mapper
├── ruoyi-generator/          # 代码生成器模块，Velocity 模板在 resources/vm/
├── ruoyi-quartz/             # 定时任务模块
├── ruoyi-ui/                 # Vue 2.x 前端项目
├── sql/                      # 数据库初始化脚本
│   ├── ry_20260417.sql       # 核心业务表+数据
│   └── quartz.sql            # 定时任务表
└── pom.xml                   # 根 POM（多模块管理）
```

## 构建与运行

```bash
# 必须设置 JAVA_HOME
export JAVA_HOME=/Users/chenchanggu/Library/Java/JavaVirtualMachines/corretto-17.0.14/Contents/Home

# 编译所有模块
cd ruoyi-vue && mvn clean compile

# 打包（跳过测试）
mvn clean package -DskipTests

# 运行所有测试
mvn test

# 运行单个模块测试
mvn test -pl ruoyi-system

# 运行单个测试类
mvn test -pl ruoyi-system -Dtest=SysUserMapperTest

# 启动后端（开发环境）
cd ruoyi-admin && mvn spring-boot:run

# 启动前端（开发环境）
cd ruoyi-ui && npm run dev

# 前端打包
cd ruoyi-ui && npm run build:prod
```

启动类 `com.ruoyi.RuoYiApplication` 位于 `ruoyi-admin` 模块，排除了 `DataSourceAutoConfiguration`，因为数据源由 Druid 通过 `application-druid.yml` 管理。

## 关键架构

### 后端分层（经典三层架构）

- **Controller** (`ruoyi-admin/.../controller`) — REST 接口层，按业务模块分 system/monitor/tool/common 子包
- **Service** (`ruoyi-system/.../service`) — 业务逻辑层，分 interface 和 impl，继承 `IService<T>` / `ServiceImpl<M, T>` 模式
- **Mapper** (`ruoyi-system/.../mapper`) — MyBatis 数据访问层，XML 映射文件在各模块 `resources/mapper/` 目录下（通过 `classpath*:mapper/**/*Mapper.xml` 加载）

### 权限模型（RBAC）

- `sys_user` → `sys_user_role` → `sys_role` → `sys_role_menu` → `sys_menu` 标准五表结构
- 权限认证基于 **JWT**（无状态），登录生成 token，每次请求通过 `JwtAuthenticationTokenFilter`（`OncePerRequestFilter`）校验：从 `Authorization` 请求头提取 token → `TokenService` 验证 → 设置 `SecurityContext`
- 用户权限以 `Set<String>` 形式加载到 `LoginUser` 对象中
- 方法级权限：通过 `@EnableMethodSecurity` 启用 `@PreAuthorize` + `ss:hasPermi('权限字符串')` 或 `ss:hasRole('角色')` 实现按钮级控制
- 匿名访问地址：通过 `PermitAllUrlProperties` 配置 + `SecurityConfig.filterChain()` 硬编码（login、register、captchaImage、静态资源、swagger、druid 控制台）
- CSRF 已禁用，session 策略为 `STATELESS`

### 数据权限（DataScope）

`@DataScope` 注解 + `DataScopeAspect` AOP 切面实现数据过滤：

1. Controller 方法标注 `@DataScope(deptAlias="d", userAlias="u")`
2. 切面根据当前用户角色计算数据范围，拼接 SQL 条件注入到第一个 `BaseEntity` 参数的 `params.dataScope` 中
3. Mapper XML 通过 `${params.dataScope}` 引用该条件

支持五种数据范围：全部数据、自定义（角色-部门关联）、本部门、本部门及以下、仅本人。超级管理员（userId=1）不走数据权限过滤。

### 动态数据源

支持主从数据源切换，通过 `@DataSource` 注解 + `DataSourceAspect` AOP 实现。`application-druid.yml` 中配置主库/从库，从库默认关闭（`slave.enabled: false`）。

### 接口响应格式

所有接口统一返回 `AjaxResult`（code + msg + data）。`TableDataInfo` 继承自它，用于分页列表（增加 total、rows）。Controller 中使用 `AjaxResult.success(data)` 和 `AjaxResult.error(msg)` 构建返回。

## 核心配置位置

| 配置 | 文件 |
|------|------|
| 服务端口、Redis、JWT、MyBatis、文件上传、XSS 过滤、PageHelper、SpringDoc | `ruoyi-admin/src/main/resources/application.yml` |
| 数据库连接（主/从）、Druid 连接池、Druid 控制台（`/druid/*`） | `ruoyi-admin/src/main/resources/application-druid.yml` |
| Spring Security 过滤器链 | `ruoyi-framework/.../config/SecurityConfig.java` |
| 静态资源映射、CORS、XSS 过滤器注册 | `ruoyi-framework/.../config/ResourcesConfig.java` |
| 国际化 | `ruoyi-admin/src/main/resources/i18n/messages.properties` |

## 数据库

- 开发库：`ry-vue` @ `localhost:3306`（root / Qq@15913511482）
- 核心业务表：`sys_user`、`sys_role`、`sys_menu`、`sys_dept`、`sys_post`、`sys_dict_data`、`sys_dict_type`、`sys_config`、`sys_notice`、`sys_logininfor`、`sys_oper_log`、`sys_user_role`、`sys_role_menu`、`sys_role_dept`
- 代码生成器配置表：`gen_table`、`gen_table_column`
- Quartz 相关表见 `sql/quartz.sql`

## 前端架构

```
ruoyi-ui/src/
├── api/          # 接口请求封装，按模块分 system/monitor/tool
├── components/   # 公共 Vue 组件
├── directive/    # 自定义指令（权限指令 v-hasPermi/v-hasRole）
├── layout/       # 主布局：侧边栏 + 顶栏 + 页签 + 主内容区
├── router/       # Vue Router：静态路由 + 后端 getRouters 接口返回的动态路由
├── store/        # Vuex 状态管理，模块：user、permission、app、settings、tagsView
├── utils/        # request.js（axios 拦截器）、auth.js（token 管理）、permission.js
└── views/        # 页面组件，按模块分 system/monitor/tool/dashboard/login/register
```

### 前端认证流程（`src/permission.js` 路由守卫）

1. 无 token → 重定向到 `/login`（白名单：`/login`、`/register`）
2. 有 token 但未加载角色 → 调用 `GetInfo` → `GenerateRoutes` → 从后端 `getRouters` 获取动态路由 → `router.addRoutes()` 动态挂载 → 导航
3. 有 token 且已加载角色 → 直接放行

### 其他要点

- **Axios 拦截器**（`utils/request.js`）：请求拦截器自动注入 token；响应拦截器处理 401（自动登出）、显示错误提示
- **Token 存储：** 使用 `js-cookie` 存储在 cookie 中，`utils/auth.js` 提供 `getToken()` / `setToken()` / `removeToken()`
- **按钮级权限控制：** `v-hasPermi` 和 `v-hasRole` 指令控制按钮显隐

## 代码生成器

在 `gen_table` + `gen_table_column` 中配置表信息，通过生成器界面或 `GenController` 一键生成：

- Java：Controller、Service、ServiceImpl、Mapper、Entity
- 前端：index.vue（列表页）、modules/*.vue（表单页）
- Mapper XML
- SQL：菜单 + 按钮权限 INSERT

模板文件在 `ruoyi-generator/src/main/resources/vm/`（Velocity `.vm` 模板）。

## 开发约定

- **包扫描：** 所有模块必须在 `com.ruoyi.**` 下
- **MyBatis 类型别名：** 扫描 `com.ruoyi.**.domain`，实体类自动以首字母小写类名作为别名
- **Controller 写法：** `@RestController` + `@RequestMapping("/模块名/xxx")`，方法上依次标注 `@Log`（操作日志）、`@PreAuthorize`（权限校验）、`@DataScope`（数据过滤，按需）
- **Service 写法：** 接口在 `ruoyi-system/.../service/`，实现在 `.../service/impl/`，继承 `IService<T>` / `ServiceImpl<M, T>` 模式
- **超级管理员：** userId=1 的用户拥有所有权限，且跳过数据权限过滤
- **密码加密：** 使用 `BCryptPasswordEncoder` 加密用户密码
- **二开规范：** 在 `ruoyi-system` 新增业务 service/mapper，在 `ruoyi-admin` 新增 controller；前端在 `views` 下创建页面，在 `router` 中配置菜单权限标识
- 配置文件中的密码/密钥已做本地适配，正式环境需修改
