# alander110-hexo-blog

这是一个基于 Hexo 框架搭建的静态博客网站。

## 基本操作命令

### 安装依赖
```bash
npm install
```

### 新建文章
```bash
hexo new "文章标题"
```

### 新建页面
```bash
hexo new page "页面名称"
```

### 删除文章
```bash
# 手动删除 source/_posts/ 目录下的文章文件
rm source/_posts/文章文件名.md

# 删除后清理并重新生成
hexo clean && hexo generate

# 如果需要部署到远程仓库
hexo deploy

# 或者一次性完成清理、生成和部署
hexo clean && hexo generate && hexo deploy
```

### 本地预览
```bash
# 使用默认端口4000启动本地服务器
hexo server

# 或者使用简写
hexo s

# 指定端口
hexo s -p 3000
```

### 生成静态文件
```bash
# 生成静态文件到public目录
hexo generate

# 或者使用简写
hexo g

# 生成前清理缓存
hexo clean && hexo generate
```

### 部署到远程仓库
```bash
# 部署到配置的远程仓库
hexo deploy

# 或者使用简写
hexo d

# 生成并部署
hexo generate && hexo deploy

# 或者使用简写
hexo d -g
```

### 清理缓存
```bash
# 清理缓存文件(db.json)和生成的静态文件(public/)
hexo clean
```

### 使用npm脚本
```bash
# 等同于 hexo generate
npm run build

# 等同于 hexo clean
npm run clean

# 等同于 hexo deploy
npm run deploy

# 等同于 hexo server
npm run server
```