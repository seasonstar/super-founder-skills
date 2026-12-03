---
name: content-publish-pipeline
description: 内容生产到分发全链路编排技能。从选题/写作→配图→排版→三平台分发（公众号/知识星球/CSDN），编排现有的 5 个子技能，自动完成端到端流程，仅在关键节点确认。
---

# 内容生产分发全链路 (Content Publish Pipeline)

把一篇量化文章从写作到三个平台分发的完整流程编排成一个全自动 pipeline。

## 何时使用

用户说以下任意一句时触发：
- "帮我写一篇文章并分发" / "写完发到公众号/星球/CSDN"
- "全链路发布" / "一键发布"
- "/content-publish-pipeline [主题]"
- 指定主题要求"写完发出去"

## 编排的 5 个子技能（按执行顺序）

| 阶段 | 技能 | 作用 |
|------|------|------|
| ① 写作 | `wechat-article-writer` | 按《以AI量化为生》等系列规范写 Markdown |
| ② 配图 | `smart-illustrator` | 生成封面 + 正文配图，插入文章 |
| ③ 公众号 | `wechat-formatter-publisher` | 转 HTML + 创建草稿，转述后台手动确认清单 |
| ④ CSDN | `csdn-article-publish` | 图片自动转 csdnimg + 保存草稿/直接发布，发后线上核验（**不依赖公众号链接，可与③并行**） |
| ⑤ 星球+README | `zsxq` | `zsxq-cli` 发源码包帖（`--files` 配图+zip 附件，为默认且唯一帖型），发后核验；并补 README 回链 + commit/push（**必须等用户提供真实文章链接**） |

**执行顺序门控（2026-11-20 用户明确）**：
- 公众号（③）与 CSDN（④）**可以同时发**——CSDN 直接用原稿发布，不需要公众号链接。
- 星球（⑤）**必须等用户提供真实文章链接**（用户在公众号后台点发布之后拿到的 `https://mp.weixin.qq.com/s/...`）才能发。草稿阶段的任何占位链接都不能发星球。
- README 回链与 commit/push 也放在⑤：拿到真实链接后，星球帖 + README 一起做。

**核心原则：每个子技能的细节由其自身 SKILL.md 决定，本技能只做编排和跨平台一致性保证。不要重新实现子技能的能力。**

> 旧版说明：星球阶段曾用 `zsxq-publish`（zsxq.js + ~/.xfg-zsxq/groups.json），2026-11-20 起本管线统一改用 `zsxq` 技能（zsxq-cli 通道，附件/核验/定时能力更全）。旧技能保留但不再被本管线调用。

---

## ⛔ 强制规则（违反即失败）

1. **发布前必须确认**：③④⑤ 任何一步真正发布前，都要用 AskUserQuestion 问用户「是否继续」，因为发布不可逆。
2. **顺序门控**：公众号与 CSDN 可并行；**星球帖与 README 回链必须等用户提供真实文章链接**（后台实际发布后）才执行，不要拿草稿/占位链接发星球。
3. **参数预检**：进入分发阶段前，必须先跑 [预检清单](#预检清单)，任一项不通过就停下报告，不要带着问题硬发。
4. **风格一致性**：同一篇文章三平台的标题、配图、核心内容必须一致，不要各写各的。
5. **CSDN 失败先重试**：`Failed: undefined`（带 Trace ID）多为偶发，先原样重跑一次；连续两次失败再按签名过期处理（重抓 saveArticle 请求头后立即重跑）。2026-11 实测旧配置通常可直接 save+publish。
6. **星球发帖规范**（2026-11-20 用户明确，违反即删帖重发）：链接在前 + 一两句简短介绍 + **必须带源码压缩包与一张配图**——源码包为本次文章配套实现的策略/指标文件；配图口径：指标类文章用真实图表效果截图，其他文章类型用文章封面。详见 [阶段⑤](#阶段-星球发帖readme回链)。
7. **发布后必须核验**：星球核验附件/图片/链接齐全；CSDN 线上抓正文确认无本地路径死图。核验不过不算完成。
8. **CSDN 星球合规边界**：临时上传稿必须移除整个知识星球二维码推广区，公众号原稿不变；会员文案必须写完整星球名「量策堂·AI算法指标策略」，不得只写“加入知识星球”，也不得自创新的私信/迁移流程。
9. **源码包最小交付**：只打包安装、使用、验证所需文件；`articles/`、创作过程 `research/`、文章 QA、依赖外部数据的渲染脚本、重复说明和秘密信息一律不进包。README 必须保留公众号真实文章链接。

### 交付边界：这些借口不成立

| 借口 | 正确处理 |
|---|---|
| “用户要完整成果，越全越好” | 完整指实现与验证齐全，不等于把文章、配图和研究过程全部塞进 ZIP。 |
| “research 只有几 KB，顺手带上” | 创作过程不属于会员交付物，与文件大小无关。 |
| “二维码比文字更直接” | CSDN 会判二维码图片违规；用完整星球名称的文字引导，不保留二维码。 |
| “换包只能再发一帖” | 优先 `topic +edit --files` 替换原帖附件，并同步附件说明，不制造重复帖。 |

---

## 完整工作流

### 阶段 0：预检清单（分发前必跑）

在开始写作之前或写作完成后、进入分发前，检查各平台就绪状态：

```bash
# 公众号：检查 config.py 有 APPID/APPSECRET（-q 不输出密钥）
grep -qE '^APP(ID|SECRET)\s*=' ~/.agents/skills/wechat-formatter-publisher/config.py && echo "公众号配置已就绪"

# 星球：zsxq-cli 认证有效性（能列出星球即通过）
zsxq-cli group +list

# CSDN：检查配置存在（签名问题留到阶段⑤，失败先重试再重抓）
ls ~/.agents/skills/csdn-article-publish/config/csdn_config.json
```

**判断规则：**
- 公众号缺配置 → 停下，让用户填 config.py
- zsxq-cli 认证失败 → 按 `zsxq` 技能的 `references/auth-errors.md` 处理（不要去改旧 groups.json）
- CSDN 配置缺失 → 停下让用户抓请求头；签名问题不阻塞写作

---

### 阶段 ①：写作

调用 `wechat-article-writer` 技能。关键输入：
- **系列**：以AI量化为生 / 量化指标解码 / 量化策略开发（决定序号和结构）
- **主题**：用户给定

**输出**：`articles/[系列名]：[序号].[标题].md`

**注意**：
- 文章保存到 `articles/` 目录，**不提交 git**
- 必须包含完整 footer（往期回顾用 README.md 真实链接）
- 头图位置先留占位符 `![Header Image](./images/xxx-header.jpg)`，阶段②会替换

---

### 阶段 ②：配图

调用 `smart-illustrator` 技能。流程：
1. 读取 `styles/style-trading-tutorial.md`（量化文章默认此风格）
2. 分析文章，确定配图位：封面 + 正文图（真实图表/配置截图优先于示意图）
3. **封面**用 Qwen（wechat 平台 2.35:1），默认只做一版**左图右文**，逐字核验中文标题；替换已有封面前保留旧图，不做多版候选堆叠
4. **正文图**优先用真实数据渲染/真实截图；概念图用 Excalidraw，不用 Mermaid
5. 图片输出到 `articles/images/`，文件名**不含空格**（CSDN 转存边界）
6. **直接 Edit 原 md 文件插入图片引用**，替换头图占位符；不要用 Obsidian `![[...]]` 嵌图语法

**风格默认**：trading-tutorial（量化金融色板：米白底 + 智能蓝 + 涨红跌绿）

---

### 阶段 ③：公众号草稿

调用 `wechat-formatter-publisher` 技能。

**3a. 排版转换**
```bash
python ~/.agents/skills/wechat-formatter-publisher/converter.py "articles/xxx.md" --theme claude
```
- 默认 Claude 风格 + Claude 橙 #D97757
- 代码块样式已优化：13px / 1.6 行距 / 左对齐 / `overflow-x: auto` 横向滚动（见 themes/claude.py）

**3b. 预览确认**：open 生成的 HTML，让用户看排版

**3c. 创建草稿**（确认后）
```bash
python ~/.agents/skills/wechat-formatter-publisher/publisher.py "articles/xxx.html" \
  --manifest "articles/xxx-manifest.json" --cover "articles/images/xxx-cover.png"
```
- 自动上传本地图片到素材库（含 Obsidian 嵌图，converter 会归一化）
- **常见错误 40164**：出口 IP 不在白名单 → 让用户去 mp.weixin.qq.com 加白名单后重跑

**3d. 转述手动确认清单（必须，逐条原样转述）**：原创（文字原创+快捷转载）、合集（按标题匹配，如「量化指标库」）、创作来源（个人观点）、平台推荐（开启）。

**3e. 等待真实链接**：草稿创建后**没有**正式的 `mp.weixin.qq.com/s/` 链接——用户在后台勾选清单并点发布后才产生。向用户说明：「后台发布后把文章链接发我，我接着发星球并补 README」。此阶段到此暂停，可先去做阶段④（CSDN 不依赖链接）。

---

### 阶段 ④：CSDN 发布（与公众号并行，不依赖文章链接）

调用 `csdn-article-publish` 技能。公众号草稿创建后即可进行，无需等后台发布。

**4a. 保存草稿（图片自动转 csdnimg）**

直接用原稿发布，**不保留 -CSDN版 副本文件**。上传前在 `articles/` 生成一份临时合规上传稿，发布后删除；公众号原稿不改动：

- **删除整个知识星球二维码推广区**（含推广文字与二维码）。CSDN 严禁携带知识星球二维码，不能只把二维码缩图或换成截图。
- 会员文案统一为：「<指标名>增强版指标为会员专享功能，加入「量策堂·AI算法指标策略」知识星球，即可获取完整源码和配置教程。」不得省略星球名称，不得自创 CSDN 私信、加群或迁移流程。
- 其他正文、标题和配图保持一致；临时稿只是本次上传的合规过滤，不形成第二套长期维护的文章版本。

```bash
node ~/.agents/skills/csdn-article-publish/scripts/csdn_article.js save \
  --config ~/.agents/skills/csdn-article-publish/config/csdn_config.json \
  --title "标题" --file "articles/.xxx-CSDN上传临时.md"
```
- 脚本自动把本地/外链图片转存到 CSDN 图床并替换链接，正文第一张图自动作首图封面
- **转存兜底已内置**：残留未转存引用或 Obsidian 嵌图会直接报错停止，不会把死图发出去；配图阶段已保证无空格文件名与标准 markdown 语法，原稿即合格输入
- 首次报 `Failed: undefined` → 原样重跑一次再排查

**4b. 发布（用户确认后）**
```bash
node ~/.agents/skills/csdn-article-publish/scripts/csdn_article.js publish \
  --config ~/.agents/skills/csdn-article-publish/config/csdn_config.json \
  --id <article_id> --title "标题" --file "articles/.xxx-CSDN上传临时.md" \
  --extra '{"tags":"量化交易,X,X,X,Python","description":"摘要≤256字","creation_statement":3}'
```
- tags 最多 5 个（文章尾部标签超过 5 个时择要）
- **修改已发布文章**：只能再次 `publish` 覆盖；`update` 会报「已发布文章无法保存草稿」
- 保存/发布间隔 ≥5-10 秒防限流

**4c. 线上核验（必做）**：WebFetch 抓 CSDN 会 521，curl 带浏览器 UA 也可能撞 WAF 安全验证页——撞墙时如实报告并请用户在自己浏览器（有登录态）复核。确认标题、正文、实际图片均为 csdnimg 链接，无本地路径、占位符、二维码或 `files.mdnice.com` 残留，并确认完整星球名称已出现。修改已发布文章后，WebFetch 可能读到缓存；需用带时间戳的 URL 或 curl 重新抓取，核验新文案确实上线。核验通过后删除临时上传稿。

---

### 阶段 ⑤：星球发帖 + README 回链（**门控：用户提供真实文章链接后执行**）

**前置条件**：用户发来真实的 `https://mp.weixin.qq.com/s/...` 链接（后台已发布）。此前禁止发星球、禁止改 README。

调用 `zsxq` 技能（zsxq-cli 通道）。先 `zsxq-cli group +list` 拿 group_id。

#### 标准帖型：源码包帖（2026-11-20 起默认且唯一）

**每篇星球帖都必须带：源码压缩包（本次文章配套实现的策略/指标文件）+ 一张配图。** 纯链接分享帖为违规形态，发现即删除重发。

**配图口径**：指标类文章用**真实图表效果截图**（如 structural-svm-live-chart.png），其他文章类型用**文章封面**；均不新生成卡片（2026-11-18/11-20 用户决定）。

**打包流程（最小交付，发文前完成）**：

1. 按 `deliverables/<系列序号>-<主题>-源码包-<日期>/` 组包，默认只含 `core/`（实现源码）、`integration/`（注册片段）、`tests/`（如提供）与 `README.md`。脚本只有在**独立可运行且会员确实需要**时才保留；依赖未打包研究数据、渲染环境或文章目录的脚本不得放入。
2. **禁止打入**：`articles/`（文章/HTML/manifest/封面与配图）、`research/`（话题预检、方案、创作过程）、文章 QA、重复的成果说明、`__pycache__`、`.env`、账号、Cookie、密钥、临时文件与本机绝对路径。星球展示用配图单独作为帖子附件，不重复塞进 ZIP。
3. README 顶部保留公众号真实文章链接，只写安装、注册、验证与计算边界；附件说明必须与实际包内容一致，删除渲染/QA 后不得继续宣称包含它们。
4. 用 Python `zipfile` 打包并核验，避免 macOS `zip` 造成 Windows 中文文件名乱码；排除缓存，检查文件清单、ZIP 完整性和最终大小。目录与 ZIP 双份保留。

```bash
python - <<'PY'
from pathlib import Path
import zipfile

root = Path("deliverables")
name = "<系列序号>-<主题>-源码包-<日期>"
with zipfile.ZipFile(root / f"{name}.zip", "w", zipfile.ZIP_DEFLATED) as z:
    for path in sorted((root / name).rglob("*")):
        if path.is_file() and "__pycache__" not in path.parts and path.suffix != ".pyc":
            z.write(path, path.relative_to(root))
with zipfile.ZipFile(root / f"{name}.zip") as z:
    assert z.testzip() is None
    print(f"{len(z.namelist())} files, {(root / f'{name}.zip').stat().st_size} bytes")
PY
```

```bash
zsxq-cli topic +create --group-id <group_id> \
  --files "<配图.png>,<源码包.zip>" \
  --text "<链接>

<一两句核心介绍，不超过2句话>。

附件为精简源码包：<实际包含内容一句话>，解压后按 README 安装即可使用。"
```

**替换旧附件时优先编辑原帖，不另发重复帖：**

```bash
zsxq-cli topic +edit --topic-id <topic_id> \
  --files "<配图.png>,<新源码包.zip>"
```

- `--files` 会整体替换附件，必须同时传入要保留的配图与新 ZIP；正文和公众号链接默认保留。
- 附件说明若与实际内容不符，同一次或随后用 `--text` 传入完整修正正文，不得留下“包含渲染/QA”等过时描述。
- 编辑后用 `topic +detail` 复核图片数、附件文件名和大小，以及正文链接与附件说明。

- 第一行直接贴公众号链接（zsxq 自动渲染成标题卡片）
- **禁止**：介绍在前链接在后、多段长文、手动重复标题、无附件、无配图
- 误发不合规帖的处置：zsxq-cli 无 delete 命令，用 `zsxq-cli api raw --method DELETE --path /v2/topics/<topic_id>` 删除（**先发合规帖核验通过后再删旧帖**）

#### 发帖后核验（必做）

```bash
zsxq-cli group +topics --group-id <group_id>   # 或 topic +detail
```
确认：链接在正文、**图片数≥1、源码包附件文件名与大小正确**（topic +detail 的 files/images 段）。

⚠️ **topic_id 陷阱**：发帖响应里的 `topic.topic_id` 与列表/详情接口的 topic_id 可能不一致（同帖相差个位数），核验一律以 `group +topics` / `topic +detail` 返回为准，不要拿发帖响应里的 ID 直接查 `/info`。

#### README 回链（星球发完后同一批次做）

1. 更新 README.md 该系列文章列表（标题+链接+要点）
2. commit + push 公开仓库（docs: 补充XX文章链接）

#### CSDN 签名问题 ⚠️

2026-11 实测：旧配置通常可直接 save+publish，签名并非每次都要重抓。
- 偶发 `Failed: undefined`（带 Trace ID）→ 先重试一次
- 连续失败或明确报 `HMAC signature does not match` → 让用户去 editor.csdn.net → F12 → Network → 保存任意草稿 → Copy as cURL 提取 `saveArticle` 请求头（Cookie + x-ca-key/nonce/signature 一整组）→ 更新配置后立即重跑
- 兜底：草稿保存成功后让用户在编辑器界面手动发布

---

## 全链路检查清单（全部完成后核对）

- [ ] 公众号草稿已创建，手动确认清单已逐条转述给用户
- [ ] CSDN 已发布（与公众号并行，临时合规上传稿已删除），线上核验无本地路径/死图、无二维码，完整星球名称已出现（撞 WAF 则请用户浏览器复核）
- [ ] 用户已提供真实文章链接，星球源码包帖已发（链接在前 + 配图 1 张 + zip 附件），`topic +detail` 核验附件/图片齐全；替换旧包时优先编辑原帖，附件说明与包内容一致
- [ ] README.md 文章列表已追加并 commit+push（与星球同一批次）
- [ ] articles/ 下文章文件齐全（原版 md/html/manifest，**不再创建 -CSDN版 副本**）+ images 配图齐全（无空格文件名）
- [ ] 源码包已归档至 deliverables/（目录 + zip 双份保留），只含安装/使用/验证必需文件；无 articles、research、创作过程、秘密信息和缓存，包内 README 保留公众号链接
- [ ] 预告的下一篇选题已记录（供下次使用）

---

## 常见问题速查

| 症状 | 根因 | 解决 |
|------|------|------|
| 公众号 40164 | 出口 IP 不在白名单 | mp.weixin.qq.com 加白名单 |
| zsxq-cli 认证失败 | cookie/登录态过期 | 按 zsxq 技能 references/auth-errors.md 处理（别改旧 groups.json） |
| 星球核验查不到帖子 | 拿发帖响应的 topic_id 去查 | 用 group +topics / topic +detail 的 ID 为准 |
| CSDN `Failed: undefined` | 多为偶发 | 原样重跑一次；连续失败再重抓请求头 |
| CSDN 「已发布文章无法保存草稿」 | 对已发布文章用 update | 直接再跑 publish 覆盖 |
| CSDN 正文残留本地图片路径 | 带空格文件名/Obsidian 嵌图（旧版漏洞） | 已内置 fail-hard 拦截；配图阶段保证无空格文件名与标准语法即可 |
| CSDN 被判二维码/图片违规 | 临时上传稿仍保留知识星球二维码推广区 | 删除整个推广区，会员文案写完整星球名；不得只缩图或换二维码截图 |
| CSDN 修改后线上仍是旧文案 | WebFetch/CDN 缓存 | 用带时间戳的 URL 或 curl 重抓，并核验新文案与图片实际上线 |
| 源码包过大或包含创作过程 | 打入 articles、research、文章 QA、外部数据渲染脚本 | 只保留实现/注册/测试/README 等交付必需文件，编辑原帖替换附件并同步说明 |
| WebFetch/curl 抓 CSDN 返回 521 或安全验证页 | CSDN WAF 拦非登录访问 | 请用户在自己浏览器（有登录态）复核 |
| 星球帖子风格不对 | 介绍在前链接在后 | 删除重发，链接必须在第一行 |
| 星球帖漏发源码包/配图 | 违反 2026-11-20 发帖规范 | `zsxq-cli api raw --method DELETE --path /v2/topics/<topic_id>` 删除后按标准帖型重发 |
| 公众号代码块字大松散 | 旧样式 line-height:2 | 确认 themes/claude.py 已是 13px/1.6/overflow-x |
| 配图风格不统一 | 没读 style 文件 | smart-illustrator 必须先读 style-trading-tutorial.md |

---

## 参数速查（本项目）

| 平台 | 配置位置 | 关键参数 |
|------|---------|---------|
| 公众号 | `wechat-formatter-publisher/config.py` | AppID/AppSecret（已内置） |
| 星球 | zsxq-cli 认证（`zsxq-cli auth login`） | group_id 由 `group +list` 查得 |
| CSDN | `csdn-article-publish/config/csdn_config.json` | headers（Cookie+签名组）；图片缓存 csdn_image_cache.json |
| 配图 | `smart-illustrator/config` 或 env | DASHSCOPE_API_KEY（直连无需代理） |

## 使用示例

```
/content-publish-pipeline 写一篇 XX 主题的文章
帮我写一篇关于 XX 的文章，写完发到公众号、星球和 CSDN
全链路：XX 主题
```
