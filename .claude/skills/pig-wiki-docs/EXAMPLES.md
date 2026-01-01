# 文档示例与模板

本文档提供 pig-wiki 文档编写的完整示例和常用模板。

---

## 功能文档模板

适用于介绍某个功能模块的文档。

````markdown
# 功能名称

简短介绍功能的用途和核心价值。

## 功能概述

| 功能 | 说明 |
|------|------|
| 功能点1 | 具体说明 |
| 功能点2 | 具体说明 |

## 快速开始

<steps>
  <step title="步骤一" stepNumber="1">
第一步的操作说明。
  </step>
  <step title="步骤二" stepNumber="2">
第二步的操作说明。
  </step>
</steps>

## 配置说明

<tabs defaultValue="yaml">
  <tab title="YAML 配置" value="yaml">
```yaml
feature:
  enabled: true
  option: value
```
  </tab>
  <tab title="Properties 配置" value="properties">
```properties
feature.enabled=true
feature.option=value
```
  </tab>
</tabs>

## 使用示例

```java title="Example.java"
// 示例代码
```

## 常见问题

<accordionGroup>
  <accordion title="问题一">
解答内容。
  </accordion>
  <accordion title="问题二">
解答内容。
  </accordion>
</accordionGroup>
````

---

## API 文档模板

适用于 API 接口文档。

````markdown
# 接口名称

## 接口说明

简短描述接口的用途。

## 请求信息

| 项目 | 说明 |
|------|------|
| URL | `/api/v1/resource` |
| Method | `POST` |
| Content-Type | `application/json` |

## 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| id | Long | 是 | 资源ID |
| name | String | 是 | 资源名称 |
| description | String | 否 | 描述信息 |

## 请求示例

```json
{
  "id": 1,
  "name": "示例",
  "description": "这是一个示例"
}
```

## 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| code | Integer | 状态码 |
| msg | String | 提示信息 |
| data | Object | 返回数据 |

## 响应示例

<tabs defaultValue="success">
  <tab title="成功响应" value="success">
```json
{
  "code": 0,
  "msg": "success",
  "data": {
    "id": 1,
    "name": "示例"
  }
}
```
  </tab>
  <tab title="失败响应" value="error">
```json
{
  "code": 500,
  "msg": "操作失败",
  "data": null
}
```
  </tab>
</tabs>
````

---

## 安装部署文档模板

适用于安装、部署相关文档。

````markdown
# 安装部署指南

## 环境要求

| 组件 | 版本要求 |
|------|---------|
| JDK | 17+ |
| MySQL | 8.0+ |
| Redis | 6.0+ |

<warning title="版本要求">
请确保使用推荐版本，低版本可能存在兼容性问题。
</warning>

## 安装步骤

<steps titleSize="h3">
  <step title="准备环境" stepNumber="1">
安装 JDK 17：

```bash
# Ubuntu/Debian
apt install openjdk-17-jdk

# CentOS/RHEL
yum install java-17-openjdk
```
  </step>
  <step title="下载程序" stepNumber="2">
从发布页面下载最新版本：

```bash
wget https://example.com/app-latest.tar.gz
tar -xzf app-latest.tar.gz
```
  </step>
  <step title="配置服务" stepNumber="3">
修改配置文件：

```yaml title="application.yml"
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/app
    username: root
    password: your-password
```
  </step>
  <step title="启动服务" stepNumber="4">
```bash
./bin/startup.sh
```

<tip title="验证">
访问 http://localhost:8080 验证服务是否正常启动。
</tip>
  </step>
</steps>

## 常见问题

<accordionGroup allowMultiple="true">
  <accordion title="端口被占用怎么办？">
修改配置文件中的 `server.port` 或使用以下命令查找占用进程：

```bash
lsof -i :8080
```
  </accordion>
  <accordion title="数据库连接失败">
1. 确认 MySQL 服务已启动
2. 检查用户名密码是否正确
3. 确认数据库已创建
  </accordion>
</accordionGroup>
````

---

## 路线图/版本规划模板

适用于产品路线图文档。

````markdown
# 产品路线图

## 版本规划

| 状态 | 说明 |
|------|------|
| 🔴 | 计划中 |
| 🟡 | 开发中 |
| 🟢 | 已完成 |

## 🟢 v1.0 基础版本

| 功能 | 状态 | 说明 |
|------|------|------|
| 用户管理 | 🟢 | 用户增删改查 |
| 权限控制 | 🟢 | RBAC 权限模型 |

## 🟡 v1.1 功能增强

| 功能 | 状态 | 说明 |
|------|------|------|
| 新功能A | 🟡 | 开发中 |
| 新功能B | 🔴 | 计划中 |

## 🔴 v2.0 重大更新

- 架构升级
- 性能优化
- 新模块上线
````

---

## 最佳实践

### 1. 标题层级

```markdown
# 页面标题 (仅使用一次)

## 主要章节

### 子章节

#### 小节 (尽量避免使用 H4 及以下)
```

### 2. 提示框使用场景

| 组件 | 使用场景 |
|------|---------|
| `<tip>` | 一般提示、技巧、建议 |
| `<success>` | 成功信息、正面结果 |
| `<warning>` | 警告信息、注意事项、废弃通知 |
| `<danger>` | 危险操作、不可逆操作、安全警告 |

### 3. 代码块规范

```markdown
✅ 正确：指定语言和标题
```java title="UserController.java"
@GetMapping("/user")
public User getUser() { ... }
```

❌ 错误：不指定语言
```
public User getUser() { ... }
```
```

### 4. 表格使用建议

- 少于 3 列的简单数据优先使用列表
- 参数说明、配置项等结构化数据使用表格
- 表格内容简洁，避免过长的描述

### 5. 步骤 vs 列表

使用 `<steps>` 的场景：
- 有明确先后顺序的操作
- 步骤较长，包含代码或详细说明

使用普通列表的场景：
- 无顺序要求
- 简单枚举

### 6. 标签页使用场景

- 多种语言的代码示例 (Java/Go/Python)
- 多种构建工具 (Maven/Gradle)
- 多种操作系统 (Linux/macOS/Windows)
- 多种配置格式 (YAML/Properties/JSON)

---

## 完整文档示例

以下是一个完整的功能文档示例：

````markdown
# 用户认证

## 概述

用户认证模块提供完整的身份验证解决方案，支持多种认证方式。

| 功能 | 说明 |
|------|------|
| 账号密码登录 | 传统的用户名密码认证 |
| OAuth2 登录 | 支持微信、GitHub 等第三方登录 |
| Token 管理 | JWT Token 的签发与刷新 |

## 快速开始

<steps titleSize="h3">
  <step title="添加依赖" stepNumber="1">
<tabs defaultValue="maven">
  <tab title="Maven" value="maven">
```xml
<dependency>
    <groupId>com.pig4cloud</groupId>
    <artifactId>pig-auth</artifactId>
    <version>3.0.0</version>
</dependency>
```
  </tab>
  <tab title="Gradle" value="gradle">
```groovy
implementation 'com.pig4cloud:pig-auth:3.0.0'
```
  </tab>
</tabs>
  </step>
  <step title="配置认证服务" stepNumber="2">
```yaml title="application.yml"
security:
  oauth2:
    client:
      client-id: pig
      client-secret: pig
```
  </step>
  <step title="使用认证" stepNumber="3">
```java title="LoginController.java"
@PostMapping("/login")
public Result<Token> login(@RequestBody LoginRequest request) {
    return authService.login(request);
}
```
  </step>
</steps>

## Token 说明

<tip title="Token 有效期">
默认 Access Token 有效期为 2 小时，Refresh Token 有效期为 7 天。
</tip>

<warning title="安全注意">
请勿在前端代码中硬编码 client-secret。
</warning>

## 常见问题

<accordionGroup>
  <accordion title="Token 过期如何刷新？">
使用 Refresh Token 调用刷新接口：

```bash
POST /oauth2/token?grant_type=refresh_token&refresh_token=xxx
```
  </accordion>
  <accordion title="如何自定义 Token 有效期？">
修改配置：

```yaml
security:
  oauth2:
    access-token-validity: 7200
    refresh-token-validity: 604800
```
  </accordion>
</accordionGroup>
````
