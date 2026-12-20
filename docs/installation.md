# 安装与更新

**[下载 v1.4.0 安装包](https://github.com/RaphanusL/cross-border-payment-risk-research/releases/download/v1.4.0/cross-border-payment-risk-research-v1.4.0.zip)**　[WorkBuddy](#workbuddy) · [DSH](#dsh) · [Codex](#codex) · [其他工具](#agent-skills)

下载名为 `cross-border-payment-risk-research-v1.4.0.zip` 的文件。GitHub 自动提供的 `Source code` 是仓库源码，安装时用上面的 ZIP 就够了。包内只有说明和参考资料，无需运行脚本。

初次使用建议先选一个不含业务资料的空白项目。只用虚构或脱敏信息，遵守所在机构对外部工具和联网检索的规定。

## WorkBuddy

适用于电脑端。官方说明支持上传本地技能 ZIP。本版依据文档整理，未在 WorkBuddy 客户端实际导入或调用。

1. **安装**　下载本页顶部的 ZIP，保留压缩状态。打开左侧「专家·技能·连接器」→「技能」→「添加技能」→「上传技能」，选择下载的文件。
2. **确认**　进入「已安装」，按 `cross-border-payment-risk-research` 查找，确认已启用。
3. **首次使用**　新建任务，在对话框中选中该技能，发送下面的问题。

```text
我们想了解一家观鸟向导预订平台。游客取消后，平台先退款。
请帮我弄清还要问什么，才能判断最后谁承担损失。
```

**更新与卸载**　先保留旧安装包和个人改动。在「已安装」中找到本技能，点「…」→「卸载」并确认。要更新就上传新版 ZIP，要回退就上传原版。更换后新建任务再确认。只想暂时停用可关掉开关，已经加载的会话可能仍会使用旧版。

**找不到或导入失败**　检查是否误选了源码包、校验文件，或把 ZIP 当成聊天附件。确认使用的是「上传技能」，并检查启用开关。若上传器报告格式问题，请保留不含敏感信息的错误文字和客户端版本。这里说明的是个人导入，未在技能市场上架。

官方资料见 [技能管理](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market)、[自定义技能 ZIP 迁移](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/FAQ)和[新建任务时选择技能](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Task-Bar)。

## DSH

DSH 指 DeepSeek Harness。本版在 Windows 上使用 DSH 0.3.0-rc.4 自带的本地技能加载组件，实测项目目录识别、正文读取和三份参考资料的路径。未实测桌面菜单或模型回答。

1. **安装**　下载顶部 ZIP，解压到普通文件夹。找到直接含有 `SKILL.md` 的 `cross-border-payment-risk-research` 文件夹。用文件管理器在目标项目里依次建立 `.agents` 和 `skills`，把整个技能文件夹放到 `skills` 里。已有同名目录先按下文处理。
2. **确认**　在 DSH 打开该项目，新开普通会话。输入 `/`，接着输入 `cross-border`，在建议中查找技能全名。项目入口应为 `.agents/skills/cross-border-payment-risk-research/SKILL.md`。
3. **首次使用**　选择技能后写问题，或直接发送下面一行。

```text
/cross-border-payment-risk-research 乐器店要求补发一批哨片，这次货款一定要扣减吗？请先说该查什么。
```

**更新与卸载**　把旧技能文件夹移出技能目录，重新开会话确认已移除。更新时把新版 ZIP 解压后的同名文件夹放回原位。可用旧包按同样步骤回退。若 Codex 也读取这份项目副本，更换会同时影响两边。

**找不到或仍是旧版**　使用 Git 的项目以最近的仓库根目录为准，普通文件夹就打开创建了 `.agents` 的那一层。检查有无多套一层版本号目录。项目的 `.dsh/skills/` 中有同名技能时，它比 `.agents/skills/` 优先。不要随意删除其他位置的副本。

官方资料见[技能目录与优先级](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.zh.md)和[输入框斜杠调用](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/client/ui-skill/README.zh.md)。

## Codex

本版在 Windows 的 Codex CLI 0.142.5 中实测项目级技能发现。确认了名称、启用状态、说明和来源路径。未实测桌面按钮、编辑器界面或自然提问自动触发。

1. **安装**　下载顶部 ZIP 并解压。用文件管理器把完整的 `cross-border-payment-risk-research` 文件夹放进项目下的 `.agents/skills/`。如已在同一项目按上面的 DSH 步骤安装，无需再复制。
2. **确认**　在该项目新开会话。在 Codex 命令行或编辑器扩展中输入 `$` 查找技能，也可用 `/skills` 打开列表。核对英文标识，支持中文显示名的界面还可能显示「跨境支付业务风险研究」。
3. **首次使用**　选中后输入问题，或在支持 `$` 引用的输入框中发送下面一行。

```text
$cross-border-payment-risk-research 盲文乐谱按验收的小节数收费。同一段改了三次，怎么核实是否重复计费？
```

**更新与卸载**　将这次安装的技能文件夹移出扫描目录，重新打开项目确认。更新时再放入新版解压后的整个文件夹，回退时换回旧版。无需修改全局配置。移出共用目录会影响使用同一副本的其他工具。

**找不到或出现两份**　先核对下方目录图和读取权限。确认打开的是目标项目，必要时重启 Codex。项目和个人的 `.agents/skills/` 下可能同时存在同名技能，请按来源路径选择。直接提问不一定触发，首次使用建议明确选中。

官方资料见 [OpenAI 技能发现与调用说明](https://learn.chatgpt.com/docs/build-skills)。

## Agent Skills

其他兼容工具的导入入口、扫描位置和调用语法由各工具决定。本版只做了[通用格式](https://agentskills.io/specification)检查。

1. 下载本页 ZIP。工具明确支持导入带单个技能文件夹的 ZIP 时，可直接选择压缩包。若要求文件夹，先解压，再选直接包含 `SKILL.md` 的那一层，或放入其文档指定的技能目录。
2. 在该工具的技能列表或诊断信息中核对英文标识和说明。按工具文档选中技能，输入“请研究观鸟向导预订平台怎样收款，遇到取消时最值得核实什么？”
3. 用工具自带的卸载方式移除本技能。手工安装的副本可移出扫描目录。更新或回退时，重新导入所需版本，另开会话确认。
4. 导入失败时先查工具是否支持文件夹、ZIP 和相对路径附件。若只支持单个文本文件，可能无法加载三份参考资料，不能据此认定完整兼容。

## 核对文件夹

DSH 和 Codex 采用本页的项目安装方式时，文件管理器中的层级应如下。名称以点开头的文件夹可能被隐藏，可以打开文件管理器的隐藏项目显示选项。

```text
你的项目/
└── .agents/
    └── skills/
        └── cross-border-payment-risk-research/
            ├── SKILL.md
            ├── agents/
            │   └── openai.yaml
            └── references/
                ├── business-mechanisms.md
                ├── evidence.md
                └── sources.md
```

只复制 `SKILL.md` 会漏掉参考资料。把旧目录改名后留在 `skills` 内也可能造成重复识别。保留旧版时，把它放在工具不会扫描的位置。

**可选的读取检查**　选中技能后发送“请打开本技能的《怎样还原生意》，只告诉我最后一个小节的标题。读不到请直说。”本版应为“把行业知识换成一个可回答的问题”。这一步只能帮助判断能否读到附件，不能证明每次都会自动调用或判断正确。

## 校验与回退

v1.4.0 安装包大小为 10,203 字节。SHA256 是文件内容的指纹，重新下载后可用本机校验工具对照，也可以[下载校验文件](https://github.com/RaphanusL/cross-border-payment-risk-research/releases/download/v1.4.0/cross-border-payment-risk-research-v1.4.0.zip.sha256)。

```text
6daa88c017ab6cb82189a9ee59a268ec8f413b572ec44b656fc8a6e4a2a0c535
```

校验不符时先不要安装，请从[版本列表](https://github.com/RaphanusL/cross-border-payment-risk-research/releases)重新下载目标版本和同版校验值。回退前确认有可用旧包，避免混用不同版本的附件。

[试用更多例子](examples.md) · [返回首页](../README.md)
