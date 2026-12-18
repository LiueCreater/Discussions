# LiueCreater.github.io / messages

网站留言板（WebBoard）的讨论来源固定为：

```text
LiueCreater.github.io/messages
```

- 对应站点页面：`webboard.html`
- 对应 giscus 配置：`data-mapping="specific"`，`data-term="LiueCreater.github.io/messages"`
- 对应创建时间：首次有人在留言板留言时由 giscus 自动创建 Discussion；之后的留言、回复、反应都附着在这一条 Discussion 下。
- 首页最近的留言预览来自网站仓库自动同步的 `assets/data/webboard.json`（`Sync WebBoard` 工作流每 5 分钟更新）。

以后其他来源的留言板请使用 `<source>/messages`，不要把不同来源的留言混在同一条 Discussion 中。
