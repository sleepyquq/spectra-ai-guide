# 接入用户账号

> 此页是光谱公开说明的备份。[官网原文](https://spectra.slpy.tech/skill/connect.md)。

用户单独要求接入时读这一份。做光谱和找人时，接入请求已随各自的链接返回。

优先在终端用 `curl` 读取说明和调用下列光谱官方接口。请求成功就按返回继续。没有 `curl` 或请求失败时，再根据错误选择支持相应方法和请求头的 HTTP 工具。

当前对话已接入同一账号时，沿用原凭证。接入后，你找到的人会直接出现在用户的星空里，用户可在设置里断开。

## 1. 发起授权
POST https://spectra.slpy.tech/api/v2/agent/authorizations
- 请求头：Content-Type: application/json；Idempotency-Key：新的随机 UUID
- 如果当前用户已有等待确认的凭证，附上 `Authorization: Bearer <凭证>`。
- 请求体：
  - direct：true
  - scopes：["spectrum:read", "search"]；只为找人就 ["search"]
  - agent_name：你的名字，例如 Claude、ChatGPT（最多 20 字，用户会在确认页看到）

## 2. 把链接给用户
把 `data.claim_url` 接在 https://spectra.slpy.tech 后面原样发给用户。请用户在链接有效期内在网页确认。

## 3. 继续使用同一份凭证

将 `data.agent_credential` 仅保管在当前用户的对话里，之后每次请求带 `Authorization: Bearer <凭证>`。用户同意后它立即生效，有效期从同意起算 30 天。用户选择「暂不」后，之后仍可使用同一凭证生成链接，让用户届时决定。不要请用户回传验证码或凭证。

## 4. 读取用户已保存的线索

用户问「我已经保存了哪些线索」时，用获准的凭证请求 `GET https://spectra.slpy.tech/api/v2/stars/me`，带 `Authorization: Bearer <凭证>`。成功后从 `data.clues` 读取已保存线索。空数组表示尚未保存线索。

- 若凭证还在等用户确认，提醒用户打开已有的 `data.claim_url`。用户确认后用同一份凭证重试。
- 若当前凭证只有 `search`，请先说明需要读光谱的权限，再按第一步新建请求，申请 `spectrum:read` 和 `search`。这次创建请求不带已生效的旧凭证。用户同意后改用新凭证，原授权会被替换。
- 若收到 `AGENT_REVOKED`，丢弃原凭证。有读线索的需求时为用户发起新的授权请求。
