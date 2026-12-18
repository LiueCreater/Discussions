# Discussions

`LiueCreater.github.io` 的公开留言与评论后台，使用 GitHub Discussions + giscus。

> 说明：GitHub Discussions 的线程保存在仓库的 Discussions 标签页中，并不会写入 main 分支的文件树。下面的目录与说明文件用于固定「来源路径」约定，便于以后多个站点、多个来源共用本仓库。

## 来源命名约定

每条讨论的标题 / giscus `data-term` 统一使用源码路径格式：

- `<source>/messages`：某个来源的留言板（一条 Discussion 承载全部留言）
- `<source>/comments/<page-key>`：某个来源下具体页面的评论

当前已接入的网站来源为 `LiueCreater.github.io`：

- `LiueCreater.github.io/messages`：网站留言板 WebBoard（`webboard.html` 及首页最近留言预览）
- `LiueCreater.github.io/comments/books`：小说书架页评论
- `LiueCreater.github.io/comments/repositories`：全部仓库页评论
- `LiueCreater.github.io/comments/minigames`：小游戏与工具页评论
- `LiueCreater.github.io/comments/repo/<repo-name>`：具体仓库详情页评论，例如 `LiueCreater.github.io/comments/repo/AnTools-Harness`

## 目录说明

- [`LiueCreater.github.io/messages/README.md`](LiueCreater.github.io/messages/README.md)
- [`LiueCreater.github.io/comments/README.md`](LiueCreater.github.io/comments/README.md)

## 启用 giscus

请仓库管理员完成：

1. 进入仓库 **Settings → Features**，开启 **Discussions**。
2. 在 Discussions 中创建 `WebBoard` 与 `Comments` 分类（可选；不创建时站点会回退到 `General` 分类）。
3. 打开 <https://github.com/apps/giscus/installations/new>，将 **giscus** 安装到本仓库。
4. 网站仓库的 `Sync WebBoard` 工作流会自动读取分类 ID 与最近留言；也可以在 Actions 中手动运行一次。

安装后，网站访客可以匿名浏览讨论，使用 GitHub 账号登录后即可留言、回复或点赞。
