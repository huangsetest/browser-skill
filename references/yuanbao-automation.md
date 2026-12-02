# 腾讯元宝（yuanbao.tencent.com）AI 生图 + 视频生成自动化配方

> 全裸 CDP（夸克 9336 调试端口），复用 `C:\doubao-bridge\quark_cdp.py`。
> 图片驱动：`hunyuan_driver.py`；视频驱动：`yuanbao_video_driver.py`（2026-12-02 实测跑通）。

## 一、AI 生图（混元 Hy Image）

- 输入框是 Quill `.ql-editor`，必须 `Input.insertText` 真实输入（innerHTML/execCommand 无效）。
- 「AI 生图」开关 `button[aria-label="AI 生图"]`，点击后**按钮从 DOM 消失**=已开启（换成芯片条）。
- 结果两种形态：直接卡片 `div[data-origin-url]`；或折叠列表
  `.hyc-card-box-process-list__content__header-wrapper[data-status=false]` **必须点开**才渲染。
- **比例走提示词**：末尾拼「竖版构图，画面比例9:16，竖屏海报」即可出 9:16（实测有效）。
- 出图 4 张/次（约 30s），`generate(n=1)` 只取第一张。
- 2026-12-02 实测：连续 15 张（分镜07-21）全部成功，未触额度上限。
- 批量脚本：`_hy_batch_shots.py`（跳过已存在文件；失败即停）。

## 二、视频生成（图生视频，入口藏得深）

**入口：左侧「AI 创作」→ 顶部「视频生成」tab → `https://yuanbao.tencent.com/chat/ai-creation`**
（工具栏没有视频入口，必须从 AI 创作面板进）。

### 参数设置
1. 比例：`button[aria-label="比例"]` 打开浮层 → 点「9:16」文本元素（children<=1 的那个）。
   ⚠️ 选完比例浮层会关，时长要**重开**浮层再选。
2. 时长是 **range slider**：`input[aria-label="时长"]`，min=0→4s，max=11→15s，
   `value=N` → (4+N) 秒。React 受控组件，必须用原生 setter：
   `Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,'value').set.call(inp,'4')`
   再 dispatch input+change。改完按钮文本变「9:16 · 8s」。
   （点 4s/5s/15s 文本元素无效！必须改 slider。）

### 传图（三个坑全试过）
- ❌ DataTransfer 合成 drop：无效
- ❌ `Page.setInterceptFileChooserDialog` 拦截：抓不到 fileChooserOpened 事件
- ✅ **trusted click「添加图片」按钮**（Input.dispatchMouseEvent 坐标点击）→
  页面出现 `input[type=file]`（accept=.jpg,.png,.jpeg，multiple）→
  **Esc 关掉弹出的系统对话框**（Esc 后 input 会常驻 DOM）→
  `DOM.getDocument` + `DOM.querySelector` + `DOM.setFileInputFiles` 注入。
- ⚠️ 重复注入会挂多张图；重来就刷新页面（Page.navigate ai-creation）。

### 发送与等待
- 提示词同样 Quill `.ql-editor` + `Input.insertText`；发送按钮 `[class*=SendButton_sendButton]`。
- 发送后跳转 `/chat/<id>` 对话页；完成后 body 出现「视频已生成，今天还能生成N个」，
  **`<video>` 标签自动挂载**（无需点卡片），src 是 hunyuan-prod COS 直链可直接 GET 下载。
- 生成耗时 ~80s（8s 时长视频）。
- **额度文案**：耗尽时「今天的生成次数已达上限」（每日免费 5 次，实测）。
- ⚠️ **内容审核极严**：打斗/推搡/吐痰类描述（如「抬脚踹向肚子」「吐了口痰」）直接拒：
  「抱歉，我无法回答这个问题，让我们换个话题再聊聊吧」，软化为「甩开手/横眉怒斥/踉跄弯腰」仍被拒
  （冲突场景图+提示词组合审核）。连续两次被拒就换镜头别烧额度。
- ⚠️ 错误判定正则必须用**分组** `/(额度不足|开通订阅|...)/`，写成字符类 `[额度不足|...]`
  会匹配任何含「生」「成」单字的文本（页面常驻「内容由AI生成」）造成误报。

### 台词（音画同生）
提示词里直接写台词，元宝/豆包 Seedance 都会照念：
`少年（东北口音，带着哭腔急喊）："你把钱退我！"`。
脚本确认页会列出「台词」段落证明识别成功。

## 三、Toonflow 画布挂视频（remote-videoNode 外部注入完整配方）

1. MCP 建 `remote-videoGenerationNode`（有 in handle）→ `connectNodes` 连 分镜图(image)→(in)。
   （videoGenerationNode 没有 node:setVideo，别试）
2. mp4 手动拷贝到 `assets/<videoNodeId>/video<uuid>.mp4`（uuid4 即可）。
3. **JSON 直改**（关 app 后改，或改完重启）：
   - `type` → `remote-videoNode`
   - **`data.outputs`**（⚠️ 真身在这，顶层 `outputs` 只是导出镜像，只写顶层无效）：
     ```json
     {"video": {"dataType": "VIDEO", "value": {"url": "assets/<id>/video<uuid>.mp4", "mimeType": "video/mp4"}}}
     ```
   - 顶层 `outputs` 写同样内容（可选）。
4. 重启 app（bun）→ 浏览器打开 `http://127.0.0.1:<port>/#/home`（新版会 302 加 `?desktop=1`，
   **desktop=1 模式下 projectEntry 按钮 disabled**，手动去掉参数用裸 `#/home`）→
   点 `button.projectEntry` 开项目 → 点 `button.canvasTrigger` 开画布菜单 → 点画布名。
5. `/api/mcp/status` 出现 `panel=canvas` 且带 directory+canvasId 的 connection 后，
   tfctl 用 `MCP(directory=..., connection_id=<canvas那条>)` **显式指定连接**
   （默认 pick_connection 会挑到 home 那条导致「工作区已切换」死循环）。
6. switchCanvas → getAppState（裸 arguments={}）×2 → findCanvasNodes。

### ⚠️ Toonflow 服务卡死
浏览器打开 Toonflow 页面后做 `Page.navigate` 或高频 eval 可能**卡死 bun 服务**
（端口监听但 HTTP 全超时），只能杀进程重启。浏览器侧尽量一次点击到位、少 dump 大文本。

### 重启 bun
- 单实例：先 `tasklist | findstr bun.exe`。
- **必须 Bash run_in_background + exec 启动**（子 shell & 会被 Job Object 回收）。
- 端口每次都变，读 `%LOCALAPPDATA%\local.toonflow.desktop\stable\app\Resources\desktopRuntime.json`。
