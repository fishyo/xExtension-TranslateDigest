# TranslateDigest

FreshRSS 扩展插件，在拉取新文章时对指定订阅源自动执行标题翻译与正文摘要，支持 Google Translate、DeepSeek、通义千问（Qwen）与 Gemini。

## 功能

- 按订阅源分别开启标题翻译或正文摘要，默认跳过与目标语言一致的文本。
- 支持 Google Translate（内置截断摘要）以及 DeepSeek、Qwen、Gemini API。
- 记录 DeepSeek 与 Qwen 的 Token 用量，支持在配置页重置统计。
- 配置保存与统计重置均要求校验 FreshRSS CSRF Token，对外请求显式开启超时与 TLS 证书校验。

## 安装

1. 将本仓库的 `TranslateDigest/` 目录复制到 FreshRSS 的 `extensions/` 目录：

```bash
cp -r TranslateDigest /path/to/FreshRSS/extensions/
```

2. 确保 FreshRSS 运行目录对 `extensions/TranslateDigest` 有可读权限，并已启用 PHP `mbstring` 扩展。
3. 在 FreshRSS 后台进入 **设置 -> 扩展**，启用 `TranslateDigest`。

## 配置

在扩展配置页填写以下参数并保存：

- **默认服务**：选择 `Google`、`DeepSeek`、`Qwen` 或 `Gemini`。
- **目标语言**：默认简体中文（`zh`）。
- **API Key 与模型**：使用 LLM 服务时填写对应密钥与模型名，保存时会校验密钥有效性。
- **订阅源开关**：勾选需要翻译标题或生成摘要的订阅源，并按需设置输入截断字符数与摘要字数上限。

## 调试与日志

日志写入 FreshRSS 数据目录日志，可在扩展配置页检查最近一次密钥校验状态与 Token 统计。
