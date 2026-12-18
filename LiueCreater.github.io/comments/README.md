# LiueCreater.github.io / comments

网站内容页的评论来源使用统一前缀：

```text
LiueCreater.github.io/comments/<page-key>
```

当前页面 key：

| page-key | 页面 | 来源 term |
| --- | --- | --- |
| `books` | 小说书架 | `LiueCreater.github.io/comments/books` |
| `repositories` | 全部仓库 | `LiueCreater.github.io/comments/repositories` |
| `minigames` | 小游戏与工具 | `LiueCreater.github.io/comments/minigames` |
| `repo/<repo-name>` | 仓库详情 | `LiueCreater.github.io/comments/repo/<repo-name>` |

- 每个页面 key 对应一条独立的 Discussion，避免不同页面的评论混在一起。
- 新增页面评论时，在页面中放入 `<div class="comments-card" data-comments data-comment-key="page-key"></div>`，并引入网站的 `assets/css/comments.css` 与 `assets/js/comments.js`。
- 以后其他来源的评论使用 `<source>/comments/<page-key>`，保持与留言板 `messages` 的区分。
