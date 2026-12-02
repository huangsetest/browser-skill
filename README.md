# browser-skill

基于 [bsk (browser-skill) CLI](https://github.com/) 0.6.0 的 **WorkBuddy 定制增强版**，把国产 AI 创作平台（即梦 / 元宝 / 豆包）跑通成可复用的自动化配方。

上层规则与安全约束见 [SKILL.md](SKILL.md)。

## 这是什么

- `bsk.exe` 提供浏览器自动化底座：VOM 快照、`@eN` 引用、`--expect` 断言、Agent Window、MCP 通道。
- 本仓库在上层补齐了**实战配方**：把「点哪里、填什么、传哪张图、怎么抓成片」固化成文档，附踩坑记录。

## 目录

| 文件 | 内容 |
|---|---|
| [SKILL.md](SKILL.md) | 主入口：安全规则、工作流、夸克部署要点 |
| [references/jimeng-automation.md](references/jimeng-automation.md) | 即梦 AI：生图、图生视频、会员模型分级、积分、首尾帧挂图、成片 CDN 直下 |
| [references/yuanbao-automation.md](references/yuanbao-automation.md) | 元宝：Quill 编辑器填词、合成 drop 传图、原图抓取、视频生成与额度判定 |
| [references/cooperation.md](references/cooperation.md) | cooperate sync / 上下文与 observation 生命周期 |
| [references/debugging.md](references/debugging.md) | 常见报错与定位手法 |
| [references/tabs-and-profiles.md](references/tabs-and-profiles.md) | 多浏览器实例、Agent Window、tab 借用 |
| [references/native-dialogs.md](references/native-dialogs.md) | 原生弹窗处理 |
| [references/interaction-details.md](references/interaction-details.md) | 点击 / 填词 / 上传的动作细节 |
| [references/screenshots-and-canvas.md](references/screenshots-and-canvas.md) | 截图与画布 |
| [references/files.md](references/files.md) | 上传下载 |
| [references/extraction.md](references/extraction.md) | 结构化提取 |
| [references/step-and-cache.md](references/step-and-cache.md) | step / plan 与缓存 |
| [references/recipes.md](references/recipes.md) | 通用流程模板 |
| [references/proxy-setup.md](references/proxy-setup.md) | 代理打通：PAC 让 Chromium 走本地 xray、报错码诊断、Device Flow 建仓 |
| [references/environment.md](references/environment.md) | 环境与设备 |
| [references/help-and-recovery.md](references/help-and-recovery.md) | 人工介入与故障恢复 |
| [references/video.md](references/video.md) | 录制 |

## 关键结论速查

**即梦视频生成**
- 右上角 `credit-amount-text` 才是积分余额；左上角 `lv-badge` 是等级徽章，别当余额读。
- Seedance 2.5 / 2.5 Flash / 2.0 mini / 2.0 VIP / 2.0 Fast VIP 均为**会员专属**，免费账号点了会弹「升级会员即可解锁」。
- 免费可用：**Seedance 1.0 Fast，10 积分/条（5s），无音频**，且会自动切到「首尾帧」模式。
- 首尾帧只挂**一张**图；挂第二张会把模型切到 2.5 Flash（75 积分）。
- 挂图路径：drop 上传进资产库 → 点「首帧」→ 资产库面板「我上传的」→ 选图。
- 填词技巧：先 `fill` 纯文本，再通过资产库「添加到输入框」追加 chip；带 chip 直接 fill 会 `fill_focus_lost`。
- 生成按钮用 CSS 选择器 `button.submit-button-gLfIe7[data-testid="dreamina.generator.submit"]`（折叠态 class `submit-button-AWJ29W` 不可见）。
- 成片在 CDN `https://v*.vlabvod.com/.../video/tos/...`，`bsk network` 抓 URL 后带 `Referer: https://jimeng.jianying.com/` 直下。

**元宝**
- 提示词要写进「角色（口音/情绪）："台词"」，否则成片没有人物对话。
- 额度判定正则要用**分组**而不是字符类：`/(额度不足|开通订阅|今日额度|已达上限|生成失败|操作过于频繁)/`。

**通用**
- 输入类动作前必须 `bsk sync` 取 `ctx`/`observation_id`，随 `--context/--observation` 传入；observation 单次有效，用完即失效。
- 上传优先用 `--mode drop`（`upload trigger did not activate an input[type=file]` 时最稳）。
- 页面持续重绘时 strict observation 会秒过期 → 缩短动作间隔并重试。

## 环境

- bsk CLI 0.6.0，`bsk doctor` 自检。
- 夸克浏览器 PC 7.5.2（Chromium 144）需带 `--remote-debugging-port` + `--load-extension` 启动，否则 `bsk browsers` 为空。
- daemon 必须在沙箱外常驻（Windows 计划任务 `BskDaemon`），客户端调用前设 `BSK_AUTO_START=0`。

## License

MIT
