# 即梦 AI (jimeng.jianying.com) 自动化

> 实战验证于 2026-12-02 盗墓往事分镜生成。夸克浏览器 + 裸 CDP。

## 前置：夸克调试通道

- 夸克必须带 `--remote-debugging-port=9336` 启动；从自动化会话直接 spawn 会被 Job Object 30 秒回收。
  ✅ 正解：放进常驻后台任务 `exec "C:\Program Files\Quark\quark.exe" --remote-debugging-port=9336`（任务存活期间夸克存活）。
- bsk 0.6.0 在夸克上 `fill @eN` / `evaluate` 会报 `shared page control or observation changed`（连败 35 次）→ **用裸 CDP**（`quark_cdp.py` 的 `Tab.eval / send / new_tab`）。

## 页面结构（generate/?type=image）

| 元素 | 定位 |
|---|---|
| 提示词输入框 | `div[contenteditable=true].ProseMirror`（tiptap，同豆包） |
| 提交按钮 | `button[data-testid="dreamina.generator.submit"]` |
| 比例/分辨率按钮 | 文本含 `9:16` 与 `K` 的 button（如「9:16 2K」） |
| 参考图上传区 | `div[class*=reference-upload]`（输入区左下）/ 面板 `div[class*=upload-action]` |
| 生成数量 | `button[aria-label*=选择生成数量]` |
| 任务指示器 | `[class*=task-indicator]`，其内 `img` 即最新成图 |

## 关键技巧

1. **tiptap 填词**：`Input.insertText`、`execCommand('insertText')` 都不可靠 → 用 **DataTransfer paste 事件**
   （focus → selectNodeContents → execCommand('delete') → dispatch ClipboardEvent('paste')），填完校验 `innerText.length>=20`，失败重试。
2. **参考图上传**：页面**不暴露 input[type=file]**（点击上传格子走原生对话框）→ 用**合成 drop**：
   本地图片 → base64 → JS 里 `fetch('data:image/jpeg;base64,...')` → `File` → `DataTransfer` →
   对输入区 dispatch `dragenter/dragover/drop`。成功后出现 `div[class*=reference-item]`（blob: URL）。
   注意：页面 reload 后参考图与比例都会**重置**，每张生成前都要重新检查/设置。
3. **结果抓取**：成图 URL 模板 `~tplv-tb4s082cfz-aigc_resize_mark:0:0.jpeg` = **2K 无压缩原图**（9:16 时 1440×2560）；
   其他 `~tplv-...resize:WxH` 都是缩略模板，且 tplv 参与 URL 签名（改参数 403），**只能抓 aigc_resize_mark**。
   轮询 `[...document.querySelectorAll("img")].filter(i=>i.src.includes("aigc_resize_mark"))`，
   提交前先记录已有集合，只认新增。
4. **节奏**：任务 90~300 秒完成；body text 里的状态词：`生成中` / `排队` / `生成成功，消耗1次免费次数` / `生成失败`。
5. **额度体系**：先扣免费次数（限免 2张/次），免费用完转积分：2K≈8/张、1.5K≈5/张、4K≈11/张（2张/次 = 单价×2）。
   **积分耗尽的表现**：点提交弹出 `CommerceMiniSubscribeModal`（开通会员推销窗），任务不创建。
   左上角 "3|40" 等数字不是余额，别误读；以弹窗为准。
6. **裁剪分辨率的坑**：ratio 是会话级设置，刷新/重开页面回落默认 16:9 —— 每次生成前强制设 9:16 并校验按钮文本。
7. **下载**：带 `Referer: https://jimeng.jianying.com/` 即可直下（签名 URL 有效期内）。

## 已封装脚本（C:\doubao-bridge\）

- `jimeng_batch.py`：批量「设比例→填词→提交→只认新增 aigc→下载」（`python jimeng_batch.py shots.json`）
- `jimeng_gen.py`：单次生成；`_jm_drop2.py`：drop 上传参考图；`_jm_hist_all2.py`：收割生成历史全部原图
- shots.json 格式：`[{"key":"s06","label":"分镜06","prompt":"…"}, …]`
