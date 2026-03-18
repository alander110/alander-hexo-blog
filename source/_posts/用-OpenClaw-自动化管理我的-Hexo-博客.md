---
title: 用 OpenClaw 自动化管理我的 Hexo 博客
tags:
  - OpenClaw
  - Hexo
  - 自动化
categories: 教程
date: 2026-03-18 09:43:08
description: 记录一下最近用 OpenClaw 自动化管理博客的一些实践，顺便吐槽踩过的坑
---

## 为什么想搞自动化

之前写博客有个挺烦的事：想到一个点子，得打开电脑、切换到博客目录、敲命令新建文章、然后才能开始写。有时候灵感就在那几分钟，等折腾完环境，想法也凉了一半。

再加上部署也得手动执行 `hexo clean && hexo g && hexo d`，每次发文章都得等半天。

后来试了下 OpenClaw，发现这玩意儿能直接帮我管博客，写文章、部署都能自动化，还能通过微信/Telegram 直接发消息给它让它干活。

## OpenClaw 是个啥

简单说，OpenClaw 是个能跑在你自己机器上的 AI 助手框架。它不是那种云端的聊天机器人，而是真正能访问你的文件系统、执行命令、帮你干活的"本地助手"。

我把它装在一台 Ubuntu 服务器上，配置好之后，它就能：

- 访问我的 Hexo 博客源码目录
- 执行 `hexo new` 创建新文章
- 执行 `hexo generate && hexo deploy` 构建并部署
- 甚至能帮我检查 Git 状态、处理冲突

最关键的是，它能通过微信机器人（我用的 LightClawBot）接收消息，相当于我随时随地发条消息就能让它在服务器上帮我操作博客。

## 配置过程（踩坑记录）

### 1. 克隆博客仓库

一开始我用 HTTPS 克隆 GitHub 上的博客部署仓库（就是那个 `gh-pages` 分支），结果每次都报 TLS 连接错误：

```
fatal: unable to access 'https://github.com/alander110/alander110-hexo.git/': 
GnuTLS recv error (-110): The TLS connection was non-properly terminated.
```

试了好几次都一样，后来改成 SSH 就解决了。但 SSH 又遇到主机密钥验证失败：

```
Host key verification failed.
```

解决方法是先运行一次：

```bash
ssh-keyscan -H github.com >> ~/.ssh/known_hosts
```

Gitee 的源码仓库也是类似，不过 Gitee 还需要把 SSH 公钥添加到账户设置里。公钥长这样：

```bash
cat ~/.ssh/id_ed25519.pub
```

复制到 Gitee 的 SSH 密钥设置页面就行。

### 2. 安装 Hexo 依赖

仓库克隆下来后，得安装 npm 依赖：

```bash
cd alander-hexo-blog
npm install
```

这一步会报一堆 deprecated 警告，还有 26 个安全漏洞...不过 Hexo 老项目都这样，能跑就行（bushi

### 3. 配置 OpenClaw 权限

OpenClaw 需要能访问博客目录，默认的工作空间是 `/root/.openclaw/workspace`，我把两个仓库都克隆到这里：

```
/root/.openclaw/workspace/
├── alander-hexo-blog/      # Gitee 源码仓库
└── alander110-hexo/        # GitHub 部署仓库
```

这样 OpenClaw 就能直接操作这两个目录了。

## 实际使用场景

### 场景一：快速新建文章

现在我想写文章，直接在微信上跟 LightClawBot 说：

> 帮我新建一篇博客，标题是"XXX"

它就会执行：

```bash
npx hexo new "XXX"
```

然后告诉我文章文件创建在哪个位置，我就可以直接开始写了。

### 场景二：自动部署

写完文章后，说一句：

> 部署博客

它会执行：

```bash
cd /root/.openclaw/workspace/alander-hexo-blog
hexo clean && hexo generate && hexo deploy
```

然后告诉我部署成功还是失败，如果有错误也会把日志贴出来。

### 场景三：检查博客状态

有时候忘了某篇文章发没发，可以问：

> 博客最近有什么改动

它会执行 `git status` 和 `git log`，把最近的提交记录发给我。

## 一些注意事项

1. **SSH 密钥要配置好**：不然 Git 操作会一直失败
2. **npm 依赖要提前装好**：第一次运行前记得 `npm install`
3. **部署权限**：GitHub 的 deploy key 或者个人令牌要配置好，不然 `hexo deploy` 会失败
4. **定期备份**：自动化归自动化，源码还是要定期备份到多个地方

## 后续想搞的东西

- 定时任务：每天早上自动检查有没有草稿需要发布
- 自动备份：每周自动把博客源码备份到另一个仓库
- 数据统计：定期生成博客访问统计报告
- 图片上传：自动把本地图片上传到 COS，然后替换文章里的链接

---

总的来说，用 OpenClaw 管理博客确实省了不少事。虽然配置过程踩了一些坑，但搞定之后基本就是"动口不动手"了。

对于我这种懒得折腾但又想保持博客更新的人来说，还挺香的。
