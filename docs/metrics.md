## 指标口径

日志按会话读取：最初的 `rollout-…-<thread>.jsonl` 和经元数据核对的 `rollout-…-<thread>_<segment>.jsonl` 合并为同一会话。后续文件可能从 ordinal 0 开始，也可能通过 `history_base` 指向前一文件的字节位置和 ordinal；仅文件名相似不够。响应按 `response_id` 去重，上下文、缓存和速度使用续写后的读数。2026-10-25 已用 Codex Desktop `0.164.0-alpha.11.1` 的本地日志验证“空的中断首段 → 新段 → 引用前段的续写”这一格式；[App Server 文档](https://learn.chatgpt.com/docs/app-server#turn-events)中的 `thread/tokenUsage/updated` 是通知接口，插件实际读取本地持久化日志。

| 指标 | 计算方式 |
| --- | --- |
| 上下文占用 | 最近一次响应的 `total_tokens` ÷ `model_context_window`。按单次响应计算，**不是**整个对话的累计用量。压缩后显示「刚压缩」，下一次响应后才有新读数。 |
| 额度 | 会话日志里 `token_count.rate_limits` 的最近一次快照。窗口长度、重置时间都来自数据本身（例如 `window_minutes = 10080` 即 7 天），不假定「主窗口 = 5 小时」。显示读数时间；已过重置时间的读数会标明可能失效。**不是实时 API 查询。** 同账号的其他会话读数更新时，也会采用（并标注来源）。历史只在读数来自同一账号、同一额度（limit id 与窗口一致）且时间更晚时才接上；否则历史标为「本会话记录」，另注当前读数来自哪个会话。详情里的「时间进度」是窗口已过去的时间比例，只作时间参照，不是用量目标或服务承诺；窗口信息不全时不显示。 |
| 缓存命中 | 观测值：`cached_input_tokens` ÷ `input_tokens`。日志缺少 `cached_input_tokens` 时显示「未记录」，**不当作 0%**。「近 5 次」先求和再相除，只计入两项都有记录的响应，并写明「近 N 次中 M 次有记录」。 |
| 缓存保留 | 参照规则，不是观测：请求时间取这次响应第一个事件的 `started_at_ms`。GPT-5.6 及以后的模型按 OpenAI 规则至少保留 30 分钟（`prompt_cache_options.ttl`），面板在「保留参考」一行用一根随时间缩短的细条表示，右侧是剩余分钟，下方写「规则推算 · 最短至 HH:MM」；超过这个时长后显示「状态未确认 · 已超过最短保留时长」——日志不记录实际保留多久，缓存可能仍在，也可能已失效。没有公开规则的模型不画这一行，只注明没有公开的最短保留时长。缓存按模型分开：`thread_settings_applied` 换了模型后，下一次请求预计读不到原模型的缓存（未观测到的请求不当作已确定）。 |
| 费用 | 按每次请求记录的未缓存输入、缓存读取、缓存写入和输出量分别估算。会话总额、费用柱和子代理合计都使用同一组逐次计价结果。见下文的费用口径。 |
| 输出速度 | 最近 5 次**有效**响应的 Σ`output_tokens` ÷ Σ用时（加权，不是算术平均），只计入与当前模型、推理强度**和速度档位**相同的响应（`priority` 与 `fast` 合并为同一档），从会话保留的全部样本里找，所以中间夹着很多无计时回复也不影响；柱图画同一设置最近 12 次有效回复，参与平均的 5 次都在图内，虚线就是平均值；按 `response_id` 去重，`token_count` 通知不重复计数。每次响应的用时 = 从上一个响应边界之后第一个 `Reasoning` / `AgentMessage` 的 `started_at_ms`，到本次 `token_usage_record` 的时间戳。包含推理与工具参数的生成；两次响应之间执行工具的等待不计入。这是**日志估算**，不等于模型纯解码速度。当前模型、强度与档位还没有样本时（例如刚切换速度），显示切换前最近一组设置的读数，并写明原模型、强度和档位，并标明「切换前」。 |
| 会话 / git | 会话 ID、模型、推理强度、开始时间、工作目录；git 分支与改动数来自只读的 `git status --porcelain=v2`（带超时，参数列表调用，不经 shell）。 |

## 费用口径

费用等于 (输入 − 读取 − 写入) × 输入价 + 读取 × 缓存读取价 + 写入 × 缓存写入价 + 输出 × 输出价。读取和写入量是整段输入的一部分。输出量已包含推理 tokens。写入量取日志的 `cache_write_input_tokens`，采用 30 分钟写入价格。[CodexBar](https://github.com/steipete/CodexBar)

内置价表在 `server/desk_status/pricing.py`。响应按所属轮次的模型和速度档位取价。`default` 和 `standard` 对应标准档，`priority` 和 `fast` 对应 Fast，`ultrafast` 对应 Ultrafast。采用长上下文费率的模型按单次请求判断，输入超过 272,000 tokens 时，整次请求按长上下文费率计算。价表未收录的型号和档位组合显示为未计价。

[GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra) 支持标准档和 Fast，不支持 Ultrafast。按每百万 tokens 计，标准档短上下文的输入、缓存读取、30 分钟缓存写入和输出分别为 8、0.40、10 和 40 美元，长上下文分别为 16、0.80、20 和 60 美元。Fast 各项费率均为标准档的 2 倍。下次请求的预估输入若超过 272,000 tokens，面板会用长上下文费率估算下一次费用，已完成的请求仍按各自的实际输入量计价。[OpenAI API 价表](https://developers.openai.com/api/docs/pricing)

GPT-6.2 Astra 与 Sol 的 Ultrafast 费用参考值按订阅内额度倍数折算。输入、缓存读写和输出均采用对应的标准 API 价 ×6。该规则用于历史响应和下次请求的缓存估算。GPT-6.2 Astra for Law 采用标准档的公开费率，官方确认该价格至少持续到 2026-12-31。[Codex 官方定价](https://learn.chatgpt.com/docs/pricing?codex-pricing-speed=ultrafast#speed-multipliers) · [OpenAI API 价表](https://developers.openai.com/api/docs/pricing)

缓存用量缺失时，按已记录的缓存用量和剩余的未缓存输入估算，面板会标明假设。输入或输出用量缺失时，金额只包含已记录的部分，面板标明「不完整」。多代理合计中若有线程未计价或用量不全，显示「已计价」。

下次请求的提示长度取本次的输入量加输出量。「若命中」假设原输入按缓存读取价计算，新增部分按输入价计算。「若未命中」则假设整段提示都未从缓存读到。未读到的输入可能按输入价或缓存写入价计费，两者构成估算区间。

费用卡显示美元参考值，额度卡采用会话日志实际记录的订阅额度快照。
