# OCR `POST /ocr`

用于图片文字识别（默认内蒙语 `mn`）。

## 适用场景

- 用户上传图片、截图、拍照，要求识别文字
- 用户先要识别图片文字，再继续翻译或问答

## 请求体

```json
{
  "image_base64": "<图片Base64，可不带data:image前缀>",
  "language": "mn",
  "image_encoding": "jpg"
}
```

字段说明：

- `image_base64`：必填。支持纯 Base64 或 data URI（如 `data:image/jpeg;base64,...`）。
- `language`：可选，默认 `mn`。识别蒙文时保持 `mn`。
- `image_encoding`：可选，默认 `jpg`。常见值：`jpg`、`png`、`webp`、`bmp`、`tif`、`tiff`、`gif`。

## 响应提取

成功时只提取：

- `data.text`（首选，已解码文本）

可选辅助字段（不直接给用户展示，除非用户要求）：

- `data.lines`
- `data.raw`

## 图片内容来源

由 OpenClaw / Gateway / Agent、上传组件或业务系统读取图片并提供 `image_base64` 与 `image_encoding`。本 Skill 不要求客户电脑安装特定命令行运行时，也不依赖本地辅助工具。

## 输出约束（零泄漏）

- 默认最终可见回复只输出 `data.text` 原文；若响应头包含 `X-Mengguyu-Billing-*`，须在正文后转述本次扣费、当前余额与币种。
- 禁止输出请求体、原始 JSON、签名信息、模型信息、调试日志。
- 若用户要求“先识别再翻译”，流程应为：`/ocr` 提取文本后，再走 `/translation`。

