## 场景一：这个模型不行，换一个

**人物**：阿杰，后端工程师，正在分析一个超大型代码库。

**情境**：

阿杰当前用的是 Claude Sonnet，分析了二十几轮后，Agent 开始"失忆"——前面已经确认过的包结构，Agent 又从头问了一遍。

阿杰意识到：这个代码库太大了，Claude 的 200K 窗口不够装下全部上下文。

他输入 `/model`。列表显示：

```
- claude-sonnet-4-6  (200K)  ← 当前
- gemini-2.5-pro     (1M)
- gpt-4o             (128K)
```

他切到 Gemini 2.5 Pro。系统提示："已切换，下轮生效。当前历史长度（180K）在新模型窗口内。"

下一轮，Agent 看着同样的上下文，但 Gemini 的 1M 窗口让它能装下整个代码库的摘要。Agent 不再失忆，分析连贯了起来。

阿杰不需要关掉 NeoCode 重来，上下文无缝衔接到新模型。

**Provider 切换的价值：不同任务需要不同工具，切换应该像换台一样简单。**

---

## 场景二：公司的模型，公司的数据

**人物**：小林，SRE，在金融机构工作，代码不能出内网。

**情境**：

小林的公司部署了自研的 LLM，通过内部 API 提供服务。她不能接 OpenAI 或 Gemini——合规不允许。

她在 NeoCode 的配置里加了：

```yaml
providers:
  corp-llm:
    type: openai_compatible
    base_url: https://llm.corp.internal/v1
    api_key: ${CORP_API_KEY}
```

重启 NeoCode，`/provider` 列表里出现了 `corp-llm (自定义)`。

她切过去，开始工作。Agent 的能力弱一点（公司模型没有 Claude 强），但她的代码从来没离开过公司内网。

对她来说，这是唯一的选择。没有这个自定义 Provider 支持，NeoCode 对她就是不可用的。

**自定义 Provider 的价值：让企业用户在合规边界内，依然能用上 AI 辅助。**

---

## 场景三：IDE 插件连上了本地 Gateway

**人物**：大伟，算法工程师，想让 VS Code 直接调用 NeoCode。

**情境**：

大伟写了一个 VS Code 插件，想在编辑器里选中一段代码，右键"用 NeoCode 解释"。

他不想重写一套 AI 调用逻辑——他已经在 NeoCode 里配置好了 provider、skills、权限规则。他只需要 VS Code 能调用 NeoCode 的能力。

他看了 Gateway 的文档，发现只需要发一个 HTTP POST：

```json
POST /rpc
{
  "jsonrpc": "2.0",
  "method": "gateway.run",
  "params": {
    "session_id": "xxx",
    "message": "解释这段代码"
  }
}
```

Gateway 自动处理 provider 调用、工具执行、权限审批。大伟的插件只需要展示返回的流式文本。

他甚至不用管 Gateway 有没有启动——插件尝试直连，连不上就按文档说的自动拉起。

**Gateway 的价值：让第三方开发者复用 NeoCode 的全套能力，而不是只拿到一个裸模型接口。**

---

## 场景四：Agent 能查公司知识库了

**人物**：老周，架构师，团队内部有一个技术文档检索系统。

**情境**：

老周想查一个三年前的架构决策记录。文档存在公司内部的 Confluence 里，NeoCode 原生工具够不着。

但团队有一个 MCP server，封装了内部文档检索接口。老周在配置里加了：

```yaml
mcpServers:
  corp-docs:
    command: npx
    args: ["-y", "@corp/mcp-docs-server"]
```

NeoCode 启动时连上了这个 server，多了一个工具 `corp-docs_search`。

老周问 Agent："三年前我们为什么放弃 Kafka 改用 RabbitMQ？"

Agent 调用了 `corp-docs_search`，查到当时的 ADR（Architecture Decision Record），把结论摘要给了老周。

老周不用去 Confluence 里翻标签、搜关键词。Agent 替他做了。

**MCP 的价值：NeoCode 不是封闭花园，它可以接入组织已有的工具链。**

---

## 场景五：Agent 说做完了，真的吗？

**人物**：小林，SRE，被 Agent 的"假完成"骗过一次。

**情境**：

小林让 Agent 修复一个配置加载的 bug。Agent 改了代码，回复："已修复配置加载逻辑，现在可以正确处理缺失的字段。"

小林信了，直接拿去部署。结果线上还是报错——Agent 改了逻辑，但测试没跑完，有一个边界情况漏了。

从那以后，小林开了自动验收。Agent 每次说"完成"后，系统会自动跑预设的检查：

```
[验收] 运行 go test ./internal/config/...
PASS
[验收] 运行 go build ./...
PASS
[验收] 运行 go vet ./...
PASS

✓ 任务验收通过
```

如果测试没通过，Agent 不会拿到"完成"的确认。它会看到测试失败的输出，然后继续修。

小林再也不怕 Agent 的"假完成"了。验收不通过，任务不算完。

**自动验收的价值：Agent 的"我修好了"不能自证，需要客观的检查来背书。**

---

## 场景六：验收失败，谁背锅

**人物**：阿杰，后端工程师，验收失败后需要判断是代码问题还是验收策略问题。

**情境**：

Agent 完成一个功能后，验收运行 `go test ./...`，失败了。

屏幕上不是简单的一句"验收失败"。而是：

```
[验收失败] verifier: go_test
状态：fail
错误：test_timeout

输出：
--- FAIL: TestHeavyLoad (30.01s)
    load_test.go:89: 测试超时
```

阿杰看了一眼，懂了。这个测试本来就需要跑很久，但验收策略里的超时设成了 30 秒。不是 Agent 的代码有问题，是验收策略太严格。

他选择了"修改策略"，把超时改成 120 秒，重新验收。这次过了。

如果系统只告诉他"验收失败"，他可能会让 Agent 去"优化性能"，方向完全错了。

**验收详情展示的价值：失败信息要足够具体，让用户判断是代码问题、策略问题，还是环境问题。**
