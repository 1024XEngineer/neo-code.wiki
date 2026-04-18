> 版本：v0.1
> 日期：2026-4-18-a


## 1. 当前支持范围

1. `/provider add` 目前只支持添加自定义 provider，driver 可选：
- `openaicompat`
- `gemini` X 当前仅为占位，实际上还不支持Gemini API
- `anthropic` X 当前仅为占位，实际上还不支持anthropic API
2. 内建 provider（`openai`、`gemini`、`openll`、`qiniu`）是代码内anthropic置的，不能用 `/provider add` 新增。
3. `Name` 不能和内建 provider 重名，否则会报冲突。

## 2. 怎么填写（按表单）

命令入口：

```text
/provider add
```

必填项：

- `Name`
- `Driver`
- `API Key Env`
- `API Key`

按 driver 填写：

1. `openaicompat`
- `Base URL`：可不填（默认 `https://api.openai.com/v1`）
- `API Style`：可不填（默认 `chat_completions`）

通用建议：

- `Discovery Endpoint Path` 默认用 `/models`
- `Discovery Response Profile` 默认按 driver 走
- `API Key Env` 不要填 `PATH` 这类受保护变量名

## 3. 填完后会发生什么

1. 系统会写入：
- `~/.neocode/providers/<name>/provider.yaml`
2. 然后自动切换到这个 provider 并尝试拉取模型。
3. 若模型发现失败，会报 `provider has no available models`。

## 4. 常见失败原因

1. Base URL 填错或网关不通。
2. API Key / API Key Env 不正确。
3. 该 driver 在你的目标服务端并不兼容（尤其是自建网关场景）。
4. `Name` 与内建 provider 重名（如 `openai`、`openll`）。
5. 模型信息获取端口错误
6. 供应商不提供获取模型信息的端口
