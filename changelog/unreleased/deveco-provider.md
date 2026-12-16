### English

- New experimental provider: Huawei DevEco Code (`deveco`, CN only) via Huawei browser OAuth (loopback or a pasted callback URL). Chat forwards to cn.devecostudio.huawei.com with the DevEco header set, the DevEco request-body normalizations, context-overflow rewriting, a per-account concurrency gate, and an exitSessionQueue slot release after each turn. The model catalog comes from /codeGenie/modelConfig.
- Loopback OAuth callbacks now accept the authorization result as an `application/x-www-form-urlencoded` POST form body, not only as a query string. The DevEco login page posts its callback this way; previously its `tempToken`/`siteId`/`code` were dropped and the login failed with a code mismatch.

### 中文

- 新增实验性提供商：华为 DevEco Code（`deveco`，仅国内），走华为浏览器 OAuth 登录（loopback 或粘贴回调地址）。聊天转发到 cn.devecostudio.huawei.com，带 DevEco 必需 header、请求体改写、上下文溢出改写、每账号并发门，以及每轮结束时的 exitSessionQueue 槽位释放。模型目录来自 /codeGenie/modelConfig。
- loopback OAuth 回调现在也接受以 `application/x-www-form-urlencoded` 表单 POST 提交的授权结果，不再只看 query string。DevEco 的登录页就是用这种表单回调的；此前它的 `tempToken`/`siteId`/`code` 会被丢掉，登录报 code mismatch。
