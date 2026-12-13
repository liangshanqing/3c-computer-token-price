# 真实 Token 价格指数 · 更新日志

## 2026 年 12 月 13 日

- **移动版**　手机端调整导航和图表布局。图 10 可展开全部模型，宽图支持左右滑动。指数及测算口径未变。
- **图 18–21**　11 月样本共 72 款，按版本匹配 53 款，覆盖调用量 96.4%、API 标价支出 99.2%。采用 12 月 13 日可见的 AA 评分回看 11 月底前发布的模型。以当月最高分 367.47 为基准，分差 20、40 分处各平滑过渡 ±5 分。各档调用与支出占比只在已评分样本中计算。未改历史分档。
- **图 26**　按 11 月 Agent 和 Chat 各自的普通输入、缓存读、缓存写、输出占比，分别乘以套餐隐含单价。Fable 5.2 比照 5.1，Claude Pro 按月内可用 7 天估算。GPT-6.2 Sol 和 Astra 分别沿用 6.1 Sol 和 6 Astra 的套餐消耗参数。高阶套餐沿用底稿最近一次同口径测算。
- **图 28**　套餐由 6 款扩至 11 款。新增 GLM-5.3 Flash、Kimi K3.1 Pro、Gemini 4 Neon、Grok 4.7 和 Step 5 Preview。后四款按 11 月套餐价值倍率折算同一任务用量，星号表示估算，未验证测试工具能否直接使用对应套餐。Kimi 按国内旧版 ¥199 套餐，阶跃按 Plus 档。进阶和高阶仅展示有分档参数的 7 款。API 标价另列，覆盖相同的 11 款模型。MiniMax 的套餐见图 25，未匹配到本期 AA 编程评分。纵轴采用 12 月 13 日 AA Coding Agent Index v2.1 的 Max 或 Xhigh 配置，未分档的保留原配置。横轴用 SWE-Atlas-QnA 单次估算费用除以该子测试的通过率。子测试未单列缓存量，以同配置三项评测的合计平均缓存量除以平均输入量估计，剩余输入按普通输入收费。按用满额度计算。子测试与历史样本不同，成本不可直接跨期比较。
- **影响范围**　更新模型分档与订阅成本比较，不改变 11 月全球综合价格。12 月尚未结束。

## 数据来源

- [Artificial Analysis Progress Index](https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index)
- [Coding Agent Index · 逐模型数据](https://artificialanalysis.ai/agents/coding-agents/codex)
- [Coding Agent Index · 评分方法](https://artificialanalysis.ai/methodology/coding-agents-benchmarking)
- [Real API Pricing](https://realapipricing.com/data/site.json)
- [OpenRouter 模型调用量](https://openrouter.ai/rankings)
