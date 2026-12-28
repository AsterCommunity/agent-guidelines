> **Read `engineering-standards.md` (same directory) first. It wins over any line below that it contradicts.**

# Docs writing standard

Written for every agent that writes or edits AsterCommunity product documentation sites. The rules are distilled from the AsterDrive user docs site (the org's benchmark, after the #435 restructure); the AsterYggdrasil docs rewrite follows the same standard. Each product repo's own docs-contributing page (e.g. Ygg's `docs/src/content/docs/reference/docs-contributing.md`, Drive's `developer-docs/zh-CN/contributing/documentation.md`) adds product-specific conventions; where a product page contradicts this file, this file wins. Positive examples quote Drive source lines verbatim (Chinese preserved, each with an English gloss); paths are relative to the AsterCommunity repo root. Negative examples are fabricated bad sentences.

## 1. Genre and placement

- **Docs are written for real users, not for the source tree.** Readers are deployers, end users, instance admins, integrators. Directories follow reader tasks, not source modules; a page whose title only a developer recognizes does not belong in the user docs.
- **Every page helps the reader complete one explicit task.** Before adding a page, answer Drive's own question — "读者打开这页是为了完成什么任务？" (what task does the reader open this page to complete?). If you cannot answer it, do not create the page, and do not add pages "for completeness".
- **Scenario pages and reference pages divide the labour.** Scenario pages (`start/`, `using/`, `admin/`, `deploy/`, `ops/`) carry task steps and judgement, linking field detail to reference pages. Reference pages (`reference/`) carry fields, defaults, value ranges, protocol behaviour and error codes — not deployment flows. Before writing a sentence, decide whether it is a step or a fact; if it sits in the wrong place, move it — never write it twice.
- **One authoritative page per concept.** Everywhere else: a one-sentence summary plus a link. Link to the shared model instead of copying large chunks from another page.
- **The sidebar is one reading path.** Insert a new page where the reader first needs it, never sorted by filename. Sites with two navigation sources of truth (Ygg: `astro.config.mjs` sidebar + `nav-menu.ts`) must update both.

## 2. Style rules

### 2.1 Enumerate concretely; never summarize vaguely

Rule: capabilities, backends, entries and lists name every item. Where a concrete noun list can carry the meaning, the words "多种 / 丰富 / 强大 / 灵活 / 完善" (multiple / rich / powerful / flexible / feature-complete) are banned — from a summary word the reader cannot tell whether their backend is on the list.

- Good (`AsterDrive/docs/src/content/docs/index.mdx`): "从默认 SQLite + 本地存储的单机部署开始，之后按需要接入 PostgreSQL / MySQL、S3 兼容对象存储、Azure Blob Storage、腾讯云 COS、Microsoft Graph 支持的 OneDrive / SharePoint drive、SFTP 文件服务器、团队空间、WebDAV、WOPI 在线预览编辑，以及远程从节点存储。"
  → Names every database, storage backend and integration; the reader can match their own scenario against the list.
- Bad: "Supports multiple databases and rich object storage backends, with strong extensibility."

### 2.2 State boundaries outright

Rule: on the homepage or the about page, every product states what it is not and what the current focus is. Where something is supported but is not a full capability, one sentence of the shape "X 已支持，但它仍不是 Y". Behaviour that is deliberate but easily mistaken for a bug is marked in place: "这是有意设计，不是 bug". Docs that dodge boundaries leave users holding wrong expectations.

- Good (`index.mdx`): "它不是完整协作套件，当前重点是把个人和小团队的文件管理、分享、上传、预览、存储策略和日常运维路径做清楚。……但它仍不是一套替你管理数据库、Redis、对象存储和跨区域复制的完整集群编排系统，准确边界见 [关于 AsterDrive](/reference/about/)。"
  → Says what it is not, what the current focus is, admits a supported-but-not-full capability, and links the authoritative boundary page — in one passage.
- Good (`ops/troubleshooting.md`): "服务端有 1 小时密码验证缓存，改完密码后**对方在 1 小时内仍然可能用旧密码访问**。这是有意设计，不是 bug。"
  → Marks deliberate behaviour as by design before the reader files it as a bug.
- Bad: "AsterX is feature-complete and covers every scenario in the domain." (States nothing it won't do; "feature-complete" is neither verifiable nor a boundary.)

### 2.3 Second-person task voice, not system-perspective inventory

Rule: the subject of user docs is "you" and what the reader is trying to do; headings may take the reader's first-person questions ("我只是想先跑起来", "我要管一个实例"). After writing, check each sentence: is it about what you can do, or what the system has?

- Good (`start/quick-trial.md`): "如果你是第一次接触自托管，AsterDrive 默认配置就能跑起来——10 分钟内可以看到自己的第一个文件躺在自己服务器上的感觉。"
  → Speaks to "you" and promises a concrete, sensory outcome with a time bound.
- Bad: "The system provides a file upload feature; users can use this feature to perform file upload operations."

### 2.4 Endings with a stance, not epigrams

Rule: page endings and key judgements may carry an "assertion — reason" stance sentence, but each must carry actionable information (what to do; why it is designed this way). Epigrams, slogans and lyricism are not endings. The homepage holds the product belief in `:::tip[一句话]`; the wording is product semantics — agents propose, the lead approves before it lands.

- Good (`index.mdx`): ":::tip[一句话] **别给自己的数据增加心智负担**——这是我们做 AsterDrive 的初衷。 :::"
  → A one-sentence product belief with its reason attached in the same breath.
- Good (`start/quick-trial.md`): "我们认为**回收站是 AsterDrive 最重要的功能之一**——没有它，你不敢真的把重要文件放进去。所以第一次跑通时就该亲手验证一次"误删能找回"。"
  → A stated judgement plus the action it implies: verify "delete, then restore" on the first run.
- Bad: "Above the cloud, data is priceless. May every user enjoy the pleasure of storage."

### 2.5 Restraint with dashes, parallelism and triads

Rule: "——" appears at most once or twice per page, and only as "assertion — reason" (the 2.4 shape); three or more is rhetorical abuse — cut them. Parallelism appears only in functional lists (nav lists, option enumerations), never as "not A, not B, but C" rhetoric. Do not split two sentences into three paragraphs for rhythm.

- Good (`start/quick-trial.md`, ending "然后呢" list, excerpt):
  > - 想真上线、挂 HTTPS、配反向代理 → [部署概览](/deploy/) / [反向代理](/deploy/reverse-proxy/)
  > - 想做主控 + 从节点部署 → [远程节点](/admin/follower-nodes/)
  > - 碰到问题了 → [错误码处理](/reference/errors/) / [故障排查](/ops/troubleshooting/)

  → Parallelism only as navigation; every item lands on a link.
- Bad: "Uploads — fast. Downloads — stable. Sharing — reliable."

### 2.6 Conclusion first, then the trade-off

Rule: give the reader the conclusion and the action first, then a short passage (a tip, a `<details>`, one sentence) on why it is designed this way. Config docs with a conclusion but no reason leave the reader afraid to change anything; reasons without a conclusion leave the reader not knowing what to do.

- Good (`start/quick-trial.md`, `<details>`): "我们的判断是：**让你用 5 分钟看一下"这个项目是什么"** 比 **强迫你先装一个数据库** 更重要。正式上线后如果数据规模继续增长，可以再切到 PostgreSQL。"
  → Gives the judgement, the reason, and the exit path (switch to PostgreSQL when data grows).
- Bad: "The default database is SQLite." (Fact only, no trade-off — the reader cannot tell when to switch or what it costs.)

### 2.7 Mark contextual lists "例如 / 等"; only exhaustive entries may enumerate

Rule: outside exhaustive entries (README, tutorials, troubleshooting, deploy docs), product capability lists must read "例如 / 等" (for example / etc.) and must not imply a complete list. Real exhaustive lists live only in authoritative entries (catalog, capability matrix, glossary); where generation maintains them, nobody hand-edits.

- Good (`admin/storage-policies.md`): typical setups are given as suggestions ("不同用户或团队绑定不同策略组"), while the connector catalog is a table inside a generated `storage-connectors:policy-catalog:start/end` marker block.
  → Suggestions stay suggestions; the only exhaustive list is generated and marked.
- Bad: "Compatible with rclone, Cyberduck, WinSCP." (A tutorial asserting an exhaustive list; the next supported client turns the sentence into a lie.)

## 3. Page patterns

Every long page opens by locating the reader, with three things: what this page covers / when to read it / where to act, or which quick table to check. The habitual form is an opening `:::tip` admonition titled with the page's coverage (Drive: `:::tip[这一篇讲什么]`). Page titles live in frontmatter `title`; body starts at h2.

### 3.1 Section landing page (the `using/` / `admin/` / `deploy/` index)

An opening tip stating the section's boundary → subsections organized by task → each subsection gives a "what you want to do → where to go" entry list. Landing pages carry no steps; steps live in the scenario pages.

### 3.2 Scenario walkthrough page (`start/quick-trial.md` is the model)

Structure: a welcome passage (what it is + the three kinds of people it fits + a threshold promise + a skip link for the experienced + one line on licence/stance) → numbered steps (each: what to do + the exact command or UI path + common branches + a tip/`<details>` explaining why) → a "what next" navigation list (want X → page) → a stance ending. Steps must be followable as written: commands come with complete working values; UI paths are written as `管理 -> 存储策略` in backticks.

### 3.3 Routing decision page (`start/choose-deployment.md` is the model)

An opening `:::tip[这页只负责选路]` ("this page only routes") declaring the page carries no steps → rule out the simplest case first ("如果只是本机、内网或临时试用，不用选，直接 [快速开始](/start/quick-trial/)。" — local trial? no need to choose, go straight to quick start) → two or three routing tables by scale or environment (your scale | recommended path | scenario pages) → a judgement paragraph after the table (see below) → closing links for what comes after the choice. One page routes only; resist writing steps — send the reader away instead.

  Benchmark judgement ("第一次部署，优先选 Docker。长期跑在 Linux 服务器上，优先选 systemd。多 Primary 不是"单实例跑两份"，先看契约再动手。"): the page decides for the reader instead of listing options.

### 3.4 Field reference page (`reference/config/server.md` is the model)

Structure: a tip naming what this config group governs plus the skip permission — "大多数 primary 部署只需要确认两件事：`host` 是不是 `0.0.0.0`、临时目录是不是在容量充足的盘上。" (most deployments only need to confirm two things) → a complete example TOML → a "when you need to change it" list → an options table (option | default | effect, every default filled in) → deep-dive subsections (behaviour detail for a key item; complete TOML for the common setups) → "a few rules of thumb" → the corresponding environment variables. Defaults must match the code sources of truth (schema / `config.example.toml`); on conflict, stop and check the code — never fill from memory.

### 3.5 Troubleshooting page (`ops/troubleshooting.md` is the model)

Opening: one sentence listing the covered failure classes + "按你看到的现象往下找对应章节即可，不必通读。" (find your symptom below; no need to read the page through) + what to do when the symptom is not covered (run `doctor`, then "still stuck") → the two things to do before diagnosing (the `/health` output; matching the error code instead of reading English stack traces) → sections by symptom, each an h3 symptom name + one mechanism sentence + a "check in this order" numbered list ordered by likelihood or cost. Behaviour easily mistaken for breakage (AppleDouble 404s, cache expiry) states "this is not a server fault" and whether anything needs doing. The closing "still stuck" fixes the report order (what to paste, in what order, which fields not to strip).

### 3.6 Lookup pages (`reference/errors.md`, `reference/glossary.md`)

Open by splitting the audience: "如果你只是普通用户，不需要记住所有错误码。把界面上看到的错误、操作时间和你刚才做了什么发给管理员，通常就够了。" (ordinary users need no codes by heart — paste the error, the time, and what you did). Body: tables grouped by domain (glossary: term | meaning | related docs; error codes: code + one-line meaning + what the user does + where the admin looks). Every entry carries its own way out; no bare noun lists. The page is designed for lookup, not reading — the homepage frames such pages as "这两页不是让你从头读的，是让你少走弯路的。" (not meant to be read cover to cover; meant to keep you off detours).

### 3.7 Entry quick-reference table

Two columns — what you want to do | where to go (optionally a "your scale/environment" column) — used for page-top locating and page-bottom routing. Rows are links with destinations, not descriptions. At most one or two per page; more means the page should split.

## 4. Homepage

Fixed order: **hero → "先认识它" (meet it first) → "按目的走" (go by purpose) → one-sentence tip → CardGrid**. The cards are a supplement, not the opening — the reader learns what this is and where to go before seeing cards.

- **hero/tagline**: one sentence of site nature + a concrete capability enumeration (rule 2.1), density benchmarked to Drive: "官方文档中心。Rust + React 构建，从单机部署开始，按需要接入团队空间、S3、Azure Blob、OneDrive、SFTP、WebDAV、WOPI 和远程从节点。" → Names the stack and every integration in two clauses. Actions: "quick start" first, then reader-split entries.
- **"先认识它" in two paragraphs**: paragraph one, what it is — positioning plus a concrete enumeration from the minimal form to the optional integrations. Paragraph two, what it is not + the current focus — boundaries outright (rule 2.2) with the about-page link. No operational prohibition lists on the homepage (that is `reference/about/` content), and no developer-view capability inventory ("当前代码已经包含……" is speech for developers).
- **"按目的走"**: headings take the reader's first-person questions; each section = an entry link + what this route contains + one sentence of judgement (benchmark: 3.3's "prefer Docker" line). Three consecutive sections of pure "enter at X, then read A, then B" navigation voice is template-writing — rewrite.
- **One-sentence tip**: the product belief, with a single site-wide origin; key pages such as quick-trial may reuse the same sentence as an echo.
- **CardGrid descriptions**: one sentence per card — what is on this route + how it is organized — so the reader can predict what clicking yields. Benchmark: "文件、工作空间、上传、分享、回收站、WebDAV 和在线编辑，按真实使用路径组织。" → Enumerates the route's contents and states its organizing principle. Banned: "more exciting content awaits".
- **"Current boundary"-type content**: the homepage carries product-boundary declarations only (what it is not); operational prohibitions, protocol format differences and beta reminders go to `reference/about/` or the matching reference page.

## 5. Terminology and links

- Terms match the product and its UI. The first occurrence may add the English or internal name ("远程节点（follower）"); after that, one name per concept per page. Mixing "从节点 / follower 实例 / 远程存储实例" is a must-fix.
- Domain naming stays inside the product domain: Ygg docs carry no cloud-drive vocabulary (file management, sharing, teams, recycle bin); textures are explained from the Minecraft texture domain, not as a generic filesystem tutorial.
- Config keys, paths, commands, API paths and error codes always in backticks.
- Error codes are a stable contract: every code a document cites must exist in the code; when changing error-code definitions or the error-code page, run the check script (Drive: `docs/scripts/check-error-codes.mjs`).
- In-site links use absolute paths (`[系统设置](/reference/config/runtime/)`), never cross-directory `../`; Ygg's build enforces this (`errorOnRelativeLinks: true`) — relative links and dead anchors fail the build. Links to the other site (user docs → developer docs) use full URLs.
- Generated content (catalogs, capability matrices) sits inside marker blocks; nobody hand-edits it. After changing the upstream, run the generator and review the diff.

## 6. Chinese-English sync

- The Chinese version is primary; English may lag. A PR that changes only Chinese marks "英文版未同步" (English not synced) in the PR description.
- Technical facts (ports, paths, config keys, defaults, error codes, version numbers) must be changed on both sides; never new on one side and stale on the other.
- When unsure of the English wording, change Chinese only — never let the two sides state different facts.

## 7. Validation

After editing a product docs site, run at least (in the product repo's `docs/` directory):

```bash
bun run docs:build
```

The link checker (starlight-links-validator) runs inside the build: dead links, broken anchors and relative links fail here. When navigation, the sidebar or the homepage changed, also run `bun run docs:dev` and click through yourself: homepage entries, the fixed sidebar, new pages, the zh/en counterparts, code blocks and tables in dark and light. When content shared by both sites changed (navigation conventions, build config), run `docs:build:all`. Building is the floor; done means the reader can find the content from the entries.

## 8. Self-check before done

- Every page can answer "what task does the reader open this page to complete".
- The page top locates the reader (tip or first paragraph: coverage / when to read / where to act).
- No vague summary words (multiple / rich / powerful / flexible / feature-complete); non-exhaustive lists carry "例如 / 等".
- Boundaries stated outright; deliberate behaviour marked "not a bug".
- No promises of unmerged features; no epigram endings; at most two dashes per page, only of the "assertion — reason" shape.
- One name per concept per page; no cross-product-domain vocabulary.
- Absolute-path links with valid anchors; defaults match the code sources of truth.
- zh/en technical facts synced (or the PR marks the lag).
- `docs:build` passes; navigation/homepage changes clicked through in dev mode.
