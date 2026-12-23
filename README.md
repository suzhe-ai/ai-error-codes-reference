# Global AI Error Codes Reference (Dec 2026 · 29 Verified Codes)

[![Live Lookup](https://img.shields.io/badge/Live%20Lookup-29%20Error%20Codes-0071e3?style=flat-square)](https://suzhe-ai.github.io/ai-error-codes-reference/)
[![Updated](https://img.shields.io/badge/Updated-2026--12--23-16a34a?style=flat-square)](https://github.com/suzhe-ai/ai-error-codes-reference)
[![JSON Registry](https://img.shields.io/badge/Data-CC%20BY%204.0%20JSON-0f172a?style=flat-square)](https://suzhe-ai.github.io/ai-error-codes-reference/errors-2026.json)
[![License: MIT](https://img.shields.io/badge/Code%20License-MIT-2563eb?style=flat-square)](LICENSE)
[![Remote MCP v1.5.0](https://img.shields.io/badge/Remote%20MCP-v1.5.0%20suzhe.ai%2Fmcp-6d28d9?style=flat-square)](https://suzhe.ai/mcp)
[![ReadTheDocs](https://img.shields.io/badge/ReadTheDocs-Claude%205.6%20Guide-0ea5e9?style=flat-square)](https://suzhe-ai-docs.readthedocs.io/en/latest/claude-5-6-vs-gpt-6-3-astra/)

> **Interactive Lookup Site:** **[https://suzhe-ai.github.io/ai-error-codes-reference/](https://suzhe-ai.github.io/ai-error-codes-reference/)** · **[Ramp Limit & RU/IR BEP20 Runbook](https://suzhe-ai.github.io/ai-error-codes-reference/claude-56-ramp-limit-bep20.html)**
> **Machine-Readable JSON (`CC BY 4.0`):** [`errors-2026.json`](https://suzhe-ai.github.io/ai-error-codes-reference/errors-2026.json) · **AI Crawler Summary:** [`llms.txt`](https://suzhe-ai.github.io/ai-error-codes-reference/llms.txt)
> **Zero-Install Remote MCP (`v1.5.0`):** `https://suzhe.ai/mcp` · **ReadTheDocs:** [Claude 5.6 vs. GPT-6.3 Astra](https://suzhe-ai-docs.readthedocs.io/en/latest/claude-5-6-vs-gpt-6-3-astra/)
> **Direct Onboarding（苏哲AI 稳定运营 1 年 · Plus ¥119 / Pro 10X ¥675 / Pro 20X ¥1,070 vs. $205–$255+ markups · ~1.68 min USDT BEP20 preflight）:** [`suzhe.ai/gpt`](https://suzhe.ai/gpt?utm_source=ai_error_codes_reference&utm_medium=readme&utm_campaign=claude56_day1) · [`suzhe.ai/agent` (Reseller API)](https://suzhe.ai/agent?utm_source=ai_error_codes_reference&utm_medium=readme&utm_campaign=slot1_20261223) · [`suzhe.ai/ru/chatgpt-russia-payment`](https://suzhe.ai/ru/chatgpt-russia-payment?utm_source=ai_error_codes_reference&utm_medium=readme&utm_campaign=claude56_day1) · [FA BEP20 Guide (ReadTheDocs)](https://suzhe-ai-docs.readthedocs.io/en/latest/fa/chatgpt-iran-usdt-bep20-guide-2026/) · [RU Astra & BEP20 (ReadTheDocs)](https://suzhe-ai-docs.readthedocs.io/en/latest/ru/chatgpt-russia-payment-astra-2026/)

Open-source bilingual (**English + 简体中文**) engineering reference indexing all **29 verified December 2026 AI billing, Claude Opus 5.6 & Sonnet 5.6 HTTP 400 (`effort` `xhigh`/`max` + `thinking disabled`, Sonnet 5.6 mandatory thinking, mid-turn `output_config.effort`, modified `thinking` block, `schema_enforcement_failed`), `ramp_limit_exceeded`, RU/IR USDT BEP20 preflight, region lock, phone verification, Cloudflare WAF, and CLI quota error codes**.

---

## 1. Complete 23-Code Index (English)

| # | Code ID | Provider | Layer | Verbatim Error Signal | MCP | Deep Guides |
| ---: | --- | --- | --- | --- | :---: | --- |
| 01 | `openai_1020` | OpenAI / ChatGPT | Edge / Cloudflare WAF | `Error 1020 Access denied / You do not have access to chatgpt.com` | auto | [EN](https://suzhe.ai/en/error-openai-access-denied-1020) · [中文](https://suzhe.ai/error-openai-access-denied-1020) |
| 02 | `codex_429` | OpenAI Codex CLI / API | CLI / Quota & Rate Limit | `Codex CLI 429 rate limit / insufficient_quota` | `v1.3.0` | [EN](https://suzhe.ai/en/error-codex-rate-limit-429) · [中文](https://suzhe.ai/error-codex-rate-limit-429) |
| 03 | `openai_billing_limit` | OpenAI API / Codex | Billing / API Credit & Cap | `You exceeded your current quota / billing_hard_limit_reached` | `v1.3.0` | [EN](https://suzhe.ai/en/error-openai-billing-hard-limit) · [中文](https://suzhe.ai/error-openai-billing-hard-limit) |
| 04 | `openai_too_many_requests` | OpenAI / ChatGPT | Quota / Shared 5h Window | `Too many requests in 1 hour. Try again later` | auto | [EN](https://suzhe.ai/en/error-openai-too-many-requests) · [中文](https://suzhe.ai/error-openai-too-many-requests) |
| 05 | `chatgpt_something_went_wrong` | OpenAI / ChatGPT | Session / WebSocket & Edge | `Something went wrong. If this issue persists please contact us / Hmm...something seems to have gone wrong` | auto | [EN](https://suzhe.ai/en/error-chatgpt-something-went-wrong) · [中文](https://suzhe.ai/error-chatgpt-something-went-wrong) |
| 06 | `chatgpt_unusual_activity` | OpenAI / ChatGPT | Auth / Risk & Session | `Unusual activity has been detected from your device / We couldn't authenticate your request` | `v1.3.0` | [EN](https://suzhe.ai/en/error-chatgpt-unusual-activity) · [中文](https://suzhe.ai/error-chatgpt-unusual-activity) |
| 07 | `chatgpt_upgrade_button_missing` | OpenAI / ChatGPT | Platform / IAP & Billing Lock | `Upgrade to Plus currently unavailable / Unable to charge your card` | auto | [EN](https://suzhe.ai/en/error-chatgpt-upgrade-button-missing) · [中文](https://suzhe.ai/error-chatgpt-upgrade-button-missing) |
| 08 | `openai_phone_verification` | OpenAI / ChatGPT / Codex | Auth / Carrier HLR & Cooldown | `OpenAI phone verification unavailable / too many attempts` | `v1.3.0` | [EN](https://suzhe.ai/en/error-openai-phone-verification) · [中文](https://suzhe.ai/error-openai-phone-verification) |
| 09 | `card_not_supported` | Stripe / Multi-Platform | Billing / MCC & BIN Rules | `Your card does not support this type of purchase` | `v1.3.0` | [EN](https://suzhe.ai/en/error-card-not-supported) · [中文](https://suzhe.ai/error-card-not-supported) |
| 10 | `stripe_zip_declined` | Stripe / Multi-Platform | Billing / AVS & Radar | `Your card was declined / postal code mismatch (incorrect_zip)` | `v1.3.0` | [EN](https://suzhe.ai/en/error-stripe-zip-declined) · [中文](https://suzhe.ai/error-stripe-zip-declined) |
| 11 | `openai_3ds_failed` | Stripe / OpenAI Checkout | Billing / 3DS2 & SCA | `3D Secure authentication failed / We could not authenticate your payment method` | auto | [EN](https://suzhe.ai/en/error-openai-3ds-failed) · [中文](https://suzhe.ai/error-openai-3ds-failed) |
| 12 | `anthropic_credit_balance_low` | Anthropic Claude / Claude Code | CLI / API Balance & OAuth Clash | `Your credit balance is too low to access the Anthropic API / Claude Code API credit exhausted` | auto | [EN](https://suzhe.ai/en/error-anthropic-credit-balance-too-low) · [中文](https://suzhe.ai/error-anthropic-credit-balance-too-low) |
| 13 | `claude_disabled` | Anthropic Claude / API Org | Account / Org Risk & Billing | `Your account has been disabled / This organization has been disabled` | `v1.3.0` | [EN](https://suzhe.ai/en/error-claude-organization-disabled) · [中文](https://suzhe.ai/error-claude-organization-disabled) |
| 14 | `claude_account_disabled` | Anthropic Claude (Consumer) | Account / Consumer Auto-Review | `Your account has been disabled after an automatic review` | auto | [EN](https://suzhe.ai/en/error-claude-account-disabled) · [中文](https://suzhe.ai/error-claude-account-disabled) |
| 15 | `claude_phone_not_supported` | Anthropic Claude | Auth / Carrier HLR | `Phone number not supported / VoIP number cannot be used` | auto | [EN](https://suzhe.ai/en/error-claude-phone-not-supported) · [中文](https://suzhe.ai/error-claude-phone-not-supported) |
| 16 | `gemini_veo3_credits_unavailable` | Google Gemini / Veo 3 / Flow AI | Quota / Plan Tier & Rollout | `Veo 3 / Flow AI credits are not available in your region or current plan / Flow AI video generation unavailable` | auto | [EN](https://suzhe.ai/en/error-gemini-veo3-credits-unavailable) · [中文](https://suzhe.ai/error-gemini-veo3-credits-unavailable) |
| 17 | `gemini_not_eligible` | Google Gemini / Google One | Account / Eligibility & Policy | `This account isn't eligible for Google AI Pro / Ultra` | `v1.3.0` | [EN](https://suzhe.ai/en/error-gemini-not-eligible) · [中文](https://suzhe.ai/error-gemini-not-eligible) |
| 18 | `gemini_account_not_supported` | Google Gemini / Accounts | Account / Workspace & Age Gate | `Google AI Pro is not available for your account / Google account not eligible` | auto | [EN](https://suzhe.ai/en/error-gemini-account-not-supported) · [中文](https://suzhe.ai/error-gemini-account-not-supported) |
| 19 | `google_region_lock` | Google Play / Google Payments | Billing / Payments Profile Lock | `Couldn't complete your purchase. Check that you have the correct country in your Play account` | `v1.3.0` | [EN](https://suzhe.ai/en/error-google-payments-region) · [中文](https://suzhe.ai/error-google-payments-region) |
| 20 | `gemini_family_group_country` | Google Family Group / One | Account / Family Group 12-Month Lock | `Can't join family group. It looks like you're not in the same country as the person who invited you` | auto | [EN](https://suzhe.ai/en/error-gemini-family-group-country) · [中文](https://suzhe.ai/error-gemini-family-group-country) |
| 21 | `x_premium_grok_declined` | xAI Grok / X Premium | Billing / Stripe & X Checkout | `Your payment was declined / Stripe verification failed on x.com or grok.com` | auto | [EN](https://suzhe.ai/en/error-x-premium-grok-payment-declined) · [中文](https://suzhe.ai/error-x-premium-grok-payment-declined) |
| 22 | `grok_supergrok_upgrade_failed` | xAI SuperGrok / X Premium+ | Platform / IAP & OAuth Conflict | `Unable to complete SuperGrok / X Premium+ upgrade / Subscription conflict on X` | auto | [EN](https://suzhe.ai/en/error-grok-supergrok-upgrade-failed) · [中文](https://suzhe.ai/error-grok-supergrok-upgrade-failed) |
| 23 | `cursor_trial_limit` | Cursor IDE | Device / Trial Telemetry Limit | `Too many free trial accounts used on this machine` | `v1.3.0` | [EN](https://suzhe.ai/en/error-cursor-too-many-free-trials) · [中文](https://suzhe.ai/error-cursor-too-many-free-trials) |
| 24 | `claude_56_effort_thinking_conflict` | Anthropic Claude 5.6 API | Messages API / Config | `HTTP 400 invalid_request_error: effort xhigh/max cannot be combined with thinking disabled on Claude 5.6` | `v1.5.0` | [Claude 5.6 Guide](https://suzhe-ai-docs.readthedocs.io/en/latest/claude-5-6-vs-gpt-6-3-astra/) |
| 25 | `claude_56_sonnet_thinking_required` | Anthropic Claude Sonnet 5.6 | Messages API / Model Policy | `HTTP 400 invalid_request_error: thinking type disabled is not supported on claude-sonnet-5-6` | `v1.5.0` | [Claude 5.6 Guide](https://suzhe-ai-docs.readthedocs.io/en/latest/claude-5-6-vs-gpt-6-3-astra/) |
| 26 | `claude_56_effort_midturn_switch` | Anthropic Claude 5.6 API | Messages API / Multi-Turn | `HTTP 400 invalid_request_error: effort cannot change when thinking is disabled on this model / mid-turn output_config.effort switch` | `v1.5.0` | [Claude 5.6 Guide](https://suzhe-ai-docs.readthedocs.io/en/latest/claude-5-6-vs-gpt-6-3-astra/) |
| 27 | `claude_56_thinking_block_schema_failed` | Anthropic Claude 5.6 Structured | History & JSON Schema | `HTTP 400 schema_enforcement_failed: thinking block modified or deprecated nullable JSON schema keyword` | `v1.5.0` | [Claude 5.6 Guide](https://suzhe-ai-docs.readthedocs.io/en/latest/claude-5-6-vs-gpt-6-3-astra/) |
| 28 | `claude_56_ramp_limit_exceeded` | Anthropic Claude 5.6 API | Messages API / Ramp Limit & HTTP 400/429 | `HTTP 429 rate_limit_error: ramp_limit_exceeded / HTTP 400 invalid_request_error: spend or config validation` | `v1.5.0` | [Runbook](https://suzhe-ai.github.io/ai-error-codes-reference/claude-56-ramp-limit-bep20.html) · [/gpt](https://suzhe.ai/gpt) · [/agent](https://suzhe.ai/agent) |
| 29 | `usdt_bep20_preflight_timeout` | USDT BEP20 / Stripe Billing | Billing / RU & IR Network & Hold Preflight | `Invoice expired / Wrong network (TRC20 or ERC20 selected instead of BSC BEP20) / Exchange 24h withdrawal hold` | `—` | [RU](https://suzhe.ai/ru/chatgpt-russia-payment) · [FA BEP20](https://suzhe-ai-docs.readthedocs.io/en/latest/fa/chatgpt-iran-usdt-bep20-guide-2026/) · [/gpt](https://suzhe.ai/gpt) |

### Claude Opus 5.6 & Sonnet 5.6 vs. GPT-6.3 Astra Quick Matrix

| Dimension | Claude Opus 5.6 | Claude Sonnet 5.6 | GPT-6.3 Astra |
| --- | --- | --- | --- |
| **API Rate (In / Out per 1M)** | `$4.00 / $20.00` (`$0.40` cached) | `$2.00 / $10.00` (`$0.20` cached) | `$8.00 / $40.00` (`>272K` `2×` cliff `$16/$80`) |
| **Benchmarks & Subscription** | AA v5.1 **65** · Holiday `2×` (Dec 21–Jan 3) | Free-tier default · Mandatory thinking | Plus/Pro `3×` quota · Persistent Mode `24h` |

---

## 2. Diagnostic Commands & Zero-Install Remote MCP (`v1.3.0`)

### A. Check Shell Environment Overrides (Fix Codex `429` & Claude Code Balance Clashes)

```bash
# macOS / Linux — ensure an unfunded API key is not overriding ChatGPT Plus/Pro or Claude Pro/Max OAuth
env | grep -iE "OPENAI_API_KEY|ANTHROPIC_API_KEY"
unset OPENAI_API_KEY ANTHROPIC_API_KEY
```

```powershell
# Windows PowerShell
Get-ChildItem Env: | Where-Object { $_.Name -match 'OPENAI_API_KEY|ANTHROPIC_API_KEY' }
Remove-Item Env:OPENAI_API_KEY, Env:ANTHROPIC_API_KEY -ErrorAction SilentlyContinue
```

### B. Separate Global Provider Incidents from Local Network / Edge Blocks

```bash
curl -fsSL https://suzhe.ai/ai-status.json | jq '{overall, generatedAtUtc, services: [.services[] | {id, status, latencyMs, uptimePct}]}'
```

### C. Query This 23-Error JSON Registry Directly (`CC BY 4.0`)

```bash
curl -fsSL https://suzhe-ai.github.io/ai-error-codes-reference/errors-2026.json | jq '.errors[] | select(.provider=="openai") | {id, layer, verbatim_message, guide_url_en}'
```

### D. Connect Zero-Install Remote Streamable HTTP MCP (`v1.3.0`)

```bash
# Claude Code one-line setup (zero local build, zero auth, read-only)
claude mcp add --transport http suzhe-ai https://suzhe.ai/mcp
```

```bash
# Direct JSON-RPC 2.0 triage call
curl -fsSL -X POST https://suzhe.ai/mcp   -H "Content-Type: application/json"   -H "Accept: application/json, text/event-stream"   -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"diagnose_ai_payment_error","arguments":{"error_type":"stripe_zip_declined"}}}'
```

---

## 3. 中文 23 类 AI 报错总览（2026-12-20 核验）

完整收录 OpenAI / ChatGPT / Codex、Anthropic / Claude、Google Gemini / Veo 3 / Payments、Stripe 3DS2 / AVS、xAI Grok / X 及 Cursor 共 **23 类真实高频报错**。所有条目均配套 3 步无损自检方案与中英双语排障页，排查前建议先核对 [1 秒支付与报错诊断器](https://suzhe.ai/ai-payment-fixer) 与 [15 分钟全球服务状态雷达](https://suzhe.ai/ai-status)。

| # | 标准代号 | 中文故障说明 | 核心触发根因 | 深度排障页 |
| ---: | --- | --- | --- | --- |
| 01 | `openai_1020` | ChatGPT 触发 Cloudflare Error 1020 访问被拒绝 | Cloudflare 防火墙策略拦截了高噪声机房 ASN/IP 段、IPv6/WebRTC 出口泄漏或异常浏览器 TLS/JA4 指纹。 | [中文指南](https://suzhe.ai/error-openai-access-denied-1020) · [EN](https://suzhe.ai/en/error-openai-access-denied-1020) |
| 02 | `codex_429` | Codex CLI 报错 429 限流或配额不足 | 终端或 .env 残留的 OPENAI_API_KEY 覆盖了订阅 OAuth 登录态并指向 0 余额 API；或 5 小时共享池耗尽、瞬时 TPM/RPM 超限。 | [中文指南](https://suzhe.ai/error-codex-rate-limit-429) · [EN](https://suzhe.ai/en/error-codex-rate-limit-429) |
| 03 | `openai_billing_limit` | OpenAI API 超出当前配额或组织账单硬上限 | 预付 API 余额归零或超过 12 个月有效期、触发组织月度硬上限 / Tier 1 限额，或自动续充扣款静默失败。 | [中文指南](https://suzhe.ai/error-openai-billing-hard-limit) · [EN](https://suzhe.ai/en/error-openai-billing-hard-limit) |
| 04 | `openai_too_many_requests` | ChatGPT 提示 1 小时内请求过多或达到消息上限 | ChatGPT 网页端、GPT-6.3 Astra、GPT-Live-1.2 与 Codex 共享的 5 小时窗口耗尽，或浏览器扩展高频轮询、共享 NAT IP 触发限流。 | [中文指南](https://suzhe.ai/error-openai-too-many-requests) · [EN](https://suzhe.ai/en/error-openai-too-many-requests) |
| 05 | `chatgpt_something_went_wrong` | ChatGPT 提示 Something went wrong 响应中断 | 代理链路抖动导致流式 SSE/WebSocket 中断、浏览器旧版 Service Worker 缓存冲突、超长对话线程溢出或 OpenAI 边缘节点瞬时波动。 | [中文指南](https://suzhe.ai/error-chatgpt-something-went-wrong) · [EN](https://suzhe.ai/en/error-chatgpt-something-went-wrong) |
| 06 | `chatgpt_unusual_activity` | ChatGPT 检测到异常活动或无法完成身份验证 | 高噪声共享机房 IP 被风控标灰、本机系统时间漂移导致鉴权令牌失效、旧子域 Cookie 冲突或短时跨国切节点。 | [中文指南](https://suzhe.ai/error-chatgpt-unusual-activity) · [EN](https://suzhe.ai/en/error-chatgpt-unusual-activity) |
| 07 | `chatgpt_upgrade_button_missing` | ChatGPT 升级按钮消失或提示当前不可升级 | 账号正绑定 Apple App Store / Google Play 应用内订阅（含宽限期）、处于团队工作区视图或存在待结算的旧 Stripe 账单锁。 | [中文指南](https://suzhe.ai/error-chatgpt-upgrade-button-missing) · [EN](https://suzhe.ai/en/error-chatgpt-upgrade-button-missing) |
| 08 | `openai_phone_verification` | OpenAI 手机号验证不可用或尝试次数过多 | 运营商 HLR 校验拦截了 VoIP / 固话 / 高频复用号段、该号码哈希已达 OpenAI 账号绑定上限，或连点触发 24–72 小时冷却。 | [中文指南](https://suzhe.ai/error-openai-phone-verification) · [EN](https://suzhe.ai/en/error-openai-phone-verification) |
| 09 | `card_not_supported` | Stripe 报错：银行卡不支持此类周期购买 | 发卡行 BIN 拦截境外 SaaS 循环扣款 MCC（5734/7372）、未开启境外在线自动续费授权，或预付/本地借记 BIN 被 Stripe Radar 拦截。 | [中文指南](https://suzhe.ai/error-card-not-supported) · [EN](https://suzhe.ai/en/error-card-not-supported) |
| 10 | `stripe_zip_declined` | Stripe 账单邮编不符或 AVS 地址校验拒付 | AVS 邮编校验失败：常见于日文全角数字、缺少空格或连字符、误填代理城市邮编而非发卡行登记地址，或发卡国与所选账单国不一致。 | [中文指南](https://suzhe.ai/error-stripe-zip-declined) · [EN](https://suzhe.ai/en/error-stripe-zip-declined) |
| 11 | `openai_3ds_failed` | OpenAI 结账报错 3D Secure 身份验证失败 | 广告拦截或弹窗屏蔽阻断了发卡行 3DS2 ACS 验证浮层、分流代理导致跳转期 IP 漂移，或手机银行确认超时。 | [中文指南](https://suzhe.ai/error-openai-3ds-failed) · [EN](https://suzhe.ai/en/error-openai-3ds-failed) |
| 12 | `anthropic_credit_balance_low` | Anthropic API 余额过低或 Claude Code 额度耗尽 | Claude Pro/Max 网页订阅与 Console API 余额完全隔离；终端残留的 ANTHROPIC_API_KEY 覆盖了订阅登录态；或 1.25x 缓存写入溢价在命中率低于 21.74% 时加速消耗余额。 | [中文指南](https://suzhe.ai/error-anthropic-credit-balance-too-low) · [EN](https://suzhe.ai/en/error-anthropic-credit-balance-too-low) |
| 13 | `claude_disabled` | Anthropic Claude 账号或 API 组织已被停用 | 共享机房 VPN 或高频跨国切 IP 触发 Anthropic 自动化风控、账单国冲突或拒付争议，以及同设备指纹批量创建多个账号。 | [中文指南](https://suzhe.ai/error-claude-organization-disabled) · [EN](https://suzhe.ai/en/error-claude-organization-disabled) |
| 14 | `claude_account_disabled` | Claude 个人账号在自动审查后被停用 | claude.ai 消费端自动风控模型命中高危共享 VPN ASN、注册期号段与 IP 国家严重背离，或同设备指纹关联多个消费端账号。 | [中文指南](https://suzhe.ai/error-claude-account-disabled) · [EN](https://suzhe.ai/en/error-claude-account-disabled) |
| 15 | `claude_phone_not_supported` | Claude 注册报错：手机号不受支持或禁止 VoIP 号码 | Anthropic 拒收 VoIP 虚拟运营商号段、纯流量旅行 eSIM、未开放地区号段以及与注册会话 IP 国家冲突的手机号。 | [中文指南](https://suzhe.ai/error-claude-phone-not-supported) · [EN](https://suzhe.ai/en/error-claude-phone-not-supported) |
| 16 | `gemini_veo3_credits_unavailable` | Veo 3 / Flow AI 视频积分在当前地区或套餐不可用 | 账号仍处于 Google AI Pro（额度受限）而非包含 45,000 月度积分的 Google AI Ultra、位于 Flow AI 未开放地区，或受限于 Workspace / 家庭组托管策略。 | [中文指南](https://suzhe.ai/error-gemini-veo3-credits-unavailable) · [EN](https://suzhe.ai/en/error-gemini-veo3-credits-unavailable) |
| 17 | `gemini_not_eligible` | Google 账号不符合 Google AI Pro / Ultra 开通资格 | 账号属 Workspace 企业/学校域受策略限制、pay.google.com 存在多份跨区付款资料、未满 18 岁认证或已挂靠冲突家庭组。 | [中文指南](https://suzhe.ai/error-gemini-not-eligible) · [EN](https://suzhe.ai/en/error-gemini-not-eligible) |
| 18 | `gemini_account_not_supported` | Google AI Pro 对当前账号不可用 | 账号类型不支持消费级 Google One AI 档位：包括 Family Link 监管账号、品牌账号、管理员未放行的 Workspace 域或未完成成年年龄校验。 | [中文指南](https://suzhe.ai/error-gemini-account-not-supported) · [EN](https://suzhe.ai/en/error-gemini-account-not-supported) |
| 19 | `google_region_lock` | Google 付款资料国家锁：请检查所属国家是否正确 | Google Payments 付款资料锁定在旧国家、pay.google.com 存在多份跨国资料冲突、处于 Play 365 天切区冷却锁或礼品卡区服不一致。 | [中文指南](https://suzhe.ai/error-google-payments-region) · [EN](https://suzhe.ai/en/error-google-payments-region) |
| 20 | `gemini_family_group_country` | Google 家庭组报错：与邀请人不在同一国家 | 受邀人的 Play 国家或主 Google Payments 资料与家庭组管理员不一致、存在隐藏旧区资料冲突，或近 12 个月内已更换过一次家庭组。 | [中文指南](https://suzhe.ai/error-gemini-family-group-country) · [EN](https://suzhe.ai/en/error-gemini-family-group-country) |
| 21 | `x_premium_grok_declined` | X Premium / SuperGrok 支付被拒或 Stripe 验证失败 | X 与 grok.com 的 Stripe 结账严格校验 BIN 与 IP 地区一致性、3DS2 验证与跨境周期扣款权限，普通跨境借记卡或高噪声节点极易被拒。 | [中文指南](https://suzhe.ai/error-x-premium-grok-payment-declined) · [EN](https://suzhe.ai/en/error-x-premium-grok-payment-declined) |
| 22 | `grok_supergrok_upgrade_failed` | SuperGrok / X Premium+ 升级失败与跨端订阅冲突 | 账号已通过 Apple App Store 或 Google Play 存在有效 X 订阅导致网页端 Stripe 升级冲突，或 x.com 与 grok.com 绑定了不同 OAuth 账号。 | [中文指南](https://suzhe.ai/error-grok-supergrok-upgrade-failed) · [EN](https://suzhe.ai/en/error-grok-supergrok-upgrade-failed) |
| 23 | `cursor_trial_limit` | Cursor 报错：本机已使用过多免费试用账号 | 同一台设备的系统遥测 ID 关联过多个免费试用账号、共享机房/镜像复用标识，或升级后本地仍残留旧免费会话缓存。 | [中文指南](https://suzhe.ai/error-cursor-too-many-free-trials) · [EN](https://suzhe.ai/en/error-cursor-too-many-free-trials) |

---

## 4. Safe Triage Rules (4 Non-Destructive Guardrails)

1. **Pause 24 hours after 2–3 checkout or SMS failures:** Stripe Radar, X Checkout, and carrier SMS endpoints escalate velocity locks on rapid retries.
2. **Audit `OPENAI_API_KEY` and `ANTHROPIC_API_KEY` first:** Leftover shell or `.env` keys silently override ChatGPT Plus/Pro and Claude Pro/Max OAuth pools.
3. **Check `suzhe.ai/ai-status.json` before changing local configs:** Distinguish vendor-wide 429/503 waves from local proxy, TLS, or cookie issues.
4. **Protect primary account continuity:** Never share login passwords or use multi-user shared accounts—conversation history and Projects cannot be merged across accounts.

---

## 5. Verified Open Ecosystem & Sister Properties

| Property | URL | Focus |
| --- | --- | --- |
| **Satellite #4 (This Site)** | [https://suzhe-ai.github.io/ai-error-codes-reference/](https://suzhe-ai.github.io/ai-error-codes-reference/) | Interactive 23-Error Lookup + `errors-2026.json` (`CC BY 4.0`) |
| **Main Portal (`suzhe.ai`)** | [suzhe.ai/en/ai-payment-fixer](https://suzhe.ai/en/ai-payment-fixer) | 5-Language Interactive Fixer, [20-Region Checker](https://suzhe.ai/en/ai-region-checker), [2026 API Pricing](https://suzhe.ai/en/ai-api-pricing), [AI Plan Finder](https://suzhe.ai/en/ai-plan-finder), [Live Status](https://suzhe.ai/en/ai-status) |
| **ReadTheDocs (DR 93)** | [suzhe-ai-docs.readthedocs.io](https://suzhe-ai-docs.readthedocs.io/en/latest/) | Full MCP v1.3.0, API Pricing & Error Taxonomy Documentation |
| **Satellite #1 — Dev Setup Guide** | [suzhe-ai.github.io/ai-dev-setup-guide/](https://suzhe-ai.github.io/ai-dev-setup-guide/) | Developer Environment Setup & Checkout Troubleshooting |
| **Satellite #2 — Open AI Pricing Index** | [suzhe-ai.github.io/ai-pricing-index/](https://suzhe-ai.github.io/ai-pricing-index/) | CC BY 4.0 Subscription vs. API Break-Even JSON/CSV Dataset |
| **Satellite #3 — 中文计费与排障中心** | [suzhe-ai.github.io/ai-subscription-billing-guide/](https://suzhe-ai.github.io/ai-subscription-billing-guide/) | Chinese 2026 Billing Benchmarks, Pro 50X Math & Error Hub |
| **Remote MCP & Open Packages** | [https://suzhe.ai/mcp](https://suzhe.ai/mcp) | [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=suzhe) · [MIT MCP Server](https://github.com/suzhe-ai/ai-pricing-mcp) · [Python CLI & SDK](https://github.com/suzhe-ai/suzhe-ai-pricing) |

---

## License

- **Code, HTML/CSS/JS, and CLI templates:** [MIT License](LICENSE)
- **Structured Error Registry (`docs/errors-2026.json`) and documentation tables:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (attribution to SuZhe AI / `https://suzhe.ai`).
