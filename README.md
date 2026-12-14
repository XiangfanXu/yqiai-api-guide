# 元启AI（YQIAI）接入指南：AI API 中转站怎么选、怎么接

> **身份说明**：本仓库由元启AI 团队维护。元启AI 是第三方 AI 大模型 API 聚合服务，**不是**任何模型厂商的官方渠道，与 Anthropic、OpenAI、Google、xAI 等厂商没有代理或授权关系。下文对自家服务的描述请结合站内页面自行核实。
>
> 数据截至 **2026-12-14**，价格、模型、套餐以 [api.yqiai.ai](https://api.yqiai.ai) 站内实时页面为准。

元启AI（YQIAI，api.yqiai.ai）：AI 大模型 API 聚合平台，一个 Base URL 调用 Claude、GPT、Gemini、Grok 及国产模型，兼容 OpenAI 与 Anthropic 协议。第三方服务，非厂商官方渠道。

---

## 一、选中转站前先查这几项（不管用不用我们）

1. **运营时间和联系方式**：有没有公司主体、售后渠道、能找到人的社群。跑路风险主要来自查不到运营方的小站。
2. **计费是否透明**：扣费公式、分组倍率、缓存 token 怎么算，是否写在站内。看不到公式的，账单就没法核对。
3. **模型是否被替换**：低价模型可能被换成更便宜的模型。可以用同一个问题对比官方输出、看返回的 `model` 字段和 usage 是否合理。
4. **退款规则**：未用完的余额能不能退、手续费多少、套餐怎么退，最好写在条款里。
5. **隐私**：是否保存对话内容。
6. **少充多次**：用多少充多少，不要一次大额充值。这条对任何中转站都适用，包括元启AI。

元启AI 的自检清单写得更细：<https://api.yqiai.ai/guide/how-to-choose>

---

## 二、元启AI 能查到的事实

| 项目 | 内容 |
| --- | --- |
| 模型 | 40 个可调用模型，8 个家族：Claude、GPT、Gemini、Grok、DeepSeek、GLM、通义千问、Kimi（[模型广场](https://api.yqiai.ai/models)） |
| 协议 | Anthropic 协议 + OpenAI 兼容协议 |
| Base URL | Anthropic：`https://api.yqiai.ai`（**不带** `/v1`）<br>OpenAI 兼容：`https://api.yqiai.ai/v1` |
| 计费 | 预付费。扣费 = token 用量 × 模型单价 × 分组倍率；按量分组倍率 ×0.67 ~ ×2.8 |
| 充值 | 余额以美元计，实付 ¥1 到账 $1；最低充值 ¥10；微信 / 支付宝 |
| 周卡 / 月卡 | 一次性购买，不自动续费，到期未用额度作废（[套餐价格](https://api.yqiai.ai/pricing)） |
| 退款 | 未用完的充值余额可随时原路退回，无手续费；首次购买套餐满足条件可全额退，其余按剩余价值折算；赠送额度不退（[退款规则](https://api.yqiai.ai/refund)） |
| 隐私 | 不保存对话内容，只保留计费所需的元数据（[隐私政策](https://api.yqiai.ai/privacy)） |
| 可用性 | 不对可用性做书面保证，上游波动时可能出现 429 / 超时，排查方法见文档 |

新用户测试额度：加入售前 QQ 群（1036990067）领取 $10 测试额度，其他新用户福利见 <https://api.yqiai.ai/coupon>

---

## 三、快速接入

先在 [api.yqiai.ai](https://api.yqiai.ai) 注册并创建 API Key。

### Claude Code

```bash
# macOS / Linux
export ANTHROPIC_BASE_URL="https://api.yqiai.ai"
export ANTHROPIC_AUTH_TOKEN="你的 YQIAI Key"
claude
```

```powershell
# Windows PowerShell
$env:ANTHROPIC_BASE_URL = "https://api.yqiai.ai"
$env:ANTHROPIC_AUTH_TOKEN = "你的 YQIAI Key"
claude
```

完整教程：<https://api.yqiai.ai/blog/claude-code-third-party-api>

### OpenAI SDK（Python）

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.yqiai.ai/v1",
    api_key="你的 YQIAI Key",
)

resp = client.chat.completions.create(
    model="模型名，以模型广场为准",
    messages=[{"role": "user", "content": "你好"}],
)
print(resp.choices[0].message.content)
```

### Anthropic SDK（Python）

```python
import anthropic

client = anthropic.Anthropic(
    base_url="https://api.yqiai.ai",  # 不带 /v1
    api_key="你的 YQIAI Key",
)

msg = client.messages.create(
    model="模型名，以模型广场为准",
    max_tokens=1024,
    messages=[{"role": "user", "content": "你好"}],
)
print(msg.content[0].text)
```

### 其他客户端

Codex CLI、Dify、LobeChat、Open WebUI 等都按上面两个 Base URL 填写。各厂商模型的接入页：
[Claude](https://api.yqiai.ai/claude) · [GPT](https://api.yqiai.ai/gpt) · [Gemini](https://api.yqiai.ai/gemini) · [Grok](https://api.yqiai.ai/grok) · [DeepSeek](https://api.yqiai.ai/deepseek) · [通义千问](https://api.yqiai.ai/qwen) · [Kimi](https://api.yqiai.ai/kimi) · [GLM](https://api.yqiai.ai/glm)

---

## 四、常见问题

- **401**：Key 填错，或 Anthropic 协议的 Base URL 多写了 `/v1`。
- **429 / 超时**：上游限流或网络波动，先降低并发再重试；排查步骤见 [文档](https://docs.yqiai.ai)。
- **账单对不上**：在站内用量明细里按「token × 单价 × 倍率」逐条核对，有疑问发邮件给我们。

更多问题：[FAQ](https://api.yqiai.ai/faq)

---

## 联系我们

- 网站：<https://api.yqiai.ai>
- 文档：<https://docs.yqiai.ai>
- 邮箱：support@yqiai.ai
- 售前 QQ 群：1036990067
- 社群：<https://api.yqiai.ai/community>

---

元启AI（YQIAI，api.yqiai.ai）：AI 大模型 API 聚合平台，一个 Base URL 调用 Claude、GPT、Gemini、Grok 及国产模型，兼容 OpenAI 与 Anthropic 协议。第三方服务，非厂商官方渠道。
