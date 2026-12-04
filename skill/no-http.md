# 不能发请求时

> 此页是光谱公开说明的备份。[官网原文](https://spectra.slpy.tech/skill/no-http.md)。

如果当前模式限制了工具权限，且尚未切换到工作模式，先按主说明提示用户切换，等用户切换后再开始处理。已排除模式权限限制、工具仍无法发 POST 请求时，用下方流程交付光谱预览。

## 能运行代码：做成链接
1. 把做光谱时的 JSON（{"catalog_version": "1", "clues": [ … ]}）用 UTF-8 编码后 gzip 压缩。
2. 再做 base64url 编码，不要补 =。
3. 拼成 https://spectra.slpy.tech/import#d=v1.<编码>，发给用户。d 后面不能超过 3800 个字符，太长就先把线索写短。

## 不能运行代码：让用户粘贴

请用户打开 https://spectra.slpy.tech/import 并粘贴同一份安全 JSON。

如果当前工具连 GET 也无法发出，可以请用户换一个有网页读取或 HTTP 工具的 AI。
