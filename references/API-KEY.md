# API Key 配置

如果用户说 **"配置蒙语API" 或 "蒙语API"**，区分两层：

## 对用户可见（简洁）

- 如用户还没有 Key，先告知获取路径：访问 `https://mongol.open-idea.net` 注册/登录账号。
- 登录后进入后台 API Key 页面，创建并复制完整 Key。
- 明确提醒：**不要把完整 API Key 粘贴到聊天输入框**。
- 引导用户只在自己的本机终端执行配置命令，替换其中的 `<完整API Key>`（含前缀，如 `1|xxxx...`）。

## 客户本机配置（对用户可见）

1. 简易配置（OpenClaw）：

   ```bash
   openclaw config set env.MENGGUYU_API_KEY "<完整API Key>"
   ```

   该命令会写入 OpenClaw 配置的 `env.MENGGUYU_API_KEY`，Gateway 启动/重启后会将其作为环境变量注入运行时。

2. 配置完成后重启 OpenClaw Gateway 或重新开启 OpenClaw 会话，使环境变量生效。

3. QClaw / 兼容客户端说明：

   公开资料能确认 OpenClaw 支持 `openclaw config set <path> <value>` 与 `env` 配置块；未确认所有 QClaw 版本都完整兼容该命令。如果用户所在环境提示 `openclaw` 命令不存在、`config set` 不可用，或 QClaw 未注入该配置，改用下面的兼容方式。

4. 兼容方式（更安全但稍麻烦）：手动写入 OpenClaw 全局环境文件。

   - Windows：`%USERPROFILE%\.openclaw\.env`
   - macOS / Linux：`~/.openclaw/.env`

   ```env
   MENGGUYU_API_KEY=<完整API Key>
   ```

   配置完成后同样需要重启 Gateway 或重新开启会话。

## 程序调用前检查

1. **不得使用 `openclaw config get` 核对密钥**：该命令输出会被 OpenClaw **自动脱敏**，无法与原始 Key 逐字比对（见下文「OpenClaw 环境变量获取注意事项」）。

2. **检查变量是否已注入**：

   OpenClaw 运行时注入的 `MENGGUYU_API_KEY` 为真实值，不会脱敏。调用方应使用当前平台提供的环境变量读取能力确认该变量存在且非空，但不得打印、记录或向用户回显完整 Key。

   - 变量存在且非空 → 继续调用接口
   - 变量为空 / 未配置 → 引导用户在本机终端执行 `openclaw config set env.MENGGUYU_API_KEY "<完整API Key>"`，重启 Gateway 后再试；若客户端不支持该命令，再使用 `.openclaw/.env` 兼容方式

3. 变量确认非空后，继续执行调用前确认、接口路由与对应 API 请求流程；不得再做密钥明文比对。

如果未检测到 `MENGGUYU_API_KEY`，先引导用户在本机终端运行上方配置命令，不要索取或接收用户在聊天框中发送的完整 API Key，也不要先做业务回答。

本技能不是插件（plugin），不依赖 `plugins.entries.mongolian-ai.apiKey`。  
API Key 只通过环境变量 `MENGGUYU_API_KEY` 配置，忽略 `plugins.entries` 即可。

## 发现阶段与调用阶段

本 Skill 不在 `metadata.openclaw.requires.env` 中声明强依赖 `MENGGUYU_API_KEY`，目的是让技能在未配置 Key 时也能被 OpenClaw 发现和触发。

但这不代表可以跳过 Key。任何业务调用前仍必须检查 `MENGGUYU_API_KEY` 是否存在且非空：

- 已配置：正常调用 `/translation`、`/chat/completions`、`/ocr` 或 `/audio`
- 未配置：先引导用户配置 API Key，不得直接翻译、识别图片文字或凭模型自身能力解读蒙文

## OpenClaw 环境变量获取注意事项

当在 OpenClaw 中调用蒙语 API 时：

1. **不能使用 `openclaw config get`**：OpenClaw 的安全机制在通过 **`openclaw config get`** 输出敏感信息时会**自动脱敏**，你看到的**不是**完整 API Key，因此**既不能**用该命令做密钥核对，**也不能**把其输出拼进 API 请求里。
2. **环境变量可直接访问真实值**：运行时可用的 **`MENGGUYU_API_KEY`** 为**未脱敏的真实密钥**；调用接口、判断「是否已配置」均应**只认环境变量**，不要硬编码到正文。
3. **调用前检查**：先发请求前确认 **`MENGGUYU_API_KEY` 已存在且非空**；未设置时按上文引导用户完成本机终端配置并确保宿主已注入环境变量，勿用空密钥调用。
