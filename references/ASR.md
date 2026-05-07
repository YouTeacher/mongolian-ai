# ASR `POST /audio`

用于语音识别，把本地音频或 PCM Base64 转成文本。

## 适用场景

- 用户上传音频、录音、语音文件，要求识别文字
- 用户先要语音转文字，再继续翻译或问答

## 推荐调用

按 [HTTP-REQUESTS.md](./HTTP-REQUESTS.md) 的平台无关模板调用 `POST /audio`。

本地音频文件优先以 `multipart/form-data` 上传到后端，由后端服务器转成 PCM 后调用 ASR。支持 `wav`、`mp3`、`m4a`、`aac`、`ogg`、`flac`、`pcm`。若当前环境已经有 PCM 16-bit mono Base64，也可使用 JSON 请求体直接传 `audio`。

## 请求体

```json
{
  "audio": "<PCM 16-bit mono Base64>",
  "language": "mw",
  "sample_rate": 16000
}
```

字段说明：

- `file`：使用 multipart 上传本地音频文件时必填，字段名为 `file`。
- `audio`：使用 JSON 直传时必填。PCM 16-bit mono 的 Base64 内容。
- `language`：可选，默认 `mw`。
- `sample_rate`：可选，默认 `16000`。支持 `8000`、`16000`、`48000`。

## 响应提取

成功时只提取：

- `data.text`（识别文本）

可选辅助字段（不直接给用户展示，除非用户要求）：

- `data.duration_seconds`
- `data.raw`

## 输出约束（零泄漏）

- 默认最终可见回复只输出 `data.text` 原文；若响应头包含 `X-Mengguyu-Billing-*`，须在正文后转述本次扣费、当前余额与币种。
- 禁止输出请求体、原始 JSON、签名信息、模型信息、调试日志。
- 若用户要求“先识别再翻译”，流程应为：`/audio` 提取文本后，再走 `/translation`。
