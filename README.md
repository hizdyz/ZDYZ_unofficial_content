# ZDYZ 内容仓

曾都一中非官方学生站（<https://hizdyz.github.io/>）的**内容数据**。

- 这里只放通知、失物、资料、课表、假期这类内容，**没有网页、样式、脚本逻辑**
- 主站仓库：<https://github.com/hizdyz/hizdyz.github.io>
- 主站会定时把本仓内容同步过去；**只改本仓**，不要直接去主站改这些内容
- 给 AI 的入口说明：[AGENTS.md](AGENTS.md)
- 校验脚本：`node scripts/validate-data.mjs`

---

## 目录

```text
data/
  notices.json        通知 news / 小道消息 rumors / 杂谈 essays
  lost.json           失物招领
  materials.json      资料
  schedule.json       班级课表
  site-holiday.json   全校假期（只同步到主站 site.json 的 holiday 字段）
assets/lost/          失物图片
scripts/validate-data.mjs   只读校验工具，不要改
.github/workflows/    CI，不要改
```

`site-holiday.json` 的 `holiday` 会整体替换主站 `site.json` 的 `holiday`；主站里的**年级单独放假**不在这里改，仍由主站维护。

所有数据文件都是「一个对象，里面装数组」。改动时**只增删自己那条**，不要改整体结构、字段名或缩进（2 空格，中文不转义）。

---

## 字段速查

### 1. `notices.json` → `news`（通知）

```json
{
  "id": "n14",
  "tag": "教务",
  "title": "期中考试成绩查询开放",
  "source": "教务处",
  "date": "12-19",
  "grade": "高三",
  "level": 1,
  "until": "2026-12-31",
  "summary": "成绩已上传，可在班主任处查询。\n对成绩有疑问的，本周内找任课老师核对。"
}
```

| 字段 | 必填 | 规则 |
|---|---|---|
| `id` | ✅ | 本文件内唯一，用 `n` 开头，如 `n14`（示例编号，实际接着现有最大号） |
| `tag` | ✅ | 只能用词表：校方 / 教务 / 德育 / 校园 / 校庆 / 站点 / 放假 / 返校 / 调课 / 考试 / 截止 / 活动 / 上线 |
| `title` | ✅ | 写清「什么事 + 什么时候」，别用《关于……的通知》这种空壳 |
| `source` | ✅ | 学校 / 教务处 / 年级组 / 墙墙 / 本站… |
| `date` | ✅ | `MM-DD` |
| `time` | ❌ | `HH:MM`。同一天里需要区分先后时用 |
| `grade` | ❌ | 不写 = 全校；可写 `高三`、`高一高二`、`高一`、`高二` |
| `level` | ❌ | 0 本站 / 1 官方 / 2 老师 / 3 投稿；不写按 `source` 推断 |
| `updated` | ❌ | 有 `changes` 时必须写；也用于显示「更新 12-19」 |
| `until` | ❌ | `YYYY-MM-DD`，到期后自动标「已过期」、沉底、不进首页 |
| `status` | ❌ | `active`（默认）或 `revoked`；作废不删除 |
| `changes` | ❌ | 每次改时间/安排追一条 `{ "date": "12-19", "text": "返校时间从 12:00 改为 12:30" }` |
| `summary` | ✅ | 保留原文结构，用 `\n` 换行 |
| `link` | ❌ | 原文链接，展开后显示「查看原文」 |

### 2. `notices.json` → `rumors`（小道消息）

```json
{ "src": "校园墙", "date": "12-05", "text": "网传下周会有调整，尚未证实。" }
```

`src`、`date`（`MM-DD`）、`text` 都要写。页面会自动标「未经证实」。**说不清来源的消息放这里，不要进 `news`。**

### 3. `notices.json` → `essays`（杂谈）

```json
{ "id": "e3", "tag": "杂谈", "title": "晚自习之后的那条路", "note": "随手写的",
  "body": "第一段\n\n第二段" }
```

| 字段 | 规则 |
|---|---|
| `id` | 必填，`e` 开头；有 `body` 时用来生成独立页 `/pages/essay.html?id=…` |
| `tag` | 选填，默认「杂谈」 |
| `title` | 必填，一句话 |
| `note` | 选填，副标题、署名或来源 |
| `body` | 选填，正文，用 `\n` 分段 |
| `url` | 选填，已有独立页面时直接跳转（如诗歌页），优先于 `body` |

### 4. `lost.json`

```json
{
  "note": "定期同步校园墙（墙墙）· 也接受邮件投稿",
  "items": [
    { "kind": "寻找", "title": "白色围脖", "place": "后山 · 挂在树上",
      "date": "12-19", "contact": "捡到请联系墙墙", "status": "进行中",
      "imgs": ["assets/lost/1219-scarf-1.jpg"],
      "note": "原主已回武汉，回校再取" }
  ]
}
```

| 字段 | 规则 |
|---|---|
| `kind` | 只能是 `寻找` / `拾到` |
| `title` | 必填 |
| `place` | 发现/丢失地点，写清位置；不确定就写「位置未说明」 |
| `date` | `MM-DD`；默认只显示 7 天内，更早的自动收进「查看历史记录」，不用手动删 |
| `contact` | 写可执行的（「送到高二(8)班」「找墙墙转达」），**不写手机号/QQ/微信号** |
| `status` | `进行中` / `已找回` / `待认领` / `已上交` |
| `imgs` | 数组，可多张；图片放 `assets/lost/`，不点开不加载 |
| `note` | 进展补充，页面显示为橙色小字 |

### 5. `materials.json`

```json
{ "title": "高三化学实验题专项", "subject": "化学", "grade": "高三",
  "type": "讲义", "size": "PDF · 5.2MB", "date": "12-19", "url": "https://…" }
```

`title`、`subject`、`grade`、`type`、`size`、`date`、`url` 都必填。没有链接就写 `"url": "#"`，页面显示为待补。`date` 用 `MM-DD`。

### 6. `schedule.json`

```json
{
  "days": ["周一", "周二", "周三", "周四", "周五"],
  "periods": ["第1节", "第2节"],
  "classes": [
    { "id": "g2-8", "grade": "高二", "name": "高二(8)班",
      "rows": [
        ["语文", "数学", "英语", "物理", "化学"],
        ["数学", "英语", "物理|生物", "化学", "语文"]
      ] }
  ]
}
```

- `rows` 每行长度必须等于 `days` 长度；行数不能超过 `periods` 长度
- 走班写 `"物理|化学"`，页面渲染成两个色块
- 没录的班写 `rows: []`，显示「暂未得到信息」，**不要填假课表**

### 7. `site-holiday.json`

```json
{
  "holiday": {
    "name": "月休",
    "start": "2027-01-01T00:00:00+08:00",
    "return": "2027-01-03T12:30:00+08:00",
    "termStart": "2026-09-01T08:00:00+08:00",
    "confidence": "official",
    "source": "学校通知",
    "updated": "12-28"
  }
}
```

| 字段 | 规则 |
|---|---|
| `start` / `return` / `termStart` | `YYYY-MM-DDTHH:MM:SS+08:00`（没写具体时刻可写纯日期 `YYYY-MM-DD`，按东八区 0 点算）；**没确认就留空**，不要猜 |
| `confidence` | `official` 正式 / `verbal` 口头 / `guess` 传闻 |
| `source` | 消息来源，如「学校通知」「班主任」；`verbal` 必填 |
| `updated` | 最后确认日期 `MM-DD` |
| `name` | 如「月休」「寒假」 |

`guess` 不要写具体 `start`，界面不会用它倒计时。没有确切消息就留空 `start`，页面显示「未得到放假通知」。

---

## 常见录入任务

### 加一条通知

在 `data/notices.json` 的 `news` 数组**开头**插入一条，`id` 往上递增：

```json
{
  "id": "n14",
  "tag": "教务",
  "title": "期中考试成绩查询开放",
  "source": "教务处",
  "date": "12-19",
  "summary": "成绩已上传，可在班主任处查询。\n对成绩有疑问的，本周内找任课老师核对。"
}
```

### 通知改了时间（必须留痕）

不要悄悄改原字段。加 `updated` 和 `changes`，其余字段按新安排改：

```json
{
  "updated": "12-20",
  "changes": [
    { "date": "12-19", "text": "返校时间从 12:00 改为 12:30" },
    { "date": "12-20", "text": "返校时间再改为 13:00" }
  ]
}
```

有 `changes` 就必须写 `updated`。

### 作废一条通知

把 `status` 改成 `"revoked"`。条目保留、加删除线、沉底，**不要删**。

### 让通知过期

加 `"until": "2026-12-25"`。过了这天自动打灰标、降透明度、不进首页，同样不用删。

### 加失物

1. 图片压到 200KB 内、宽度 1000px 足够，放到 `assets/lost/`，命名如 `1219-cup.jpg`
2. 在 `data/lost.json` 的 `items` 里加：

```json
{ "kind": "寻找", "title": "黑色保温杯", "place": "图书馆三楼",
  "date": "12-19", "contact": "送到高二(7)班", "status": "进行中",
  "imgs": ["assets/lost/1219-cup.jpg"] }
```

露脸照片一律打码或只截物品。校验脚本会检查 `imgs` 指的图是否真的存在。

### 加资料

```json
{ "title": "高三化学实验题专项", "subject": "化学", "grade": "高三",
  "type": "讲义", "size": "PDF · 5.2MB", "date": "12-19", "url": "https://…" }
```

### 改放假倒计时 / 假期

改 `data/site-holiday.json` 的 `holiday.start` / `return`，同时更新 `updated`；时间一变，按「通知改了时间」的办法在对应通知里追加 `changes`。假期结束、学生返校后，把 `start` 留空即可回到「未得到放假通知」。

### 加一个班的课表

```json
{ "id": "g2-8", "grade": "高二", "name": "高二(8)班",
  "rows": [
    ["语文", "数学", "英语", "物理", "化学"],
    ["数学", "英语", "物理|生物", "化学", "语文"]
  ] }
```

---

## 录入规范（硬规则）

- 只录能确认的；说不清的进 `rumors`，不进 `news`
- **不臆造**：用户没给的信息不要补，日期、班级、地点、原因、去向都不能猜
- **不写个人信息**：手机号、QQ、微信号、身份证号、露脸照片一律不要；联系方式只写班级或「送到某处」
- 日期统一 `MM-DD`；`until` 用 `YYYY-MM-DD`；全站按东八区算
- 图片 ≤200KB，露脸打码；失物图片放 `assets/lost/`
- 不收录：对老师的点名评价、任何需要账号密码的内容
- 提到老师只写职务/年级组，不写姓名
- 不写「据说」「听说」；不评价学校管理
- 标题不用感叹号、「紧急」「速看」
- 同一件事只留一条，后续进展改原条 + 追 `changes`，不新开；不同的事（两次月考）才新建
- 失物按日期倒序，**拾到排在寻找前面**
- 没录的班级写 `rows: []`，不填假课表

---

## 校验与提交

改完必须跑：

```bash
node scripts/validate-data.mjs
```

不通过不要提交。校验会检查：日期格式、标签词表、id 重复、必填字段、手机号/身份证号、失物图片是否存在、假期字段格式。

提交：

```bash
git pull --rebase origin main
node scripts/validate-data.mjs
git add -A
git commit -m "content: <一句话说明>"
git push origin main
```

- 推送前看一遍 `git diff --cached`：确认没删掉别人的条目、没回退别人改过的字段
- 只改自己要动的那一条，别整份文件重新生成
- 推送被拒绝就 `git pull --rebase` 后重试，**不要强推**
- 先拉远端再改：曾有直接复制本地旧版覆盖别人条目的教训
