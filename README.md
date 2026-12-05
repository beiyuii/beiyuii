![Build with AI](banner.svg)

# 你好，我是 Beiyuii。

一名独立做产品的全栈开发者，一个人加 AI 完成定义、实现、验证和运营。

当前主力是 **动廊** 和 **衣见**，也在知乎持续记录实践、观察和思考。

[动廊](#动廊) · [衣见](#衣见) · [其他项目](#其他项目) · [我对 AI 的思考](#我对-ai-的思考) · [开源参与](#开源参与)

## 动廊

**动态 UI 预览 · 网页动效叫什么、怎么描述给 AI。**

<a href="https://donglang.linter.top/"><img src="assets/donglang-opening.gif" alt="动廊开屏：效果卡片围在大字四周各自播放，红笔圈出动效名；往下滑，卡片飞回卡片墙" width="840" /></a>

做网站时看到喜欢的动效，却说不清想要什么，只能让 AI 凭感觉试。动廊把每个动效的名字、原理和代码放在一起：找到名字，点一下复制，交给 Cursor / Claude 就能做出来。

- **86 个动效，实时演示**：每个都有中英文专业名和一句大白话原理
- **一键复制**：给 AI 的提示词，或原生 JS + CSS 代码
- **中英双语**，附给 AI 读的 [`llms.txt`](https://donglang.linter.top/llms.txt) 和 [`catalog.json`](https://donglang.linter.top/catalog.json)
- **6 个场景专题**：[AI 对话界面](https://donglang.linter.top/topics/ai-agent-ui/) · [SaaS 落地页](https://donglang.linter.top/topics/saas-landing-page/) · [网站去 AI 味](https://donglang.linter.top/topics/anti-ai-slop/) · [数据看板](https://donglang.linter.top/topics/ai-analytics-dashboard/) · [滚动叙事](https://donglang.linter.top/topics/scroll-storytelling/) · [微交互](https://donglang.linter.top/topics/micro-interactions/)

起因是一个实验：同一个动效，用大白话描述让 AI 做，平均 2 分且不稳定；带上效果名，4.5–5 分。说对名字，比堆参数有用。

`Astro` `Vue` `静态生成` `原生 JS + CSS`

**[访问动廊 ↗](https://donglang.linter.top/)**

## 衣见

**iOS 试衣 App · 开发中，尚未上架。**

站在镜头前，衣服跟着动作贴合。面向美国和欧洲 App Store 的 AI 试衣应用。

- **实时试衣镜**：相机画面里，举手、侧身、转身时衣服保持贴合
- **出图片 / 出视频**：提交照片或短视频，后台合成试衣作品
- **隐私优先**：默认不保存画面，导出图带「AI try-on」标识，可下载 / 删除自己的数据
- 英 / 中 / 德三语，支持 Siri 快捷指令

`Swift` `SwiftUI` `Java` `Spring Boot` `PostgreSQL`

## 其他项目

| 项目 | 功能与技术重点 | 入口 |
| --- | --- | --- |
| **Personal API**<br>开源项目 | 将个人背景、协作偏好和知识导航组织成 AI 可读取的上下文，让不同 Agent 接续工作。<br><sub>Markdown 协议 · 本地优先 · 跨工具适配</sub> | [查看项目](https://github.com/beiyuii/personal-api-skill) |
| **长文思考系统**<br>持续迭代 | 从选题、资料核验到写作、人工改稿与多平台派生，持续检验 AI 协作的实际效果。<br><sub>版本化工作流 · 人类反馈 · 内容质量评测</sub> | — |

## B.Museum 即将停运

B.Museum 是我之前的个人站：把作品和文章按「展馆」而不是时间线来组织。它即将停运，文章和作品会迁到正在制作的新个人博客，上线后在这里放入口。

[逛 B.Museum](https://b-museum.edgeone.dev/) · [查看仓库](https://github.com/beiyuii/BMuseum)

## 我对 AI 的思考

我持续在知乎记录对 AI 的观察，也在自己的项目里检验这些想法。

> 我关心人怎样从向 AI 提问，走向与 AI 共同完成一项工作；也关心模型越来越强以后，我们应该保留哪些经验、删掉哪些过时的流程。
>
> 做 Agent 和 AI 产品时，我会追问：任务怎样执行，出错怎样恢复，人应该在哪一步介入，结果又怎样验证。
>
> 评价一个 AI 应用，我更愿意看它是否改变了真实工作中的分工、时间成本和交付质量。

- **人与 AI 的协作** · [频繁使用 AI 会不会变愚钝？](https://www.zhihu.com/answer/2078269266139296520)  
  关注从获得答案到共同完成工作的能力变化。
- **方法的迭代** · [GPT-6 Astra 之后，你攒的那些 Skill 正在帮倒忙](https://zhuanlan.zhihu.com/p/2079763825520283796)  
  模型在进步，过去积累的指令和流程也需要重新验证。
- **Agent 的下一步** · [Harness 之后，Agent 领域下一个受关注的技术会是什么？](https://www.zhihu.com/answer/2077899969277719275)  
  思考上下文、执行循环与更完整的 Agent 控制。
- **AI 的实际价值** · [全员都在用 AI，为什么企业仍然没有完成 AI 转型？](https://zhuanlan.zhihu.com/p/2075302715811436058)  
  回到真实工作的分工、时间成本和交付质量。

## 开源参与

- **[Personal API](https://github.com/beiyuii/personal-api-skill) · 作者**：提供个人上下文协议、知识结构模板与初始化脚手架。
- **[awesome-hermes-agent · PR #37](https://github.com/0xNyk/awesome-hermes-agent/pull/37) · 已合并**：将 Personal API 加入 Community Skills 目录。
- **[HermesHub · PR #51](https://github.com/amanning3390/hermeshub/pull/51) · 待合并**：提交 Personal API Skill、脚手架、模板及展示元数据。

## 技术与实践

- **应用开发**：TypeScript / React / Next.js / Astro / Vue / Python · Swift / SwiftUI · Java / Spring Boot
- **AI 工程**：Agent 工作流 / 上下文组织 / 模型适配 / 评测与反馈
- **数据与交付**：PostgreSQL / 异步任务 / 幂等与事务

---

持续构建，持续记录，也持续修正自己的判断。
