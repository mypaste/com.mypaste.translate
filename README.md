# 翻译对照

MyPaste extension `com.mypaste.translate` (version `1.7.6`).

把一条外文条目排成沉浸式对照：一行原文、紧跟一行译文，逐段交替并保留换行；点任意单词弹出卡片，含英文/美式音标、词性与常用义，卡片可以朗读单词（系统语音，不联网）。翻译服务在页面顶部切换：**Bilibili Index-Translate**（中英日互译，可选 Index-Nailong 9B / 2B 模型，默认）、**Google 翻译**（支持的语言最多）、**MyMemory**（无需密钥，每天有免费额度）、**DeepSeek**（`deepseek-chat` / `deepseek-reasoner`），以及**OpenAI 兼容**与 **Claude 兼容**服务——后两者的地址与模型就是你填的那一份，可以是官方接口，也可以是任何兼容实现。英文单词的音标与词性来自有道词典的免费接口，不论用哪个服务翻译都会补齐。密钥都由宿主保管：在 MyPaste 的「设置 › 扩展 › 翻译对照」里填写或清除，扩展运行时与页面都拿不到明文，只会由宿主在发往对应地址的请求上补一个头（OpenAI 兼容与 DeepSeek 用 `Authorization: Bearer`，Claude 兼容用 `x-api-key`）；未填写地址或密钥时该服务会直接给出可操作的提示，不会返回空译文。打开页面即自动开始翻译，读到哪里译到哪里；换服务或改目标语言会直接重译，不用再点一次。只把当前段落发往所选服务；原文与译文都不保存，也不改写原条目。按 `Esc` 先关卡片，再关页面。服务、模型与目标语言收在标题右侧的一条选项里，不再占一行工具栏；条目的标题写进正文纸面开头的文档头，翻译进度在底部状态行，页面本身不出现滚动条。

标题右侧的「编辑」把窗口换成左右两栏：左边是可改写的原文，右边是译文；改完点「预览」，页面重新翻译并回到沉浸式排列。打开页面即自动开始翻译，「编辑」里按 `⌘↩` 也能开始。剪切坞里选中条目后按 `Cmd+2` 打开本扩展自己的窗口（`menus[].panelShortcut`，D-1232），条目随窗口一起带过去，页面直接以预览出现；从设置里打开同一页面时没有条目，才以「编辑」开场。

同一个页面也是设置里的一级菜单「翻译对照」（`menus[]`，D-1234）。菜单挂载没有条目，因此以「编辑」打开：左边输入原文、右边看译文，页面本身不出现滚动条；粘贴或输入文字后点「翻译」或按 `⌘↩` 就开始，从那里复制译文会记成一条新的剪贴板条目。菜单声明了 `launcher: true`（D-1267）：没有选中条目时按 `⌘K`，启动器里也能直接打开这一页。页面的文档头、正文纸面与状态行按高亮对比扩展的版式排布：文档名带强调条、选项聚成一条、底部一行状态；预览的阅读列保持左对齐、收在 640px 量度内，原文与译文共用一条左边线，译文的强调条挂在页边而不是缩进正文。

阅读列右侧的页边列着这条原文的**重点词**：从原文里按出现次数与词长排出最强的词，再随机抽一批（默认 7 个），每个词随行给出音标与常用义。点一行与点正文里的单词打开同一张释义卡片；「换一批」从同一篇里另抽一批。词只发给有道词典（`dict.youdao.com`），与点词查卡走同一条宿主中介的请求；中文等非英文原文没有可查的词条，页边保持空着。窗口窄于 900px 时页边收起，把宽度还给正文。

This repository is the independent home of the extension; it started as commit `cd9f491` in the former `zhanghuid/mypaste-code-extensions` monorepo. The published `.mypaste-plugin` archives and marketplace index live in [`mypaste-extensions-catalog`](https://github.com/mypaste/mypaste-extensions-catalog).

The manifest speaks MyPaste plugin protocol v3. Installation, capability mediation, and content-digest verification are performed by the MyPaste desktop host.

## Services

| Service | Host | Directions | Notes |
| --- | --- | --- | --- |
| Bilibili Index-Translate | `index-translate.bilibili.com` | 中 ↔ 英, 中 ↔ 日 | keyless; models `index-nailong-9b` (default) and `index-nailong-2b`; streamed SSE, capped per chunk |
| Google 翻译 | `translate.googleapis.com` | 自动检测，16 种目标语言 | keyless web endpoint; its own dictionary card with phonetics and parts of speech |
| MyMemory | `api.mymemory.translated.net` | 自动检测，16 种目标语言 | keyless free API; queries are cut at 480 bytes and sent paragraph by paragraph; reports an exhausted daily quota |
| DeepSeek | `api.deepseek.com` | 自动检测，16 种目标语言 | models `deepseek-chat` (default) and `deepseek-reasoner`; the API key is a host-held `secret` setting (D-1176), added by the host as `Authorization: Bearer`; one non-streamed completion per paragraph |
| OpenAI 兼容 | 你填写的地址（`configuredHosts: openaiurl`） | 自动检测，16 种目标语言 | any OpenAI Chat Completions implementation; `POST <origin>/v1/chat/completions`; the model comes from the `openaimodel` setting (`gpt-4o-mini` when empty); the address is one origin — `https://…` or a plain `http://host:port` such as a self-hosted gateway; the key is a host-held `secret` bound to that origin, added by the host as `Authorization: Bearer` (D-1185, D-1189) |
| Claude 兼容 | 你填写的地址（`configuredHosts: claudeurl`） | 自动检测，16 种目标语言 | any Anthropic Messages implementation; `POST <origin>/v1/messages` with `anthropic-version: 2023-06-01`; the model comes from the `claudemodel` setting (`claude-sonnet-4-5` when empty); the address is one origin — `https://…` or a plain `http://host:port`; the key is a host-held `secret` bound to that origin, added by the host as `x-api-key` (D-1185, D-1189) |
| 有道词典（词卡） | `dict.youdao.com` | 英文单词 → 音标 / 词性 / 释义 | free `jsonapi_s` endpoint; fills the card in behind whichever service translated the word |

Every service is reached only through the host's `network.outbound` proxy; the runtime never opens a socket. A compatible service's address is a host setting, so the destination list of one invocation is the five declared hosts plus the origins the reader filled in — the host compares each whole origin (scheme, host and port), still refuses any other destination, refuses an https→http redirect, and only sends a key over plain HTTP to an origin the reader typed as `http` itself — the settings row marks it 「http 明文」 (D-1031, D-1189). The chosen service, direction and model are the only state kept, in the package's private storage. Pronunciation uses the page's own `speechSynthesis`, so it sends nothing anywhere.

## Build

```bash
bun install
bun run build          # src/preview.html + src/main.ts → preview.html
bun run typecheck      # tsc
bun run test           # page helpers and manifest
(cd src && go test ./...)
bun run package        # both macOS binaries + dist/*.mypaste-plugin + .sha256
```

The generated `preview.html` and `dist/` are intentionally ignored; edit `src/preview.html` and `src/main.ts` instead.

## Files

- `mypaste.plugin.json`: package identity, capability declaration, the five declared network hosts, the two user-addressed compatible services, and the host-held `secret` settings for their keys.
- `src/preview.html`, `src/main.ts`, `src/text.ts`, `src/bridge.ts`: the surface page.
- `src/cmd/mypaste-translate`: the runtime that speaks the plugin v2 line protocol.
- `src/internal/provider`: the Google, Bilibili, MyMemory, DeepSeek and compatible-service providers behind one closed list, the chat exchange they share, plus the Youdao dictionary that fills a word card.
- `src/internal/host`: this package's side of the host line protocol.

## 致谢

译文来自这些公开服务，按页面顶部的选择请求：Google 翻译（https://translate.googleapis.com）、MyMemory（https://api.mymemory.translated.net）、B 站 Index-Translate（https://index-translate.bilibili.com）、DeepSeek（https://api.deepseek.com）；音标与词性来自有道词典（https://dict.youdao.com）。OpenAI / Claude 兼容服务的地址由你填写。扩展本身不含这些服务的代码。

窗口、主题与剪贴板由 MyPaste 宿主提供：https://github.com/mypaste 。

## License

MIT. See [LICENSE](LICENSE).
