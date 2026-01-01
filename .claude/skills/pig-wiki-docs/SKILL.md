---
name: pig-wiki-docs
description: 编写 pig-wiki 文档。当用户需要编写 wiki 文档、技术文档、帮助文档，或者提到 pig-wiki、文档编写时使用此技能。
---

# pig-wiki 文档编写指南

本技能帮助你编写符合 pig-wiki 项目规范的 Markdown 文档。

## 快速参考

### 基础 Markdown

pig-wiki 支持 GitHub Flavored Markdown (GFM)：

| 语法 | 效果 |
|------|------|
| `# 标题` | 一级标题 (自动生成锚点) |
| `**粗体**` | **粗体** |
| `*斜体*` | *斜体* |
| `~~删除线~~` | ~~删除线~~ |
| `` `代码` `` | 内联代码 |
| `[链接](url)` | 超链接 |
| `![图片](url)` | 图片 (支持点击放大) |

### 代码块

使用三个反引号包裹代码，支持 40+ 语言语法高亮：

````markdown
```java title="HelloWorld.java"
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```
````

**支持的语言**: java, javascript, typescript, python, go, rust, sql, bash, yaml, json, xml, html, css, dockerfile 等

### 自定义组件

#### 提示框

```markdown
<tip title="提示">
这是一条提示信息，支持 **Markdown** 格式。
</tip>

<success title="成功">
操作成功完成！
</success>

<warning title="警告">
请注意此操作可能带来的影响。
</warning>

<danger title="危险">
此操作不可逆，请谨慎操作！
</danger>
```

#### 标签页

```markdown
<tabs defaultValue="maven">
  <tab title="Maven" value="maven">
    Maven 配置内容
  </tab>
  <tab title="Gradle" value="gradle">
    Gradle 配置内容
  </tab>
</tabs>
```

#### 步骤指引

```markdown
<steps>
  <step title="安装依赖" stepNumber="1">
    运行 `npm install` 安装依赖
  </step>
  <step title="启动服务" stepNumber="2">
    运行 `npm run dev` 启动服务
  </step>
</steps>
```

#### 折叠面板

```markdown
<accordion title="点击展开详情">
折叠的内容在这里
</accordion>
```

### 表格

标准 GFM 表格：

```markdown
| 列1 | 列2 | 列3 |
|-----|-----|-----|
| A   | B   | C   |
```

## 详细文档

- 组件详细用法参见 [COMPONENTS.md](COMPONENTS.md)
- 完整示例参见 [EXAMPLES.md](EXAMPLES.md)

## 编写规范

1. **使用语义化标题** - H1 用于页面标题，H2 用于主要章节，H3 用于子章节
2. **代码块标注语言** - 始终为代码块指定语言以获得语法高亮
3. **使用提示框** - 重要信息使用 `<tip>`，警告使用 `<warning>`，危险操作使用 `<danger>`
4. **步骤使用 steps** - 多步骤操作使用 `<steps>` 组件
5. **配置对比用 tabs** - 多种配置方式 (如 Maven/Gradle) 使用 `<tabs>` 组件
