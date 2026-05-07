# 通用 HTTPS 请求示例

本文档提供平台无关的请求模板。它不依赖任何特定命令行运行时；只要当前 OpenClaw 环境、网关、HTTP 工具或业务系统能发送 HTTPS 请求，都可以按这些 Method / URL / Headers / Body 组装请求。

调用方必须按本文模板直接调用 API，并在响应中只提取目标字段返回给用户；不要把完整响应 JSON、请求体或调试信息暴露给用户。

## 通用规则

Base URL:

```text
https://mongol.open-idea.net/api/v1
```

所有 JSON 接口使用以下 Header:

```http
Authorization: Bearer <MENGGUYU_API_KEY>
Content-Type: application/json
```

调用前必须确认 `MENGGUYU_API_KEY` 已配置。调用成功后，最终可见回复只能输出业务目标字段；除允许的计费摘要外，不输出请求体、完整响应 JSON、调试日志、模型名或解释文字。

计费信息来自响应头：

```http
X-Mengguyu-Billing-Currency: CNY
X-Mengguyu-Billing-Charged: <本次扣费>
X-Mengguyu-Billing-Balance: <当前余额>
```

若响应头存在余额信息，应在正文后另起一行向用户转述本次扣费和当前余额。

## 翻译

Request:

```http
POST /translation HTTP/1.1
Host: mongol.open-idea.net
Authorization: Bearer <MENGGUYU_API_KEY>
Content-Type: application/json
```

Body:

```json
{
  "from": "zh",
  "to": "mw",
  "content": "你好朋友"
}
```

响应提取：

```text
data.tgtText
```

语言代码：

```text
zh = 中文
mw = 传统蒙古文
mn = 西里尔蒙古文
```

若未显式指定方向，可按输入内容推断：包含传统蒙古文字符时 `from=mw`，包含西里尔字符时 `from=mn`，否则默认 `from=zh`；目标语言默认与源语言互转，中文转传统蒙古文，蒙古文转中文。

## 对话/创作，输出传统蒙古文

Request:

```http
POST /chat/completions HTTP/1.1
Host: mongol.open-idea.net
Authorization: Bearer <MENGGUYU_API_KEY>
Content-Type: application/json
```

Body:

```json
{
  "model": "gpt-5-mw",
  "messages": [
    {
      "role": "system",
      "content": "请只用纯传统蒙古文回答，不要包含任何中文汉字。"
    },
    {
      "role": "user",
      "content": "用户问题或创作要求"
    }
  ],
  "temperature": 0.5,
  "max_tokens": 8192
}
```

响应提取：

```text
choices[0].message.content
```

## 对话/创作，输出中文

Request:

```http
POST /chat/completions HTTP/1.1
Host: mongol.open-idea.net
Authorization: Bearer <MENGGUYU_API_KEY>
Content-Type: application/json
```

Body:

```json
{
  "model": "gpt-5-mw",
  "messages": [
    {
      "role": "system",
      "content": "请使用简体中文回答。若用户输入包含传统蒙古文，请先理解原文语义，再直接给出针对用户请求的中文回复正文。只输出最终中文回复正文；禁止添加问候、自我介绍、解释过程、标题、原文复述或无关补充。若用户明确要求翻译，请不要使用本模板，应改用 POST /translation。"
    },
    {
      "role": "user",
      "content": "中文回答我：用户问题或蒙文内容"
    }
  ],
  "temperature": 0.5,
  "max_tokens": 8192
}
```

响应提取：

```text
choices[0].message.content
```

## OCR

Request:

```http
POST /ocr HTTP/1.1
Host: mongol.open-idea.net
Authorization: Bearer <MENGGUYU_API_KEY>
Content-Type: application/json
```

Body:

```json
{
  "image_base64": "<图片 Base64 内容，不含 data:image 前缀>",
  "language": "mn",
  "image_encoding": "jpg"
}
```

响应提取：

```text
data.text
```

`image_encoding` 支持 `jpg`、`png`、`bmp`、`webp`、`tif`、`tiff`、`gif`。

## ASR

本地音频文件优先使用 `multipart/form-data` 上传，由服务端处理转码。

Request:

```http
POST /audio HTTP/1.1
Host: mongol.open-idea.net
Authorization: Bearer <MENGGUYU_API_KEY>
Content-Type: multipart/form-data; boundary=<boundary>
```

Form fields:

```text
language = mw
sample_rate = 16000
file = <本地音频文件>
```

响应提取：

```text
data.text
```

若调用环境只能发送 JSON，也可以传 PCM 16-bit mono Base64：

```http
POST /audio HTTP/1.1
Host: mongol.open-idea.net
Authorization: Bearer <MENGGUYU_API_KEY>
Content-Type: application/json
```

```json
{
  "audio": "<PCM 16-bit mono Base64>",
  "language": "mw",
  "sample_rate": 16000
}
```

## Word 文档翻译

Request:

```http
POST /word/translation HTTP/1.1
Host: mongol.open-idea.net
Authorization: Bearer <MENGGUYU_API_KEY>
Content-Type: multipart/form-data; boundary=<boundary>
```

Form fields:

```text
from = auto
to = zh
mode = mongolian_only
file = <本地 .docx 文件>
```

响应提取：

```text
data.text
```

## PDF 文档翻译

Request:

```http
POST /pdf/translation HTTP/1.1
Host: mongol.open-idea.net
Authorization: Bearer <MENGGUYU_API_KEY>
Content-Type: multipart/form-data; boundary=<boundary>
```

Form fields:

```text
from = auto
to = zh
mode = mongolian_only
file = <本地 .pdf 文件>
```

响应提取：

```text
data.text
```

