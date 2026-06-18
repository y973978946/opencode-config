---
name: "draw-io-mcp"
description: "调用draw.io MCP工具生成图表并自动在浏览器中打开。当用户要求画图、流程图、架构图、时序图、ER图或生成图表时调用此skill。解决历史缓存问题，每次生成新图表。"
---

# 自动启动draw.io MCP并画图

## 问题说明

使用draw.io MCP工具时，直接打开 `https://app.diagrams.net/` 会显示历史缓存图，而不是新生成的图。这是因为draw.io会保存浏览器本地缓存。

## 最终解决方案（按优先级排序）

### 方案1：使用Kroki在线服务生成图片（推荐）

Kroki可以将Mermaid代码直接转换为图片，通过URL参数传递，无需长链接：

```
https://kroki.io/mermaid/svg/eNqLrlb...（base64压缩后的代码）
```

**优点**：
- 链接相对较短
- 直接显示图片，无需点击
- 无缓存问题

### 方案2：使用Mermaid Ink（短链接服务）

Mermaid Ink可以将Mermaid代码转换为短链接：

```
https://mermaid.ink/img/...（短哈希）
```

**使用方法**：
1. 访问 https://mermaid.ink/
2. 粘贴Mermaid代码
3. 获取短链接

### 方案3：使用GitHub + jsDelivr托管图片

1. 生成PNG/SVG图片
2. 上传到GitHub仓库
3. 通过jsDelivr CDN访问

```
https://cdn.jsdelivr.net/gh/username/repo/path/to/diagram.png
```

### 方案4：使用清除缓存的draw.io（备用）

如果必须使用draw.io，使用以下URL清除缓存：

```
https://app.diagrams.net/?splash=0&clibs=0&clearCache=1#Uhttps://raw.githubusercontent.com/user/repo/branch/diagram.drawio
```

## 最佳实践

1. **优先使用Kroki服务** - 链接短，直接显示图片
2. **使用Mermaid Ink短链接** - 易于分享
3. **生成图片文件保存到项目目录** - 用户可以直接查看
4. **同时提供Mermaid源代码** - 方便用户修改

## 使用步骤

### 步骤1：生成Mermaid代码

```mermaid
flowchart TB
    A[开始] --> B{判断}
    B -->|是| C[处理1]
    B -->|否| D[处理2]
    C --> E[结束]
    D --> E
```

### 步骤2：生成图片文件

使用Kroki CLI或Mermaid CLI生成图片：

```bash
# 使用Kroki（推荐）
curl https://kroki.io/mermaid/png -d "diagram_source=$(cat diagram.mmd)" > diagram.png

# 或使用Mermaid CLI
npx -y @mermaid-js/mermaid-cli mmdc -i diagram.mmd -o diagram.png
```

### 步骤3：提供多种查看方式

1. **图片文件路径** - 用户直接打开查看
2. **Kroki在线链接** - 浏览器直接显示图片
3. **Mermaid源代码** - 可复制到任何工具编辑

## 示例输出格式

---

## 图表已生成

### 查看图片
📁 图片已保存至：`path/to/diagram.png`

### 在线查看
![流程图](https://kroki.io/mermaid/svg/xxxxx)

### 源代码（可复制）
```mermaid
你的mermaid代码
```

---

## 注意事项

- 不要直接发送 `https://app.diagrams.net/` 裸链接（有缓存问题）
- 不要发送过长的base64链接（体验差）
- 优先生成图片文件保存到项目目录
- 同时提供Mermaid源代码方便修改
