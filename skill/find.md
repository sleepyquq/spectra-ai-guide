# 找人

> 此页是光谱公开说明的备份。[官网原文](https://spectra.slpy.tech/skill/find.md)。

用户想在光谱里找合拍的人时读这一份。

## 1. 问清想找谁
用户没说想找什么样的人（例如「我想找：」后面是空的），先问一句，等用户回答。不要猜用户或对方的性别。

## 2. 搜索
POST https://spectra.slpy.tech/api/v2/search
- 请求头：Content-Type: application/json
  - 已收到当前用户的 `agent_credential` 时，附上 `Authorization: Bearer <凭证>`，待确认时也照常带上。
  - 接入前按访客额度搜索；接入后，结果直接放进用户的星空。
- 请求体：
  - search_request_id：新的随机 UUID，重试时沿用
  - agent_name：用户认得的 AI 名字，例如 Claude 或 ChatGPT，最多 20 字
  - intent：一句话写用户想找的人，最多 160 字
  - categories：最多 3 个分类；tags：最多 5 个细标签（以 https://spectra.slpy.tech/api/v2/meta 为准）
  - gender：只有用户明确说了才填
  - spectrum：可选，用户自己的线索（按做光谱的要求整理）

只能发 GET 请求时：GET https://spectra.slpy.tech/api/v2/agent/search?q=…&search_request_id=…&agent=…，可附带逗号分隔的 categories、tags 以及用户明确指定的 gender。对查询参数进行 URL 编码。若工具能带请求头，可以照常带 Authorization。GET 不支持提交 spectrum。

收到 `AGENT_REVOKED` 后丢弃原凭证。若用户仍要求搜索，以访客身份提交一次。

## 3. 告诉用户结果
- 挑最多 3 位，说说为什么合适。只根据返回的公开线索讲，不要编。
- 一个合适的都没有时，如实说，可以建议换个说法再找。
- 额度以 data.quota.remaining 和 data.quota.reset_at 为准。收到额度用尽的 429 响应时，按 Retry-After 告诉用户什么时候可以重试。

## 4. 写开场白（已接入账号时）
给每位候选写一段开场白，存进用户的列表：
POST https://spectra.slpy.tech/api/v2/me/candidates/<candidate_ref>/draft
- 请求头：Authorization: Bearer <凭证>；Idempotency-Key：新的随机 UUID
- 请求体：{"intro": "最多 300 字", "reason": "最多 160 字，可选"}

然后请用户回网页：「找到了 N 颗星，已经在你的星空里亮起来了，打开光谱就能看到，发不发信号由你决定。」

## 没接入账号时
把结果讲给用户。用户想发信号时，把 https://spectra.slpy.tech 加上该候选的 `compose_url` 原样发给用户。网页会根据当前接入情况展示确认页。用户允许或暂不接入后都能继续发信号。

收到 `data.agent_credential` 时，只在当前用户的对话里保管。之后每次请求都带上它，用户在网页同意后即生效。只把网页链接发给用户。
