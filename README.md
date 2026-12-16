# branchbase-feed

Branchbase 的更新清单（feed）：App 定时拉取的一份静态 JSON —— 各包名的最新版本、维护公告、重大事件。

- 取用地址：`https://sunsetrne.github.io/branchbase-feed/feed.json`
- 规格正文：App 仓库 `docs/specs/update-feed-design.md` §3

## 谁写哪一块

| 键 | 谁写 | 说明 |
|---|---|---|
| `builds` / `releases` | App 仓库的发版流水线（自动） | **不要手改**，下一次发布会覆盖 |
| `announcements` / `events` | 人 | 直接编辑 `feed.json`（网页编辑器或 git） |
| `builds.<包名>.tracks.<轨道>.minSupported` | 人 | 流水线更新该轨道时会保留这个值 |

## 发一条公告

在 `announcements` 里加一项（时间用 ISO-8601，带时区）：

```json
{
  "id": "maint-20261216",
  "level": "maintenance",
  "block": false,
  "title": { "zh": "今晚维护", "en": "Maintenance tonight" },
  "body": { "zh": "22:00–02:00 部分功能不可用。", "en": "Some features will be unavailable 22:00–02:00." },
  "from": "2026-12-16T22:00:00+08:00",
  "until": "2026-12-17T02:00:00+08:00",
  "packages": ["com.branchbase", "com.branchbase.beta"]
}
```

- `id` 必须唯一：App 按它记「不再显示」。
- `block: true` = 不可关闭（服务不可用这类必须让用户看到的）；否则用户可以「不再显示」。
- `packages` 省略 = 全部包名。

## 发一条重大事件

在 `events` 里加一项。`at` 到点后 App 才会推通知；`until` 之后不再补推（省略 = 一直可推）。

```json
{
  "id": "event-20261220",
  "level": "critical",
  "title": { "zh": "……", "en": "…" },
  "body": { "zh": "……", "en": "…" },
  "at": "2026-12-20T10:00:00+08:00",
  "until": "2026-12-27T10:00:00+08:00",
  "url": "https://…"
}
```

- `level: "critical"` = 紧急事件：后台通知走 HIGH 渠道，横幅弹出。省略或写别的值 = 普通事件，普通通知。
- 用户在 App 里点「检查重大事件」时，只要事件还在 `at` / `until` 的时间窗内就会再弹一次，与是否推过无关。

## 字段速查

| 字段 | 语义 |
|---|---|
| `builds.<包名>.channel` | `stable` / `beta` / `dev` / `test` / `perf`，只作展示 |
| `builds.<包名>.tracks.<轨道>` | `stable` = 正式发布里的那个 APK；`prerelease` = Beta 预发布里的那个 |
| `minSupported` | 低于它的本包构建必须更新；0 = 不强制 |
| `release` | 这条轨道出自哪场发布（`releases` 的键） |
| `url` / `size` / `sha256` | 更新包的下载地址、字节数、小写 hex 摘要 |
| `releases.<tag>.notes.zh` / `.en` | 发布页的中英文正文 |
| `events[].level` | `critical` = 紧急事件（通知横幅弹出）；省略 = 普通事件 |
| `{zh, en}` | App 按界面语言取，缺一个回落到另一个 |
