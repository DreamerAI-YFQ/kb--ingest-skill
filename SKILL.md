---
name: kb-ingest
description: "知识库统一抓取入口。用户说「抓 xxx」「导出 xxx」「存到 Obsidian」「同步 xxx」时自动路由到正确的工具，统一 frontmatter 输出到 Formatted 目录。覆盖：Cubox、Get笔记、飞书妙记、微信公众号、小鹅通圈子、bilibili、douban、zhihu、weread、xiaohongshu、youtube 等 20+ 来源。"
version: 1.0.0
---

# kb-ingest — 知识库统一抓取

用户给一个链接或说出来源名称，自动路由到正确的抓取工具，统一输出到 Obsidian Formatted 目录。

## 核心原则

1. **用户只说"抓 xxx"，不用记用哪个工具**
2. **所有来源统一 frontmatter 格式**（方便 RAG 检索）
3. **新来源加一个 case 就行**，不动其他逻辑
4. **kb_id 全局递增**，跨来源不重复
5. **默认解释：只要用户说“抓 / 导出 / 同步 / 存到 Obsidian”某来源，除非该来源在 skill 里明确声明例外，否则默认目标就是 Obsidian `Formatted/`**。不要再反问“要不要落到 Formatted”或停在概述层。

## 默认执行约定

- 用户问“能不能抓 / 能不能导出 / 试一下抓 1 条”这类句子时，按“直接执行”理解，不先做一段解释性概述。
- 若来源属于统一 pipeline（Cubox / Get笔记 / 飞书妙记等），默认就要落到 `Formatted/`；只有微信公众号（用户自定目录）和小鹅通（独立 pipeline）等显式例外，才按例外处理。
- 如果执行受阻，应先回复已确认的根因和切换方案；不要在同一条路上反复空转重试。

## 来源路由表

| 来源 | 识别方式 | 抓取工具 | Skill |
|------|---------|---------|-------|
| Cubox | 用户说"cubox"或提供 cubox.pro 链接 | cubox-cli | cubox-cli |
| Get笔记 | 用户说"get笔记"或提供 biji.com 链接 | Get笔记 API | Get笔记 |
| 飞书妙记 | 用户说"妙记"或提供飞书 minutes 链接 | lark-cli vc +notes | lark-minutes |
| 微信公众号 | 用户说"公众号"或提供 mp.weixin.qq.com 链接 | wechat-exporter API | wechat-exporter |
| 小鹅通圈子 | 用户说"小鹅通/鹅圈子"或提供 quanzi.xiaoe-tech.com 链接 | xiaoetong-scraper | xiaoetong-scraper |
| bilibili | 用户说"B站"或提供 bilibili.com 链接 | autocli bilibili | — |
| 豆瓣 | 用户说"豆瓣"或提供 douban.com 链接 | autocli douban | — |
| 知乎 | 用户说"知乎"或提供 zhihu.com 链接 | autocli zhihu | — |
| 微信读书 | 用户说"微信读书"或提供 weread.qq.com 链接 | autocli weread | — |
| 小红书 | 用户说"小红书"或提供 xiaohongshu.com 链接 | autocli xiaohongshu | — |
| YouTube | 用户说"youtube"或提供 youtube.com 链接 | autocli youtube | — |
| 其他网站 | 给了链接但不在上表 | autocli explore → generate | browser-use 兜底 |

## 路由判断流程

```
用户输入 → 提取 URL 或关键词
  ├─ URL 匹配已知域名？→ 用对应工具
  ├─ 关键词匹配来源名？→ 用对应工具
  └─ 都不匹配？→ 问用户："这是什么来源？"或尝试 autocli explore
```

## 统一 Frontmatter 格式

```yaml
---
kb_id: "kb_YYYYMMDD_NNNNNN"    # 全局递增
title: "标题"
source_type: "cubox"            # 来源标识
source_id: "原始ID"              # 源系统中的 ID
source_url: "https://..."       # 原文链接
created_at: "ISO8601"           # 原文创建时间
updated_at: "ISO8601"           # 原文更新时间
ingested_at: "ISO8601"          # 抓取时间（now）
tags: [tag1, tag2]
status: "raw"                   # raw → processed → archived
wiki_status: "pending"          # pending → linked → orphaned
version: 1
content_hash: "sha256:前16位"
formatted_path: "Formatted/kb_xxx_标题.md"
wiki_path: ""
language: "zh-CN"               # zh-CN | en
---
```

### source_type 枚举值

```
cubox | getnote | lark_minutes | wechat | xiaoetong
bilibili | douban | zhihu | weread | xiaohongshu
youtube | medium | substack | reddit | hackernews
web | pdf | video | audio
```

## kb_id 计数器

- 格式：`kb_YYYYMMDD_NNNNNN`
- 计数器文件：`~/cubox_counter.txt`（纯数字）
- 流程：读取 → 使用 → 写回 +1
- 获取当前值：`ls /mnt/c/Users/60920/Documents/Obsidian Vault/Formatted/ | sort | tail -1` 从文件名提取序号

## 文件命名

`{kb_id}_{sanitized_title}.md`
- 标题截断 60 字符
- 替换 `<>:"/\|?*` 为 `_`
- formatted_path 字段同步更新

## 输出路径

- 主目录：`/mnt/c/Users/60920/Documents/Obsidian Vault/Formatted/`
- 小鹅通例外：`/mnt/c/Users/60920/Documents/Obsidian Vault/Cubox/Staging/`（走自己的 pipeline）
- 微信公众号例外：用户指定目录

## 已测试来源（2026-05-08）

回答 schema 问题时先分清两层：
- **如果用户问“落到 Obsidian / Formatted 的 schema”**：先给统一 Formatted frontmatter 字段，再补充来源映射与例外。
- **如果用户问“某个 skill / API 拿到的笔记 schema 有哪些字段”**：先回答该来源原始对象字段，再补一句“如果导出到 Obsidian，会映射到统一 Formatted schema”。不要把 API 原始 schema 和 Formatted schema 混成一个答案。

| 来源 | 状态 | 备注 |
|------|------|------|
| 微信公众号 | ✓ | 用 requests 直调，不过 terminal |
| Cubox | ✓ | 50 篇全量导出，需设 PATH |
| 飞书妙记 | ✓ | 6 篇，需 cd /tmp 再调 vc +notes |
| Get笔记 | ✓ | 用 audio.original 取逐字稿 |
| 小鹅通圈子 | ✓ | 两个圈子均测试通过 |

## 各来源抓取流程

### 1. Cubox

```bash
export PATH="$HOME/.npm-global/bin:$PATH"
export CUBOX_SERVER=cubox.pro
export CUBOX_TOKEN=<token>
cubox-cli card list --folder <FOLDER_ID> --limit 500 -o json
cubox-cli card detail --id <CARD_ID> -o json
```
- content 为空时 fallback 到 description
- 批量加 sleep 0.3 防限流

### 2. Get笔记

```bash
curl -s -H "Authorization: Bearer <API_KEY>" \
  "https://openapi.biji.com/open/api/v1/resource/note/list?page=1&page_size=50"
curl -s -H "Authorization: Bearer <API_KEY>" \
  "https://openapi.biji.com/open/api/v1/resource/note/detail?id=<note_id>"
```
- 用 `data.note.audio.original`（逐字稿），不是 `content`（AI 总结）

### 3. 飞书妙记

```bash
lark-cli minutes +search --query "<关键词>"
lark-cli vc +notes --minute-tokens <token>
```
- 逐字稿用 `vc +notes`，不是 `minutes +download`
- 长视频可能需等待转写完成

### 4. 微信公众号

```python
import requests
resp = requests.get(
    "https://down.mptext.top/api/public/v1/download",
    params={"url": article_url, "format": "markdown"},
    headers={"X-Auth-Key": API_KEY}
)
content = resp.text  # 纯文本，不是 JSON
```
- 中文关键词必须 URL 编码
- download 接口返回纯文本，不是 JSON
- 清理 CSS/封面/作者行/小说阅读器 UI
- **不要用 terminal + curl**：大 JSON 会被 terminal 输出截断（50KB cap），改用 Python requests 直接调

### 5. 小鹅通圈子

```bash
cd ~/xiaoetong-scraper/scripts
python3 scraper.py --config "/mnt/c/Users/60920/Documents/Obsidian Vault/xiaoetong.yaml"
```
- 走独立 pipeline，不走统一 frontmatter
- 增量模式，自动跳过已抓帖子
- 极重要：默认按“需要可见浏览器扫码登录”处理。只要是首次抓取、用户明确说“测一下”、登录态未刚刚验证过，或用户预期应该弹浏览器，就必须保持 `login.headless: false`，不要擅自加 `--headless`

### 6. autocli 适配器（bilibili/douban/zhihu 等）

```bash
autocli <source> <command> --format json
```
- 先 `autocli <source> --help` 查看可用命令
- 输出可能是 JSON 或纯文本，需适配
- 部分适配器需要登录：`autocli auth <source>`

### 7. 未知来源（browser-use 兜底）

用 Playwright 直接抓取页面内容，提取正文。
复杂交互场景加载 browser-use skill。

## 新来源接入流程

1. 在路由表中添加条目
2. 定义 source_type 枚举值
3. 写抓取流程（几行命令）
4. 定义内容清洗规则（如有特殊格式）
5. 测试 → 完成

## Pitfalls

0. **执行风格**：用户要求直接高效。遇到报错时不要原地反复换花样重试同一个工具，应第一时间识别根本原因并切换方案。问"能不能做"时直接去做，不要先概述。

1. **kb_id 重复**：导出前先检查已有文件
2. **Get笔记字段错误**：用 `audio.original`，不是 `content`
3. **飞书妙记命令错误**：逐字稿用 `vc +notes`，不是 `minutes +download`
4. **微信公众号日期**：从 `update_time` 时间戳转换，不要手动填
5. **中文文件名**：直接写 WSL 路径，不要走 REST API
6. **cubox-cli PATH**：必须显式设置 `~/.npm-global/bin`
7. **autocli 未登录**：部分适配器需先 `autocli auth <source>`
8. **语言检测**：中文字符 > 30 个 → zh-CN，否则 → en
9. **terminal 输出截断**：terminal 工具有 50KB stdout cap。大 JSON 返回（如公众号文章列表、Cubox 卡片列表）会被截断导致 json.loads 报错。**解法：直接用 Python requests 调 API，不过 terminal。**
10. **lark-cli 写文件路径**：vc +notes 会把逐字稿写到 cwd 下的 minutes/ 子目录。如果 cwd 是系统目录（如 /mnt/c/WINDOWS/system32/）会报 permission denied。**解法：先 cd /tmp 再调用。**
11. **execute_code 中获取环境变量**：terminal 里的 $VAR 不会自动传到 execute_code 的 Python 环境。**解法：先用 terminal echo $VAR 拿到值，再硬编码到 execute_code 里。**
