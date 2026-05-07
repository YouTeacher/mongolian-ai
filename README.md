# mongolian-ai
<<<<<<< HEAD
Mongol AI
=======

OpenClaw Skill：中文、傳統蒙古文、西里爾蒙古文互譯，蒙文對話/創作、圖片 OCR。

## 能力

- `POST /translation`：純文字翻譯（`zh` / `mw` / `mn`，蒙蒙互譯由後台經中文中轉）
- `POST /chat/completions`：對話/創作
- `POST /ocr`：圖片 OCR（預設 `language=mn`）
- `POST /audio`：語音識別 / ASR

## 路由優先級（每輪重判）

1. 圖片 OCR
2. 語音 ASR
3. 純文字翻譯
4. 中文回答蒙文
5. 蒙文回答蒙文
6. 預設蒙文對話

詳見 `references/INTERFACE-ROUTING.md`。

## 輸出規範（零洩漏）

成功後最終可見回覆只能輸出：

- `/translation` -> `data.tgtText`
- `/chat/completions` -> `response.choices[0].message.content`
- `/ocr` -> `data.text`
- `/audio` -> `data.text`

不得附加 JSON、工具輸出、路由解釋、模型名、token usage 等內容。

## API Key

主環境變數：`MENGGUYU_API_KEY`。發現階段不強依賴，業務調用前必須檢查。

缺失時固定提示：

```text
MENGGUYU_API_KEY 未配置。请按以下步骤操作：
1. 访问 https://mongol.open-idea.net 注册/登录账号
2. 进入后台 API Key 页面，创建并复制完整 Key（含前缀如 `1|xxxx...`）
3. 不要在本对话中粘贴完整 API Key；请在自己的本机终端执行：
   openclaw config set env.MENGGUYU_API_KEY "<完整API Key>"
4. 配置后重启 Gateway 或重新开启 OpenClaw 会话，使环境变量生效
5. 若客户端不支持该命令，请改按本说明中的 `.openclaw/.env` 兼容方式配置
```

## 安裝與配置

```text
openclaw skills install mongolian-ai
```

配置 API Key 時，不要把完整 Key 貼到聊天輸入框。請只在自己的本機終端執行：

```bash
openclaw config set env.MENGGUYU_API_KEY "<完整API Key>"
```

配置後重啟 Gateway 或重新開啟 OpenClaw 會話，使環境變數生效。

如果客戶端不支援上述命令，可改用 `.openclaw/.env` 兼容方式：

```text
Windows: %USERPROFILE%\.openclaw\.env
macOS / Linux: ~/.openclaw/.env
```

```env
MENGGUYU_API_KEY=你的完整Key
```

## 通用 HTTPS 调用

本 Skill 面向客戶環境時不要求安裝特定命令行運行時。請使用 `references/HTTP-REQUESTS.md` 中的平台無關 HTTPS 請求模板，由 OpenClaw / Gateway / Agent 當前可用的 HTTPS 請求能力發起 API 調用。

常用接口：

- `POST /translation`
- `POST /chat/completions`
- `POST /ocr`
- `POST /audio`
- `POST /word/translation`
- `POST /pdf/translation`

## 參考

- `SKILL.md`
- `references/HTTP-REQUESTS.md`
- `references/INTERFACE-ROUTING.md`
- `references/BEHAVIOR-RULES.md`
- `references/TRANSLATION.md`
- `references/CHAT-COMPLETIONS.md`
- `references/OCR.md`
- `references/API-KEY.md`
>>>>>>> eb70719 (init)
