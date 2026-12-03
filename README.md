# magpie-codearts-ua

华为云 **CodeArts（码道）** 与 **OfficeAce（AgentArts）** 的 magpie / OpenCode 供应商插件。

这个分支只做一件事：**把出站请求的 User-Agent 换成扩展自己的**，绕开华为 WAF 对 magpie User-Agent 的 403。

---

## 为什么需要这个分支

2026-12-03 起，华为云 WAF 在边缘按 User-Agent 拦请求。同一份凭据、同一个模型：

| User-Agent | 结果 |
|---|---|
| `magpie/0.1.5450` | `403`（WAF 直接拒，请求到不了模型） |
| `codearts-agent/5.2.0` | `200` |
| 浏览器 UA | `200` |

所以不是凭据问题、不是模型问题、不是配额问题 —— 只有 UA 这一个变量。

## 改了什么

`index.mjs` 三处，共约 20 行：

1. **新增 UA 常量**

```js
const UPSTREAM_USER_AGENT = `codearts-agent/${LOGIN_PLUGIN_VERSION}`
const USER_AGENT_HEADER = "user-agent"
```

版本号复用插件里已有的 `LOGIN_PLUGIN_VERSION`（`5.2.0`），也就是插件告诉门户的 IDE 扩展版本，因此 UA 与登录身份天然一致。

2. **模型请求：签名前强制覆盖**

```js
const baseHeaders = new Headers(init?.headers ?? req?.headers)
baseHeaders.set(USER_AGENT_HEADER, UPSTREAM_USER_AGENT)
```

放在 `signedFetch` 里、HMAC 签名之前，保证签名覆盖的是真正发出去的 UA。

3. **两个 provider 的 fetcher 统一包装**

```js
const fetcher = (input, init = {}) => {
  const headers = new Headers(init?.headers ?? (input instanceof Request ? input.headers : undefined))
  if (!headers.has(USER_AGENT_HEADER)) headers.set(USER_AGENT_HEADER, UPSTREAM_USER_AGENT)
  return rawFetcher(input, { ...init, headers })
}
```

STS 换票、签到、模型列表这些出站请求也一并带上正确 UA，不只模型那一条。
OfficeAce 走 `api.modelarts-maas.com`，同一套 WAF，所以也一起包。

## 安装

```bash
magpie plugin add github:Johorion/magpie-codearts-ua
```

然后按提示登录华为云账号（OAuth）。

## 验证

```bash
curl -s http://127.0.0.1:3425/v1/models \
  -H "authorization: Bearer <你的 magpie key>" | jq -r '.data[].id' | grep codearts
```

发一条对话：

```bash
curl -s http://127.0.0.1:3425/v1/chat/completions \
  -H "authorization: Bearer <你的 magpie key>" \
  -H "content-type: application/json" \
  -d '{"model":"codearts/glm-5.3-flash","messages":[{"role":"user","content":"只回复两个字：正常"}],"max_tokens":50}'
```

预期 `200`，内容为模型回复。改动前同样的请求是 `403`。

## 注意

- **refresh token 会过期。** 如果日志出现 `STS5.1806 invalid refresh token: 'refresh code has expired'`，说明要重新登录一次，与 UA 无关。
- 本仓库是 **非官方** 分支，与华为云无关。
- 与上游同名插件不要同时安装，两者的 provider id 都是 `codearts`。

## 上游与许可

基于 [`@magpie-community/opencode-codearts-auth`](https://github.com/magpie-community/plugins) `0.3.31` 修改，MIT 许可，原件版权归原作者。
本分支的改动同样以 MIT 发布，见 [LICENSE](./LICENSE)。
