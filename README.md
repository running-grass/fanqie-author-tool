# 番茄小说作者工具

一个用于管理番茄小说作者后台的 CLI 工具。

## 功能特性

- 🔐 设置和管理 Cookie
- 👤 获取作者信息
- 📚 获取作品列表
- 📁 获取卷列表
- 📄 获取章节列表
- ➕ 新增卷
- ✏️ 修改卷信息
- 🗑️ 删除卷
- 📝 发布章节（支持定时发布）
- 📤 导出 HTML

## 安装

```bash
npm install -g fanqie-author-tool
```

## 使用方法

### 设置 Cookie

```bash
fanqie-cli set-cookie "your_cookie_here"
```

### 获取作者信息

```bash
fanqie-cli get-info
```

### 获取作品列表

```bash
fanqie-cli list-books
fanqie-cli list-books --page 2 --size 20
```

### 获取卷列表

```bash
fanqie-cli list-volumes <bookId>
```

### 获取章节列表

```bash
fanqie-cli list-chapters <bookId> <volumeId>
fanqie-cli list-chapters <bookId> <volumeId> --page 2 --size 30
```

### 新增卷

```bash
fanqie-cli add-volume <bookId> "卷名称"
```

### 修改卷信息

```bash
fanqie-cli modify-volumes <bookId> '[{"volumeId":"...","volume_name":"..."}]'
```

### 删除卷

```bash
fanqie-cli delete-volume <bookId> <volumeId>
```

### 发布章节

```bash
# 立即发布
fanqie-cli publish-chapter <bookId> <volumeId> "卷名称" <chapterNo> "章节标题" <contentFile>

# 定时发布
fanqie-cli publish-chapter <bookId> <volumeId> "卷名称" <chapterNo> "章节标题" <contentFile> --scheduled-at <timestamp>

# 修改已有章节
fanqie-cli publish-chapter <bookId> <volumeId> "卷名称" <chapterNo> "章节标题" <contentFile> --item-id <itemId>
```

### 导出 HTML

```bash
fanqie-cli export-html <inputFile> <outputFile>
```

## 开发

```bash
git clone git@github.com:running-grass/fanqie-author-tool.git
cd fanqie-author-tool
npm install
npm run dev
```

## 许可证

MIT