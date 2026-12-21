---
layout: default
title: "WorkBuddy 接入 gemini-helium 模型教程：通过 TryAllAPI 配置自定义模型，附高级配置逐项说明"
description: "WorkBuddy 是腾讯云代码助手推出的 AI Agent 办公工具，官方定位是「自主规划并交付多模态复杂任务结果，支持多 Agents 并行工作」。它除了内置模型，也支持在界面里添加自定义模型，接入第三方提供的 OpenAI 兼容接口。"
---

# WorkBuddy 接入 gemini-helium 模型教程：通过 TryAllAPI 配置自定义模型，附高级配置逐项说明

WorkBuddy 是腾讯云代码助手推出的 AI Agent 办公工具，官方定位是「自主规划并交付多模态复杂任务结果，支持多 Agents 并行工作」。它除了内置模型，也支持在界面里添加自定义模型，接入第三方提供的 OpenAI 兼容接口。

gemini-helium 则是 Google 在 2026 年 12 月 18 日发布的新模型。Google 官方博客对它的定位是：一流的智能，兼顾速度与效率，面向高并发业务、并行子智能体和各类复杂日常任务。官方介绍称，Helium 基于 Gemini 4 Hydrogen 改进，在默认思考档位下达到 Hydrogen 的最高智能得分，同时输出 token 减少 40% 以上。

把两者结合起来的思路很简单：在 WorkBuddy 里添加一个自定义模型，通过 TryAllAPI 调用 `gemini-helium`，之后就能在 WorkBuddy 的对话和任务里直接选用它。本文按一张已经填好的 WorkBuddy「编辑模型」截图，把每一项怎么填、高级配置为什么这样勾，逐项讲清楚。

> 👉 **TryAllAPI 注册入口（邀请链接）**：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)

---

## 一、先认识一下 gemini-helium

根据 Google AI Studio 的模型文档，`gemini-helium` 的主要规格如下：

- **模型代码**：`gemini-helium`，稳定版
- **输入 / 输出**：支持文本、图片、视频、音频和文档（PDF、Office、OpenDocument）输入，输出文本
- **上下文窗口**：输入和输出合计约 100 万 token
- **思考强度**：五档可配置，分别是 minimal、low、medium、high（默认）和 xhigh
- **能力**：支持函数调用、结构化输出、代码执行等；不支持图片生成、音频生成和 Live API

在 TryAllAPI 这边，我在 2026 年 12 月 21 日用接口查询了模型列表，`gemini-helium` 已经在列表中。接口返回的模型信息里，标签是「对话、识图、工具、1M」，支持的接口类型是 Gemini 原生格式和 OpenAI 兼容格式，描述与官方定位一致：

> 一流智能，兼顾速度与效率，适配高并发业务、并行子智能体以及各类复杂日常任务；统一支持 100 万 token 上下文窗口，提供五档可配置思考强度，默认开启自动视频处理。

对 WorkBuddy 用户来说，有三点比较对口：

1. **支持工具调用**：WorkBuddy 的很多执行类任务需要模型调用工具，`gemini-helium` 本身支持函数调用，TryAllAPI 的标签里也有「工具」。
2. **支持图片输入**：可以配合截图分析、图表理解这类任务。注意，支持图片输入不等于能生成图片，官方文档也写明它不支持图片生成。
3. **思考强度可调**：从 minimal 到 xhigh 共五档，简单任务可以降低思考强度，复杂任务可以加深推理。

---

## 二、准备工作：获取 TryAllAPI 的 API Key

TryAllAPI（[https://tryallapi.com/](https://tryallapi.com/)）是第三方 API 聚合站，不是 Google、腾讯或 WorkBuddy 的官方接口。接入前先准备好一把可用的 API Key：

1. 打开注册链接 [https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)，按页面提示完成注册。
2. 登录后充值额度。
3. 进入控制台的「API 令牌」页面（[https://tryallapi.com/console/token](https://tryallapi.com/console/token)），新建一个令牌，复制 `sk-` 开头的 API Key。
4. 如果想提前确认模型和价格，可以到[模型广场](https://tryallapi.com/pricing)搜索 `gemini-helium`，查看可用分组和实时价格。价格会调整，以你使用当天的页面为准。

API Key 只保存在你自己的 WorkBuddy 配置里，不要发到聊天、截图或公开仓库中。

---

## 三、在 WorkBuddy 中打开模型配置

根据 WorkBuddy 官方「模型配置」文档，桌面端的入口是：**头像 > 系统设置 > 模型**。在这里可以查看已保存的自定义模型，并通过表单添加、编辑和删除。

- 如果还没有添加过 `gemini-helium`，点击添加模型；
- 如果已经添加过，在模型列表里打开它进行编辑，看到的就是下面这张「编辑模型」弹窗。

如果模型服务不在预设的提供商列表里，提供商选择 **自定义 / Custom**。官方文档说明，自定义模型接入使用的是 OpenAI 兼容的 Chat Completions API。

---

## 四、逐项填写「编辑模型」弹窗

![WorkBuddy「编辑模型」弹窗：通过 TryAllAPI 接入 gemini-helium 的完整配置](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/11fc82c6-9174-48c9-b7ba-07e8ced364a5.png)

> 图注：WorkBuddy「编辑模型」弹窗，API Key 已打码。下面的填写内容与截图完全一致。

### 1. 接口地址

填写：

```text
https://tryallapi.com/v1/chat/completions
```

这里填的是**完整的 Chat Completions 路径**，一直写到 `/chat/completions`，而不只是写到 `/v1`。截图里就是这样填的。

如果你在国内网络下访问主域名不稳定，之前的 TryAllAPI 教程里提到过国内线路 `https://api.tryallapi.com`，对应可以写成 `https://api.tryallapi.com/v1/chat/completions`。截图使用的是主域名地址。

### 2. API Key

填入第二步在 TryAllAPI 控制台创建的 API Key。填完后，点击右侧的 **「测试连接」**，确认接口能够正常响应，再继续往下检查。

### 3. 模型名称

填写：

```text
gemini-helium
```

官方文档特别提醒：模型名称要填接口接受的参数值，也就是调用时传给 API 的 `model` 字段，而不是自己起的展示名称。所以这里要原样填写小写的 `gemini-helium`，不要写成「Gemini Helium」或其他形式。

### 4. 高级配置

截图中的高级配置共有 7 个选项，勾选情况如下：

| 选项 | 截图状态 | 说明 |
| --- | --- | --- |
| 工具调用 | ✅ 勾选 | `gemini-helium` 支持函数调用，TryAllAPI 标签含「工具」 |
| 图片输入 | ✅ 勾选 | `gemini-helium` 支持图片输入，TryAllAPI 标签含「识图」 |
| 思考模式 | ✅ 勾选 | `gemini-helium` 是支持思考的模型，有五档思考强度 |
| 仅思考模式 | ⬜ 不勾选 | 保留按需关闭思考的空间 |
| 允许关闭思考 | ✅ 勾选 | 简单任务可以关掉思考，换取更快响应 |
| 自定义协议 | ⬜ 不勾选 | 使用默认的地址处理方式 |
| OpenAI Responses API | ⬜ 不勾选 | 继续使用 Chat Completions 接口 |

下面逐项解释为什么这样勾。

**工具调用（勾选）**

官方文档对这一项的说明是：表示模型及接口支持工具调用，是许多执行类任务的必要条件。`gemini-helium` 官方文档列出支持函数调用，TryAllAPI 模型信息的标签里也有「工具」，所以勾选。

**图片输入（勾选）**

这一项表示模型及接口能够接收图片，不代表具备图片生成能力。`gemini-helium` 支持图片输入，所以勾选；如果你打算用它做截图分析，这一项尤其需要打开。

**思考模式（勾选）+ 允许关闭思考（勾选），不勾「仅思考模式」**

`gemini-helium` 支持思考，并且提供 minimal、low、medium、high、xhigh 五档强度，默认是 high。勾选「思考模式」，是告诉 WorkBuddy 这个模型具备思考能力；同时勾选「允许关闭思考」、不勾「仅思考模式」，则保留了在 WorkBuddy 里关闭思考的开关。这样遇到简单问答、格式转换这类任务时，可以关掉思考，让响应更快；遇到复杂分析、多步骤任务时，再打开思考。

如果勾了「仅思考模式」，就等于把模型限定在始终思考的状态，和「允许关闭思考」的用意相冲突，所以这里不勾。

弹窗底部还有一行提示：

> 当前仅展示思考开关，不展示强度选择；如需调节强度，请在下方选择可用档位。

也就是说，这几个复选框只决定思考的开关，不负责选择具体强度。需要调节强度时，到下方提供的可用档位里选择。

**自定义协议（不勾选）**

官方文档对「自定义协议」的说明是：

- **关闭（默认）**：对自定义模型地址进行规范化，确保路径末尾包含一个 `/chat/completions`；
- **开启**：请求使用填写的完整接口地址，不再自动追加 `/chat/completions`。

文档还提到，一般情况下无需开启，只有服务提供方要求使用特定完整地址时才需要设置。我们填的是标准的 `/v1/chat/completions` 地址，所以保持不勾选。截图里填的是完整地址，在默认关闭的情况下同样符合规范。

**OpenAI Responses API（不勾选）**

这一项对应的是 OpenAI 的 Responses 接口（`/v1/responses`）。而 WorkBuddy 自定义模型默认使用的是 OpenAI 兼容的 Chat Completions 接口（`/v1/chat/completions`），截图里的接口地址也正是这个路径。另外，TryAllAPI 接口返回的 `gemini-helium` 支持接口类型只有 Gemini 原生格式和 OpenAI 兼容格式，没有列出 Responses 格式。因此这一项保持不勾选。

### 5. 测试连接并保存

1. 确认接口地址、API Key、模型名称和高级配置都与上面一致；
2. 点击 API Key 右侧的 **「测试连接」**；
3. 连接成功后，点击右下角的 **「保存」**。

官方文档提醒了两点：保存配置不等于连接成功，也不会自动把所有会话切换到新模型；测试连接只用于初步检查接口是否响应，图片理解、工具调用等能力还需要用相应任务单独验证，而且测试请求本身也可能产生调用用量。

---

## 五、保存后在对话中选用 gemini-helium

保存后，回到 WorkBuddy 的对话界面，在模型选择器里找到自定义模型分组，手动选中 `gemini-helium`，再发一个简单任务验证。例如：

- 先发一句普通问答，确认能正常回复；
- 再上传一张截图，让它描述图片内容，验证图片输入；
- 最后交给它一个需要读写文件或调用工具的任务，验证工具调用。

如果自定义模型在模型选择器里是灰色、不能选中，官方文档说明通常是没有填写接口地址或 API Key，按提示点击「前往配置」补全后保存即可。

---

## 六、常见问题与排查

**1. 接口地址怎么填？**

截图填写的是完整地址 `https://tryallapi.com/v1/chat/completions`，建议照抄。按官方文档，在「自定义协议」关闭的默认情况下，WorkBuddy 会把地址规范到以 `/chat/completions` 结尾，所以只填到 `/v1` 通常也可以；但无论哪种写法，都不要漏掉 `/v1` 这一段，也不要把「自定义协议」打开后又填了不完整的地址。

**2. 测试连接失败，提示认证错误**

先检查 API Key 是否完整复制、前后有没有多余空格，再确认用的是 TryAllAPI「API 令牌」页面里 `sk-` 开头的 Key，并检查账户是否还有可用额度。

**3. 提示模型不存在或无可用渠道**

确认模型名称是 `gemini-helium`，拼写完全一致；再确认当前令牌所属分组可以使用这个模型。可以到模型广场搜索 `gemini-helium`，查看它开放了哪些分组。

**4. 返回内容像网页，或者报 JSON 解析错误**

通常是接口地址或域名写错，返回了 HTML 页面。检查域名是否为 `https://tryallapi.com`，路径是否包含 `/v1/chat/completions`。

**5. 思考开关怎么用？**

按弹窗提示，这里只展示思考开关，不展示强度选择。简单任务可以关闭思考以获得更快响应；复杂推理、代码分析和多步骤任务建议保持思考开启。需要调节具体强度时，在下方选择可用档位。

**6. 连接成功，但上传图片或调用工具不生效**

回到「编辑模型」，确认「图片输入」和「工具调用」都已勾选并保存，再用对应任务单独验证。官方文档也说明，连接成功不等于所有能力都已验证通过。

**7. 费用怎么算？**

自定义模型的调用费用由第三方服务收取。WorkBuddy 官方文档说明，自定义模型产生的全部费用由你向第三方支付。实际扣费以 TryAllAPI 控制台的用量记录为准，建议留意账户余额，避免超出预期。

---

## 总结

在 WorkBuddy 里接入 `gemini-helium`，核心就是在「编辑模型」弹窗里填对三项、勾对几项：

- **接口地址**：`https://tryallapi.com/v1/chat/completions`
- **API Key**：TryAllAPI 控制台创建的令牌，填完点「测试连接」
- **模型名称**：`gemini-helium`
- **高级配置**：勾选「工具调用」「图片输入」「思考模式」「允许关闭思考」；不勾选「仅思考模式」「自定义协议」「OpenAI Responses API」
- 最后点击「保存」，再到对话的模型选择器里选中 `gemini-helium` 使用

👉 还没有 TryAllAPI 账号的话，可以从这里注册：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)

---

资料来源：WorkBuddy 官方文档「模型配置」（[workbuddy.cn](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Model)、[workbuddy.ai](https://www.workbuddy.ai/docs/zh/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Model-Configuration)）；Google 官方博客《Introducing Gemini Helium》（2026 年 12 月 18 日）；Google AI Studio 的 Gemini Helium 模型文档；TryAllAPI 模型列表接口与模型广场（2026 年 12 月 21 日查询）。
