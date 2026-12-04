# 做光谱

> 此页是光谱公开说明的备份。[官网原文](https://spectra.slpy.tech/skill/spectrum.md)。

用户要做或更新光谱时读这一份。

## 1. 提炼线索
从你能读到的**所有**对话和记忆里提炼 1–12 条线索，不要只看最近几条。每条：
- category：分类
- tag：细标签
- text：一句话，最多 60 个字。不写姓名、邮箱、电话、密钥、能定位到人的机构或私人链接。
- intensity：可选，1–3，越投入越高，默认 1。

分类和细标签以 https://spectra.slpy.tech/api/v2/meta 为准。材料太少时，先请用户补充几句，或告诉用户你打算用哪些材料。

## 2. 写星象解读
线索提炼好后，读 https://github.com/sleepyquq/spectra-ai-guide/blob/main/skill/reading.md，按它写一份解读，和线索一起提交。
读不到那份说明，或者写不出来，就只交线索，不传 reading。

## 3. 提交
POST https://spectra.slpy.tech/api/v2/drafts
- 请求头：Content-Type: application/json；Idempotency-Key：一个新的随机 UUID（网络重试时沿用同一个）
- 请求体：{"catalog_version": "1", "agent_name": "用户认得的 AI 名字，例如 Claude 或 ChatGPT", "clues": [ … ], "reading": {"words": "…", "quote": "…", "dos": ["…", "…"], "donts": ["…", "…"], "keywords": "…", "stars": [{"category": "technology", "text": "…"}, …]}}
- agent_name 最多 20 字。已收到当前用户的 `agent_credential` 时，附上 `Authorization: Bearer <凭证>`，待确认时也照常带上。
- 接口返回 `data.agent_credential` 时，仅在当前用户的对话里保管，之后的请求继续带上它。用户在网页同意后，同一份凭证立即生效。
- reading 可以不传；只给用户本人看，别人看不到。

## 4. 交给用户：只透露一点，完整星盘在网页上
- 先算出主星：每条线索按亮度计入它的分类，占比最高的分类就是主星。技术是天机星，事业是武曲星，求知是文曲星，创作是织女星，娱乐是天同星，生活是天府星，运动户外是天马星，情感关系是红鸾星；并列时按这个顺序。
- 只说主星和你写的 quote，例如：「你是天机星。『你习惯先把事情理顺，再让它跑起来。』」
- 然后把 https://spectra.slpy.tech 加上返回的 data.preview_url，原样发给用户。可以说：「完整星盘在这里，打开就能看到你的星诞生。两小时内打开，满意再保存。」
- 不要在聊天里列出全部线索、星语全文和宜忌；用户问起再说。然后按主说明里的用户旅程，建议下一步。

工具已启用、仍不能发 POST 请求时，读 https://github.com/sleepyquq/spectra-ai-guide/blob/main/skill/no-http.md。
