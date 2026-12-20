# 跨境支付业务风险研究

**[下载最新版 v1.4.0 · ZIP](https://github.com/RaphanusL/cross-border-payment-risk-research/releases/download/v1.4.0/cross-border-payment-risk-research-v1.4.0.zip)**　[安装说明](docs/installation.md)　[使用示例](docs/examples.md)　[版本记录](CHANGELOG.md)

**先研究生意，再分析风险。** 这是一份中文 AI 技能，供跨境支付、金融科技、风控、反洗钱和业务研究人员使用。只有一个行业名，还没有具体客户、订单或金额，也可以开始定性研究。

比如，一家平台替海外游客预订本地观鸟向导。下雨取消行程，平台先把钱退给游客。谁最终承担损失？如果平台能从向导下期结算中扣回退款，就要追到那笔扣款。如果平台承诺保底，向导仍能拿到报酬，就要看平台垫出了多少钱。**先退款的人，未必是最后承担损失的人。**

## 第一次使用

下载上面的安装包，按所用工具完成安装。无需下载整个仓库或安装开发环境。

| 使用工具 | 如何开始 | 本版核验范围 |
| --- | --- | --- |
| [WorkBuddy](docs/installation.md#workbuddy) | 在「技能」里上传 ZIP，启用后在对话框中选择 | 已核对官方文档，未实机导入 |
| [DSH](docs/installation.md#dsh) | 解压到项目的 `.agents/skills/`，输入 `/` 选择技能 | 本地加载组件已识别并读取正文 |
| [Codex](docs/installation.md#codex) | 解压到项目的 `.agents/skills/`，在命令行或编辑器扩展中输入 `$` 选择 | 本地命令行已识别名称、说明和项目路径 |
| [其他 Agent Skills 工具](docs/installation.md#agent-skills) | 按工具说明导入，保留整个技能文件夹 | 已核对文件结构，未逐一实测 |

选中技能后，可以直接复制这段话。

```text
我们是一家跨境支付机构，正在考虑为二手工程机械出口商提供跨境收款服务。
请先研究这个行业的生意是怎么做的，再分析主要风险、
可以获得哪些信息，以及怎样区分正常经营和异常情况。
```

如果想换一种问法，可以在问题后加一句。

- **主动访谈**　先问我一个最可能改变判断的问题，等我回答后再继续。
- **快速回答**　先别追问。只说现在最值得查的一件事，以及查完能说明什么。
- **深入研究**　查阅公开原文，比较两种经营方式。把行业做法、已知事实和推测分开，说明什么证据会改变判断。

[再试三个例子](docs/examples.md)　乐器配件出口、盲文乐谱转写、向导预订平台。

## 适合拿来查什么

| 工作场景 | 可以请它帮忙梳理的问题 |
| --- | --- |
| 新行业、新业态探索与跨境支付前期调研 | 客户从哪里来？双方怎样成交？买方付钱买的是什么？卖方靠什么获利？ |
| 商户经营模式分析 | 谁能改价、换供应方或取消订单？谁交货或提供服务？钱经过谁，最后归谁？ |
| 风控策略设计前的业务研究 | 哪个环节可能出错或被利用？谁会受损？同一现象还有什么正常解释？ |
| 风险访谈与信息收集 | 谁能看到关键动作？什么记录能验证？两份材料是否抄自同一个来源？ |

重要事实缺失时，技能会引导模型追问。你可以回答“不知道”，说明只能看到哪类材料，或更正上一轮的说法。再请它指出哪些判断仍成立、哪些应该撤回。

## 使用边界

- 只提供脱敏描述。技能不内置任何机构的牌照、合作方或通道配置，也不假定能读取你没有提供的内部数据。
- 研究结果用于讨论，不能代替具体司法辖区的法律和监管研究，也不作客户准入、拒绝或交易放行决定。
- 模型可能遗漏风险，也可能把约定当作执行结果。涉及资金时，请独立核对谁发起、谁收到、抵了哪笔款。
- 输出受模型能力、联网条件、工具权限及信息质量影响。多轮虚构案例的评阅结果不能用来推算真实业务准确率。

## 反馈与版本

通过 [GitHub Issues](https://github.com/RaphanusL/cross-border-payment-risk-research/issues) 提交匿名化反馈，可写明版本、工具、虚构情境、预期和实际差异。**Issues 公开可见，请勿提交真实客户资料、交易记录、账户、合同、密钥或含敏感信息的截图。**

每版通过 [GitHub Releases](https://github.com/RaphanusL/cross-border-payment-risk-research/releases) 和对应标签留存。更新或回退请按[安装说明](docs/installation.md)更换完整版本。研究、测试和评阅材料不随安装包分发。

## English

A Chinese-language Agent Skill for cross-border payment risk research. Start with how a business works, follow delivery and money flows, and identify evidence that could distinguish an ordinary explanation from a potential risk. It supports early research and interviews, including when no transaction data is available.
