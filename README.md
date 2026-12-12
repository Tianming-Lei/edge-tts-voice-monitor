> **权威文档是 `PATCHES.md`**；本文（`README.md`）只记流水与踩坑，两者说法冲突时一律以 `PATCHES.md` 为准。
>
> **升级后想一次打回全部补丁？** 看 `PATCHES.md`（完整修改文档）或直接跑
> `whalelife-patches-2026-12-12\apply.ps1`，再用同目录 `verify.ps1` 逐项验证。压缩包：`whalelife-patches-2026-12-12.zip`。
# WhaleLife 本地改造备份

插件/核心升级会覆盖下面这些文件，升级后照本说明重打。

## 1. core/model-http.ts —— 硅基流动错误体识别（让 QQ 收图能走辅助识图兜底）

- 原文件：`model-http.orig.ts`（从 GitHub main 取的 0.1.16 版本）
- 改好的：`model-http.patched.ts`
- 一键重打：`powershell -NoProfile -ExecutionPolicy Bypass -File D:\whalelife\patches\fix-core-model-http.ps1`
  - 幂等：已打过会打印 skip；5 处替换，打完全文字节数与 `model-http.patched.ts` 一致（已验证）

## 2. plugins/studio/lib/providers.ts —— 硅基流动生图适配

- 原文件：`studio-providers.orig.ts`（插件 0.2.26 官方版）
- 改好的：`studio-providers.patched.ts`
- 改了什么：
  1. baseUrl 命中 siliconflow 时走独立分支（`image_size`/`batch_size`/`images[].url`）
  2. Kolors 尺寸白名单吸附 + 报错「Supported image_size values: …」自动解析重试
  3. 水印关闭（`X-Enable-Watermark: 0`）、负面词/步数/CFG 透传
  4. 带参考图时自动换 `Qwen/Qwen-Image-Edit-2509`

## 3. plugins/studio/sub/image/index.ts —— 画图分流 + 本地自动拉起

- 改好的：`studio-image-index.patched.ts`
- 改了什么：
  1. 纯文生图（无图、无蒙版）：先云端（默认后端 Kolors）；云端超时/连不上/5xx 才回落本地，4xx 不回落（免得掩盖 key、参数、审核的真实原因）
  2. 带参考图 / 带蒙版：直接本地，按画风挑工作流（二次元 → animagine，真人 → realvis）
  3. 没提画风时本地兜底用 Animagine（anime-animagine-t2i-lightning）
  4. 让开 face_lock 的 MOSS 拼装（本地没装那套权重）
  5. `ensureLocal()`：本地出图前先探 ComfyUI，没开就自动拉起（见第 7 节）

## 4. ComfyUI 工作流（覆盖到 plugins/studio/data/workflows/）

| 文件 | 用途 | 参数 |
|---|---|---|
| anime-animagine-t2i-lightning.json | 二次元文生图（默认） | 8 步 / cfg 2 / euler_ancestral / 832x1216 |
| anime-animagine-img2img-lightning.json | 二次元锁脸 | 8 步 / cfg 2 / denoise 0.62 |
| anime-animagine-inpaint.json | 局部重绘 | 8 步 / InpaintModelConditioning / denoise 1.0 |
| sdxl-realvis-lightning4.json | 写实文生图 | 4 步 |
| sdxl-realvis-img2img-lightning.json | 写实锁脸 | 4 步 / denoise 0.6 |
| optional-anime-ipadapter.json | IP-Adapter 实验（太慢，不参与自动挑选） | 8 步 / weight 0.75 |

## 5. ComfyUI 的 torch

插件「一键部署」会装 torch 2.6+cu124，新版 ComfyUI（0.48）会因 `comfy_library` 的 `list[int]` 注解启动崩溃。
修：`powershell -NoProfile -ExecutionPolicy Bypass -File D:\whalelife\patches\fix-comfy-torch.ps1`（升到 cu126 分支）

## 3b. plugins/studio/lib/setup.ts —— ComfyUI 无窗口启动

- 改好的：`studio-setup.patched.ts`
- 配套：`run-hidden.pyw`（复制到 `D:\ComfyUI\run-hidden.pyw`）
- 问题：Node 的 `spawn(detached)` 会带出可见控制台窗口；另外 ComfyUI 自己还会再拉一个子进程，也带控制台。
- 改法：`conhost --headless python.exe run-hidden.pyw <日志>`，子进程继承无窗口控制台；日志由 launcher 写文件（每次启动一个 `comfyui-<时间>.log`，避免句柄冲突）。

## 9. plugins/qq/main.js —— QQ 文字去掉 Markdown、段尾不拆括号

- 原文件：`qq-main.orig.js`（插件 0.26.0 官方版，sha256 637197b0…）
- 改好的：`qq-main.patched.js`
- 一键重打：`powershell -NoProfile -ExecutionPolicy Bypass -File D:\whalelife\patches\fix-qq-chat-text.ps1`（幂等，改完自动备份原版）
- 改了什么（都在 `replyPlan()` 里，私聊自动回复、`qq_acknowledge`、`qq_send_message` 都走这里）：
  1. `stripChatMarkdown()`：发送前去掉 `**粗体**`、`__x__`、`~~删除线~~`、`` `行内代码` ``、`# 标题`、`*斜体*`（斜体只在两侧不是英文/数字时才去，免得吃掉 `3*5*2` 这种）
  2. `balanceTexts()`：正则分段后，若某段还有没闭合的 `（ ( 【 [ 「 『 《 “ ‘`，就并到下一段，直到括号配平
- 起因（2026-12-12 07:14 的 QQ 截图）：QQ 不渲染 Markdown，`**七点十四，周六早上。**` 被 `.*?[。？！~…]+` 在句号处切开，剩一个 `**` 单独成条；`（当然，续航取决于你几点睡。）` 同样被切成「…几点睡。」+「）两点半了。」两个气泡。
- 验证：`POST /plugins/qq/segmentation/preview`（同一份 `replyPlan`）在改后返回单气泡/干净两气泡
- 注意：插件升级会覆盖 `main.js`（BUILD.json 里的 hash 也就不再匹配），升级后重跑脚本；改完必须重载插件才生效

## 10. plugins/qq/sub/group/index.ts —— 群聊也去掉 Markdown

- 原文件：`qq-group-index.orig.ts`（群聊插件 0.6.10，sha256 57d9715b…）
- 改好的：`qq-group-index.patched.ts`
- 一键重打：`powershell -NoProfile -ExecutionPolicy Bypass -File D:\whalelife\patches\fix-qq-group-chat-text.ps1`（幂等）
- 改了 2 处：
  1. `splitReply()` 开头先 `stripChatMarkdown()`，和私聊同一套规则（`**粗体**`、`__x__`、`~~删除线~~`、反引号代码、`# 标题`、`*斜体*`）
  2. `send()` 里 `text` 也先剥一遍，让语音播报的正文同样干净（群语音直接用 `text`，不经过分段的 chunks）
- 括号：群聊本来就有「分段保护正则」（默认 `[（）()【】\[\]「」『』《》〈〉“”‘’]`），命中的段落整段不拆，所以不需要私聊那套 `joinClosingBrackets`
- 生效方式：`POST /api/plugin {"id":"qq/group","action":"reload"}`（已验证：`online:true, channel:ready`；群规则为空，不会自动说话）
- 验证：用 node 直接跑 `splitReply()`，`**`/`~~`/反引号/`*斜体*` 都剥掉、段数不变、`3*5*2` 不被误删、1300 字的括号段仍整段保留


## 6. 启动脚本（无窗口，不挂代理）

- `启动.bat` → `start-hidden.vbs` → `wscript` 以隐藏窗口运行 `cmd /c node core\index.ts`，输出追加到 `logs\stdout.log`；带单实例检查（9270 已在听就提示“已经在运行”）
- `停止WhaleLife.bat` → `stop-whalelife.ps1`（从 9270 端口反查监听进程，连同 node/cmd 祖先一起结束；同时删掉守护标记，避免被自动拉起）
- **为什么无窗口**：可见控制台里只要用鼠标拖选一段文字（QuickEdit）或按 Ctrl+S，控制台输出就被挂起；Node 写日志是同步写，于是整个事件循环卡死，所有 HTTP 请求（包括 `/api/status`）全部无响应，进程还在 LISTENING 但 CPU 为 0。2026-12-12 就这样冻过一次。
- **为什么不挂代理**：代理环境变量在启动那一刻烙进进程。旧脚本写死 `HTTPS_PROXY=http://127.0.0.1:36600`（二狗加速 lumi-core），加速器一退出，所有云端模型（DeepSeek/硅基流动/星辰）立刻 11ms 报「无法连接模型服务」（ECONNREFUSED）。需要代理的 provider，在 WhaleLife 的 provider 设置里单独填 `proxy_url`。
- **坑**：火绒会把「VBS + MSXML2.ServerXMLHTTP + 隐藏运行」的脚本当木马删掉（报“加载脚本失败（系统资源不足）”）。所以 `start-hidden.vbs` 里不要引入 MSXML 做单例检测。
- 带中文的 .ps1 必须存成 **UTF-8 带 BOM**（`fix-ps1-bom.ps1` 负责转），否则 Windows PowerShell 5.1 按 GBK 读会把中文串末尾的引号吞掉，脚本直接语法错误。
- `.bat` 一律 ASCII 内容 + CRLF 行尾（中文文件名/中文 echo 会让 cmd 解析出错）。

## 7. 显存仲裁（ComfyUI / 语音 / Ollama 三方，6 GB 卡装不下两个）

优先级：**ComfyUI（本地出图） > Breeze（语音合成） > Ollama（本地大模型）**

- `gpu-idle-watch.ps1`（显卡守护，`启动显卡守护.vbs` 启动）每 20 秒一轮：
  1. ComfyUI 队列非空 → 卸载 Ollama 全部模型 + 关掉 Breeze（WMI Terminate）；
  2. Breeze 正在合成（8139 有 ESTABLISHED 连接）→ 先把 Ollama 踢下显存让给它；
  3. ComfyUI 空闲 180 秒 → `/free` 卸模型；之后每 600 秒补一次；
  4. ComfyUI 闲置 3600 秒（1 小时）→ 整个进程关掉；下次本地出图由画室插件自动拉起。
  - 不主动因为「Ollama 占着显存」去杀 Breeze：那样用户一会儿说话一会儿问本地模型时会反复重启语音引擎（每次 12 秒）。Breeze 的闲置释放交给 `voice-idle-watch.ps1`（300 秒）。
- `plugins/studio/sub/image/index.ts` 在每次本地出图前调 `free-gpu.ps1`（先踢 Ollama 模型 + 关 Breeze），保证 ComfyUI 一上来就能吃到整张卡。
- **踩过的坑**：
  - 显存被占时 ComfyUI 不会报错，而是**偷偷把模型塞进内存**，出图速度掉到 **20 秒/步**（正常 1.4 秒/步）；40 步能从 1 分钟变 13 分钟。所以必须"出图前先腾显存"，光靠轮询来不及。
  - 对 `breeze-server.exe` 用 `Stop-Process` 或 `taskkill /PID` 一律 **Access is denied**（同用户、同会话也一样），只有 **WMI Terminate**（`Invoke-CimMethod -MethodName Terminate`，由 WMI 服务以 SYSTEM 执行）能杀掉。`gpu-idle-watch.ps1`、`voice-idle-watch.ps1`、`free-gpu.ps1` 都改成走 WMI。
  - Breeze 的健康检查端点是 `/health`（不是 `/v1/models`）。
- 实测：Breeze 和 Ollama 同时加载时显存 5813/6144 MiB；ComfyUI 一开始生成，仲裁脚本 20 秒内踢掉 Ollama 并关掉 Breeze；`free-gpu.ps1` 单独跑能让显存从 3232 → 223 MiB。


## 11. core/session.ts —— 工具图片也走辅助识图（修复"出图后整轮失败"）

- 原文件：`session.orig.ts`，改好的：`session.patched.ts`
- 问题：主模型（Xing4.1）不支持图片输入。鲸鱼画完图调 `image_view` 看结果时，图片会被塞进下一轮请求，上游返回 400「当前模型或接口不支持图片输入」，**整轮失败**（QQ 端 `generation_failed`，用户收不到任何回复），图和这一轮的时间全白费。
- 根因：核心的辅助识图兜底（`session.ts` 里 `channel_image_fallback`）只处理**渠道进来的图**，而且条件里写了 `!mediaImages`——一旦本轮出现工具产出的图就显式跳过，等于完全没给出图做兜底。
- 改法（3 处）：
  1. 新增 `toolPictures` 列表，工具返回图片（`media.content` 里的 image 块）时记下来；
  2. 兜底触发条件从 `channelPictures.length && !mediaImages` 改成 `channelPictures.length || toolPictures.length`；
  3. `prepareDescriptions` 增加第二个循环：把工具图片交给 `route.describeImages`（QQ 渠道提供的识图回调，走视觉模型）转成文字，再把这个附图消息的 `image_url` 块换成文字描述，同一轮重试即可继续。
- 生效范围：**有 `describeImages` 的渠道（QQ）**。网页控制台没有这个回调，所以网页里看图仍会 400（要修得让核心自己挑一个视觉模型，另说）。
- 重启才生效（核心文件启动时加载），重启走 `停止WhaleLife.bat` → `启动.bat`。
- 2026-12-12 实测：核心改完启动正常；QQ 端出图看图是否还失败待用户验证。

## 12. 停止脚本改用 WMI Terminate

- 现象：`Stop-Process` 杀 WhaleLife / breeze-server 时可能报 `Access is denied`（同用户、管理员账户也会），今天实际遇到两次。
- 改法：`stop-whalelife.ps1` 先 `Invoke-CimMethod -MethodName Terminate`（WMI 服务以 SYSTEM 执行），失败再退回 `Stop-Process`。`gpu-idle-watch.ps1`、`voice-idle-watch.ps1`、`free-gpu.ps1` 同样处理。


## 13. 图库服务补 `ingest`（出图后能真的发到 QQ）

- 现象：鲸鱼画得出图，但 `draw` 返回的 `galleryId` 永远是空的，`qq_send_gallery` 没图可发，她只能说"图没进图库"。
- 真正的根因：`gallery` 插件（0.1.4）**确实**注册了 `ctx.provide("gallery", {...})`，但那个服务对象只有
  `apiVersion / status / search / describe / readMedia / offerMedia`，**没有 `ingest`**。
  而画室出图入库调的是 `gallery.ingest(...)`（`sub/image/index.ts` 里 `if (!gallery?.ingest) return null`），
  于是一直返回 null。不是数据库坏了，也不是图库没加载。
- 改法：
  1. `plugins/gallery/src/index.ts`（`gallery-index.patched.ts`）在服务对象里补 `ingest`：
     入参 `{base64,name,description,tags,purposes,source}` → `inspectImage` 校验 → `store.add(...)` →
     返回 `{...candidate(asset), id}`（`app.operation` 串行化，和 readMedia 一致）。
  2. `plugins/studio/sub/image/index.ts` 的 `ingest()` 保留服务为主、再加 HTTP 兜底：
     `POST /plugins/gallery/upload?name=...`（先 `POST /api/login` 拿 `whale=` cookie，密码取自 `config.json`）。
     服务在的时候走服务，服务缺失时也不会再把图丢掉。
- 验证：用临时自检端点跑 `ingest(D:\...\*.png)` → `ok=True id=f4fb9125369d…`（64 位 hex，正是 `qq_send_gallery` 接受的格式）。
- **坑**：给服务起名时别重复 `ctx.provide`——同一个插件里二次 `provide("gallery")` 会直接报
  `服务重名：gallery`，插件加载失败（`core/runtime.ts` 的 provide 会检查 `this.services.has(name)`）。
  重载时如果上一个实例还没退干净，也会撞这个错，等两秒再重载即可。
- 生效顺序：**先重载 gallery，再重载 qq**（qq 用 `ctx.optional("gallery")` 绑服务，绑上之后才会注册
  `qq_send_gallery` / `qq_gallery_delivery` 和入库接收器）；画室插件随重载即可。
## 14. 取图通道（mediaRef → 真正看图）

- 链路：QQ 收到图 → 交给图库暂存 → 文本里留下 `[原图引用 mediaRef=<uuid>；有效 86400 秒；仅暂存，尚未收藏]`。模型要"看原图"必须再用工具把这个引用换成图。
- 三处断点：
  1. **`gallery_view` 是永远报错的桩**：它 `store.get(id)` 之后直接 `fail("multimodal_required", "当前宿主尚不支持向主模型返回图片工具结果。")`——可本宿主其实支持多模态工具结果（画室 `image_view` 就在用 `registerMultimodal`）。所以"按引用取原图"必失败。
  2. `gallery_view` 只收图库 **id**，而聊天里拿到的是 **mediaRef**（临时引用，存在 `offers` 表），字符串对不上，模型只能瞎试。
  3. 另一套 `vision_view` / `media_understand` 只认 `vis_<48hex>` 引用；QQ 私聊图走的是图库通道，根本不会产生 `vis_` 引用，所以拿 mediaRef 去调一定报"媒体引用无效、已过期或不属于本会话"——用户看到的就是这句。
- 改法：
  1. `plugins/gallery/src/index.ts`：`gallery_view` 改用 `ctx.tools.registerMultimodal` 返回
     `{content:[文字说明, {type:"image", mimeType, data, detail:"high"}], receipt}`；schema 同时接受 `id` 与 `mediaRef`，
     传 `mediaRef` 时先 `app.collect({mediaRef}, session.id, signal)`（按会话校验 + 入库）再取 id 查看；归档/原图开关照旧检查，错误包成文字返回而不是抛。
  2. `plugins/qq/main.js`：原图引用那句话补工具名提示——
     `…尚未收藏。要看原图就调 gallery_view({mediaRef})，要留下就调 gallery_collect({mediaRef})]`（文件里是 `\uXXXX` 转义，改的时候按转义串替换）。
- 与第 11 节的联动：图取到后主模型（Xing4.1）不吃图，会话兜底会把工具图片交给 QQ 渠道识图模型转文字，于是"看到"的是描述——这条现在是通的。
- 验证：`store.offered(ref, 正确会话)` → OK；`store.offered(ref, 别的会话)` → 正确拒绝。gallery / qq 重载无报错。
- **引用互认（2026-12-12 补）**：鲸鱼拿图库 mediaRef 去调 `media_understand` / `vision_view` 必报“媒体引用无效”——视觉工具只认自己的 `vis_<48hex>`。现在视觉侧先换引用再处理：
  1. `plugins/gallery/src/index.ts` 服务新增 `readOffer({sessionId, mediaRef})` → `{mime, base64, source}`（按会话校验 `offers` 表，不落库）；
  2. `plugins/vision/src/visual-route.ts` 新增 `adoptMediaRef(ctx, app, sessionId, mediaRef, signal)`：不是 `vis_` 就 `ctx.get('gallery').readOffer` 取字节 → `app.offerMedia` 换成本会话 `vis_` 引用；拿不到就原样返回、走原报错路径；
  3. `vision_view` / `media_understand` 的 run 里先跑 `adoptMediaRef`，后续都用换过的引用。
  实测：`ok=True adopted=vis_8151006988c2e8a6… images=2`（拿 09:26 那条图库引用喂进去，0.3 秒完成互认）。
- 网页控制台：取图本身不再 400（第 15 节的降级链会把图交给视觉插件描述）；但“原生图片直给主模型”仍要看主模型是否多模态。
## 15. 多模态"直接接口"预留 + 按模型能力切换（不改默认行为）

设计目标（按用户要求）：**能看图的模型就直接看图**；只有主模型确实不吃图，才降级成"识图模型描述成文字"；将来换多模态模型不需要改代码。

- `core/session.ts`
  - 新增进程内的能力记忆 `imageCapability: Map<"providerId|model", "yes"|"no">`：
    - 带原生图片的请求成功 → 记 `yes`；
    - 上游返回 `ModelImageInputUnsupportedError`（不支持图片输入）→ 记 `no`。
  - 默认行为没变：**先把原图直接交给模型**。仅当这个 provider|model 已经被记为 `no` 时，才在发请求前把渠道图/工具图先换成文字描述（省掉每轮必然失败的那次 400）。
  - 换了模型（id 变了）就是新的 key，自动重新按"直接看图"探测——接多模态模型时零改动、无需配置。
- `core/index.ts`
  - 新增预留接口 `services.pluginService(name)`：核心可以按名字取到其它插件公开的服务（例如 `vision`）。目前只作为可用入口，不强制使用；以后要把降级描述改成走视觉插件（本地 Ollama / 云端视觉模型，按视觉插件设置里的选项），只要在 `prepareDescriptions` 里加一条 describer，判定逻辑不用再动。
- 与视觉插件选项的关系：
  - 视觉插件"主模型查看"模式 → 我们的原生图片路径照常走；
  - 视觉插件"本机 Ollama 描述"模式 → 它自己的 `vision_view` / `media_understand` 本来就只回文字；
  - 本节的兜底只在主模型明确拒图时启动，两者不打架。
- **降级描述走视觉插件**（`plugins/vision/src/{runtime,index,types}.ts`，快照 `vision-*.patched.ts`）：
  - 视觉服务新增 `describeImages({sessionId, images:[{base64,mime}], question?})` → `{text, engine}`：
    内部 `store.offer` → `understand({visual:true})` 取 PreparedMedia 的 JPEG 帧 → `describeVisual()`（本机 Ollama 视觉模型，按视觉插件设置里的模型和参数）→ 文字；出完即 `release`。
  - `core/session.ts` 的 `pictureDescription()` 优先级：**视觉插件 `describeImages` → 渠道 `describeImages`（QQ）**。
    所以像网页控制台这种没有渠道识图回调的场合，只要视觉插件配置了本机视觉模型也能降级；两边都没有才报“没有可用的识图通道”。
  - 这条只在主模型被判为 `no`（或上游明确拒图）时才走，主模型能看图时完全不会触发。
- 验证：`describeImages` 用真实出图测过——`ok=True engine=local_vision 8.1s`，返回完整中文描述；改完 `node --check` 全通过、WhaleLife 09:52 重启正常（核心就绪、vision/gallery/qq 全部加载）。
## 8. WhaleLife 后台守护（任务计划：每 5 分钟一次检查，无常驻进程）

- 安装/修复：`watchdog-on.bat`（会弹一次 UAC，用提权 PowerShell 注册任务，日志 `logs\install-task.log`）
- 卸载：`watchdog-off.bat`（同样要 UAC）
- 任务：`WhaleLifeWatch`，每 5 分钟触发一次，动作 = `wscript //nologo D:\whalelife\whale-watch-once.vbs`
  - `whale-watch-once.vbs` 用 `bWaitOnReturn = True` 跑 `whale-watch.ps1 -Once`，任务因此知道这次检查还没结束；
  - 任务设置 `MultipleInstances = IgnoreNew`，不会叠跑；`StartWhenAvailable`，错过的触发会补跑；最长执行 10 分钟
  - 平时**没有任何常驻进程**（正是要的「隔一会儿起来看一眼就退出」）
- 检查逻辑（`whale-watch.ps1 -Once`）：GET `/api/status`（401 也算活着）→ 失败隔 5 秒复探一次 → 还不行才判定挂掉/卡死
  - 判定挂掉后：结束整棵进程树 → `start-hidden.vbs` 拉起来 → 最多等 150 秒，结果弹 Windows 气泡
  - 只在 `logs\whale-watch.enabled` 存在时才重启：标记由 `start-hidden.vbs`（你双击启动）创建、`stop-whalelife.ps1`（你手动停止）删除 → 重开机不会偷偷拉起 WhaleLife
  - 进程起来不到 60 秒一律当「还在启动」放过，避免掐掉正在装载插件的实例
  - 一小时内超过 6 次重启就放弃本轮并告警
- 日志：`logs\whale-watch.log`；状态：双击 `status.bat`
- 实测：07:00:00 任务到点自动跑，结果码 0；模拟崩溃后由计划任务拉起并弹通知
- 提权方式：`watch-task-elevate.ps1` 用 `Start-Process -Verb RunAs`
- 残留坑：`stop-whale-watch.ps1` 里匹配检查进程的正则要写成 `[\\/]whale-watch\.ps1`，否则会把 `stop-whale-watch.ps1` 自己匹配进去（脚本自杀，退出码 -1）
