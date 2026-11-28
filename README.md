# video-to-publish

把 B 站／在线视频做成可发布中文内容的**全流程编排规则**。本包是 WorkBuddy 用户级 skill：只定义范围判断、阶段路由、门禁与统一规则，**不含脚本、转写稿、文章正文或图片**。

## 安装

把整个目录放到 WorkBuddy 用户级 skills 目录：

```text
~/.workbuddy/skills/video-to-publish/
```

新会话生效。分发时压缩整个目录即可。

## 外部依赖（不随本包发布）

实际执行脚本来自五个独立的用户级子 skill，本包只负责调度与收口：

| 子 skill | 提供什么 |
|---|---|
| `bilibili-video-extract` | 探测、下载、本地 ASR、结构化笔记、A4 打印件 |
| `bilibili-wechat-series` | 脱敏改写、系列拆分、公众号 HTML、金句卡、封面；云端模式见其 `references/cloud_mode.md` |
| `bilibili-to-xhs-wechat` | 双平台分轨与编辑层改写规范 |
| `wechat-series-release-polish` | 发布前查重、去模板腔、定稿合集与终检 |
| `human-voice-zh` | 中文真人语气硬约束与自检 |

没有这些子 skill 时，本包仍可用于判断流程与验收，但无法运行具体脚本。

## 宿主与能力

- 依赖 WorkBuddy 的 skill 调度能力；交付预览在 WorkBuddy 中由 `present_files` 完成。
- 封面底图使用生图能力（WorkBuddy 中为 ImageGen）。**在 WorkBuddy 中约消耗 5–10 积分，动手前必须告知用户具体消耗**；其他平台按各自计价说明。
- 图内中文与公式多的概念图用代码绘 SVG 后截图，不走 AI 生图。

## 边界与免责

- 不以规避平台或监管的 AI 内容检测为目标，不承诺过检效果；平台要求标注时按规则标注。
- 不虚构作者或用户的个人经历，不臆造原始素材里没有的论点。
- 引用框、系列导航、来源与声明、免责文字一律保留。
- 改文风不等于改结论，数字、口径与限定语不能丢。

## 许可

本包按 [MIT License](LICENSE) 发布。包内不含第三方素材；引用到的子 skill 及其 `examples/` 不在本许可范围内，需另行确认。

公开版已去掉本机项目名、内部笔记来源与具体篇数示例；本地使用版与公开版如有差异，以本仓库文件为准。
