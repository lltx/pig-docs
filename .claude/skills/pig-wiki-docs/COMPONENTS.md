# 自定义组件参考

本文档详细介绍 pig-wiki 支持的所有自定义 Markdown 组件。

---

## 提示框组件

pig-wiki 提供 4 种提示框变体，用于突出显示不同类型的信息。

### tip - 提示

蓝色提示框，用于一般性提示信息。

```markdown
<tip title="可选标题">
提示内容，支持 **Markdown** 格式。

- 可以包含列表
- 可以包含代码 `example`
</tip>
```

**属性**:
| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| title | string | 否 | 提示框标题 |

### success - 成功

绿色提示框，用于成功状态或正面信息。

```markdown
<success title="操作成功">
您的配置已保存。
</success>
```

### warning - 警告

黄色/琥珀色提示框，用于警告信息。

```markdown
<warning title="注意">
此功能将在下个版本中废弃。
</warning>
```

### danger - 危险

红色提示框，用于危险操作警告。

```markdown
<danger title="危险操作">
此操作将删除所有数据，且不可恢复！
</danger>
```

---

## 代码块组件

pig-wiki 使用 Prism 进行语法高亮，支持 40+ 编程语言。

### 基础用法

````markdown
```javascript
const hello = "world";
```
````

### 带标题的代码块

````markdown
```java title="Application.java"
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```
````

### 支持的语言

| 语言 | 标识符 |
|------|--------|
| Java | `java` |
| JavaScript | `javascript`, `js` |
| TypeScript | `typescript`, `ts` |
| Python | `python`, `py` |
| Go | `go` |
| Rust | `rust` |
| SQL | `sql` |
| Bash/Shell | `bash`, `shell`, `sh` |
| YAML | `yaml`, `yml` |
| JSON | `json` |
| XML | `xml` |
| HTML | `html` |
| CSS | `css` |
| Dockerfile | `dockerfile`, `docker` |
| Markdown | `markdown`, `md` |
| Properties | `properties` |
| Nginx | `nginx` |

---

## 标签页组件

用于展示多种并列内容，如不同语言的代码示例或不同工具的配置。

### tabs - 标签容器

```markdown
<tabs defaultValue="default-tab-value">
  <tab title="标签名" value="tab-value">
    内容
  </tab>
</tabs>
```

**属性**:
| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| defaultValue | string | 是 | 默认激活的标签 value |

### tab - 标签项

**属性**:
| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| title | string | 是 | 标签显示名称 |
| value | string | 是 | 标签唯一标识 |

### 完整示例

````markdown
<tabs defaultValue="maven">
  <tab title="Maven" value="maven">
```xml
<dependency>
    <groupId>com.pig4cloud</groupId>
    <artifactId>pig-common</artifactId>
    <version>3.0.0</version>
</dependency>
```
  </tab>
  <tab title="Gradle" value="gradle">
```groovy
implementation 'com.pig4cloud:pig-common:3.0.0'
```
  </tab>
</tabs>
````

---

## 步骤组件

用于展示有序的操作步骤。

### steps - 步骤容器

```markdown
<steps titleSize="h3">
  <step>...</step>
</steps>
```

**属性**:
| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| titleSize | `p` \| `h2` \| `h3` | 否 | 标题大小，默认 `p` |

### step - 步骤项

```markdown
<step title="步骤标题" stepNumber="1">
步骤内容，支持 Markdown。
</step>
```

**属性**:
| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| title | string | 是 | 步骤标题 |
| stepNumber | string | 否 | 步骤编号 (可用图标替代) |

### 完整示例

```markdown
<steps titleSize="h3">
  <step title="克隆项目" stepNumber="1">
使用 Git 克隆项目代码：

```bash
git clone https://gitee.com/log4j/pig.git
```
  </step>
  <step title="导入项目" stepNumber="2">
使用 IDEA 导入项目，等待 Maven 依赖下载完成。
  </step>
  <step title="初始化数据库" stepNumber="3">
执行 `db` 目录下的 SQL 脚本初始化数据库。
  </step>
  <step title="启动服务" stepNumber="4">
按以下顺序启动服务：

1. PigNacosApplication
2. PigGatewayApplication
3. PigAuthApplication
4. PigAdminApplication
  </step>
</steps>
```

---

## 折叠面板组件

用于折叠/展开内容，适合可选阅读的详细信息。

### accordion - 单个折叠面板

```markdown
<accordion title="标题" description="可选描述">
折叠的内容
</accordion>
```

**属性**:
| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| title | string | 是 | 面板标题 |
| description | string | 否 | 面板描述 |

### accordionGroup - 折叠面板组

```markdown
<accordionGroup allowMultiple="true" defaultOpenItems="[0]">
  <accordion title="第一项">内容1</accordion>
  <accordion title="第二项">内容2</accordion>
</accordionGroup>
```

**属性**:
| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| allowMultiple | `"true"` \| `"false"` | 否 | 是否允许多个同时展开 |
| defaultOpenItems | string | 否 | 默认展开项的索引数组，如 `"[0,1]"` |

### 完整示例

```markdown
<accordionGroup allowMultiple="true" defaultOpenItems="[0]">
  <accordion title="常见问题 1：如何配置数据源？">
修改 `application.yml` 中的数据库配置：

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/pig
    username: root
    password: root
```
  </accordion>
  <accordion title="常见问题 2：如何修改端口？">
在配置文件中修改 `server.port` 属性。
  </accordion>
</accordionGroup>
```

---

## 表格

### 标准 GFM 表格

```markdown
| 字段 | 类型 | 说明 |
|------|------|------|
| id | Long | 主键 |
| name | String | 名称 |
| createTime | Date | 创建时间 |
```

**对齐方式**:
- `:---` 左对齐
- `:---:` 居中
- `---:` 右对齐

```markdown
| 左对齐 | 居中 | 右对齐 |
|:-------|:----:|-------:|
| A      | B    | C      |
```

---

## 媒体组件

### 图片

图片自动支持点击放大查看，支持鼠标滚轮缩放和拖拽。

```markdown
![图片描述](./images/screenshot.png)
```

### 视频嵌入

```markdown
<video src="https://example.com/video.mp4" />
```

### iframe 嵌入

```markdown
<iframe src="https://example.com/embed" height="400" />
```

---

## 引用块

```markdown
> 这是一段引用
>
> 可以包含多行内容
```

支持嵌套引用：

```markdown
> 一级引用
> > 二级引用
```
