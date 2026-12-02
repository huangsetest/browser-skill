# 即梦 AI (jimeng.jianying.com) 自动化

> 实战验证于 2026-12-02 盗墓往事分镜生成。夸克浏览器 + 裸 CDP。

## 前置：夸克调试通道

- 夸克必须带 `--remote-debugging-port=9333` 启动；从自动化会话直接 spawn 会被 Job Object 30 秒回收。
  ✅ 正解：计划任务 `QuarkDebug`（开机自启，带 `--load-extension` 加载 FoxyProxy + BrowserSkill）。
- **bsk 0.6.0 在夸克上 `fill @eN` / `evaluate` 现在完全可用**（2026-12-02 复测：
  百度搜索框、即梦 `div[contenteditable=true].ProseMirror` 提示词框 fill 均成功并校验到实际值）。
  ⚠️ 此前记录的 `shared page control or observation changed` 是 **daemon 僵死 + 扩展未加载**导致，
  不是夸克不兼容。先按 SKILL.md「夸克浏览器」章节自检 daemon / 扩展 / 陈旧状态。
- `evaluate` 需一次性 observation：`bsk sync --json` 取 `observation_id` → 立刻用于 `evaluate`，
  用完必须重新 sync（observation 单次有效）。

### bsk 用法速查（即梦）

```sh
export BSK_AUTO_START=0
bsk open "https://jimeng.jianying.com/ai-tool/generate/" --scope jm
bsk sync --scope jm                      # 取当前 ref 与 observation
bsk fill @e59 --value "提示词内容" --scope jm   # 直接填 tiptap 框
```

兜底（bsk 不通时）用**裸 CDP**（`C:\doubao-bridge\quark_cdp.py` 的 `Tab.eval / send / new_tab`，端口 9336）。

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

---

# 即梦「视频生成」配方（2026-12-02 实测，40 积分跑 4 条）

## 一、积分余额与模型分级（血泪结论）

- **余额位置**：右上角 `credit-amount-text` 元素（如 `40`）；左上角 `lv-badge` 的 **"3" 是等级徽章，不是余额**。
- **免费账号只有非会员模型可用**：
  | 模型 | 是否会员专属 | 消耗/条(5s) | 备注 |
  |---|---|---|---|
  | 即梦 Seedance 2.5 / 2.5 Flash / 2.0 mini | ❌ **会员专属** | 30~95 | 点「生成」弹「升级会员即可解锁」 |
  | 即梦 Seedance 2.0 VIP / 2.0 Fast VIP | ❌ 会员专属 | — | 下拉里带「VIP」标签 |
  | **即梦 Seedance 1.0 Fast** | ✅ **免费可用** | **10 积分** | 首尾帧模式，**无音频** |
- 模型下拉里凡是标了「会员专属 / VIP」的，点了生成都会弹会员窗，别浪费额度。
- 1.0 Fast 默认切到**首尾帧**模式，比例是「自动匹配」→ 跟随首帧图比例（此时 9:16 radio 会被 disable）。

## 二、首尾帧模式挂参考图（Chrome + bsk）

1. 先把图 **drop 上传**到资产库：`bsk upload @eN --file "C:/.../图.jpg" --mode drop`
   （页面**没有 input[type=file]**，只能 drop；`--mode input` 会报 `file_input_not_activated`）
2. 点输入区的 **「首帧」按钮** → 弹出资产库面板（tab「我上传的」）→ 点刚上传的图（`button "文件名.jpg"`）→ 自动设为首帧。
3. `尾帧` 留空即走「首帧续写」。
4. ⚠️ **只挂一张图**：挂第二张会把模型自动切到 2.5 Flash（75 积分），免费积分直接不够。

## 三、填词与提交（bsk 要点）

- 提示词框是 `textarea[aria-label=提示词]`（VOM 里是 `textbox "提示词"`）。
- `bsk fill @ref --value "文本"` **默认先清空**；带图片 chip 时会报 `fill_focus_lost`（光标定位失败）。
  → 正确顺序：**先 fill 纯文本 → 再插图片 chip**（chip 会追加到文本末尾，模型照样认）。
- **生成按钮的 ref 几乎立刻失效**（页面持续重绘 → `action target was removed`）：
  用 CSS 选择器点展开态那个：`button.submit-button-gLfIe7[data-testid="dreamina.generator.submit"]`
  （折叠态那个 class 是 `submit-button-AWJ29W`，不可见，会报 not visible）。
- 点击类动作偶发 `permission_denied: requires a valid control context` → 先 `bsk sync` 取
  `ctx`/`observation_id`，再 `bsk click --context <ctx> --observation <obs> @ref`。

## 四、取回成片

- 视频 CDN：`https://v*.vlabvod.com/.../video/tos/.../?a=4066&...`（带 `lr=display_watermark_aigc`，免费账号有水印）。
- `bsk network --session <id>` 抓请求行里的 mp4 URL → Python `urllib` + `Referer: https://jimeng.jianying.com/` 直下。
- 生成耗时 40~90 秒；VOM 里 `生成中` / `排队中` 消失即完成（再 sleep 3~4s 再抓网络）。

## 五、已知限制

- **1.0 Fast 无音频**：台词写进提示词也不会出声。要「音画同生 + 台词」必须用豆包 Seedance / 元宝混元（即梦要会员）。
- 免费账号成片带「AI生成」水印。
