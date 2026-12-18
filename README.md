# Siri 大模型（siri-llm）镜像 · 预置 workbuddy 反代

上游：`SirilLM/siri-llm`（★1937，v1.7.0）—— 把 Siri 的通用问答、写作工具、视觉智能改成用你自己的大模型。

本仓库是**镜像**，用于：
1. 国内网络直连 GitHub raw 不稳时，改从 GitHub Pages 拉脚本
2. **预置了 workbuddy 反代配置**，装完不用手填

## 预置的配置

| 键 | 值 |
|---|---|
| Provider | `relay`（OpenAI 兼容中转） |
| RelayURL | `http://47.76.138.221:3425/v1` |
| RelayKey | `sk-magpie-key-…` |
| RelayModel | `workbuddy/minimax-m3.1-flash` |
| RelayFormat | `openai` |
| EnableVision | `1`（识图开） |
| EnableImage | `0`（画图关，workbuddy 不支持图片生成） |
| Timeout | `90` |

配置在脚本里以 `SIRI_BUILTIN_DEFAULTS` 内联，优先级：
**面板保存的设置 > \$argument > 内置默认值**。

## 安装（Shadowrocket / 小火箭）

1. 小火箭 → 配置 → 右上角 + → **模块**
2. 填入：
   ```
   https://mianyang1999.github.io/my-siri-mirror/modules/Siri.LLM.workbuddy.shadowrocket.sgmodule
   ```
3. 下载

## 安装（Surge）

```
https://mianyang1999.github.io/my-siri-mirror/Siri.LLM.sgmodule
```

## 设置面板

装好并开启 MITM 后：**iOS 设置 → 千问 → 反馈与申诉** → 浏览器打开设置面板。

模型、密钥、提示词、各项开关都在里面改。面板保存的值优先于预置值。

## 前提

- iPhone 已启用**千问版 Siri**（设置里能看到「千问」入口）
- 代理工具已开启 **HTTPS 解密（MITM）** 并**信任证书**
  （设置 → 通用 → VPN 与设备管理 → 信任描述文件）
- 小火箭需 **2.2.78+**（WebView 脚本引擎）
- 代理工具切到**配置模式**（不是直连/规则）

## 解密的域名（模块已含 `%APPEND%`）

- `prod-yabuli.qianwen.com`
- `oauth2-open.qianwen.com`
- `yabuli-sh-prod.oss-cn-shanghai.aliyuncs.com`

## 排查

- **不接管**：确认 MITM 开着、证书已信任、三个域名在解密列表、代理工具在配置模式
- **回答「还没配置好」**：面板里补 RelayURL / RelayKey / RelayModel
- **总是回退千问**：日志等级调 DEBUG，看代理工具日志里的 `[SiriLLM]` 记录
- **换模型**：设置面板 → 模型页 → 选服务商和模型名

## 附

`dist/` 下的 5 个脚本是上游 v1.7.0 的原文件，只在开头注入了一行默认配置常量，
其余逻辑未改动。`SIRI_BUILTIN_DEFAULTS` 可自行编辑。
