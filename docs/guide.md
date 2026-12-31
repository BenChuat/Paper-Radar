# Paper Radar 使用指南

[项目首页](../README.md) · [English](guide-en.md) · [官网下载](https://paper.benchuat.cn:9696/app)

## 不注册，先读懂一篇

[打开示例论文](https://paper.benchuat.cn:9696/paper/20173?variant=agent&section=bilingual#article-section-4)，先找 **Background**。下表的操作都在这段原文上完成。

| 场景 | 操作 |
| --- | --- |
| 电脑上读英文 | 选择「段落翻译」，双击段落切换中文，再双击恢复。键盘用户也可以用段旁的切换按钮。 |
| 手机浏览器阅读 | 在「目录与翻译」中选模式，点段旁的「译」或「原」。 |
| 网页查生词 | 选择「划词翻译」，选中 `inhibitor` 就能查看释义。 |
| 安卓 App 阅读 | 打开「双语全文 → 对照」，选择中英对照、英文原文、中文译文或点按翻译。登录后长按段落可高亮或记笔记。 |

[看翻译实录](https://paper.benchuat.cn:9696/app#reading) · [段落翻译截图](../assets/paragraph.png) · [划词截图](../assets/dictionary.png)

## 上传和分析

1. 网页[登录并打开入库页](https://paper.benchuat.cn:9696/login?next=%2Fme%2Fimport)，或在 App 点「＋」从本机选择 PDF。只上传有权分享的文献。
2. 在网页「一键全流程入库」中选择 PDF，保留图表分析选项。检查文件和次数提示，点击「大模型分析」；通过校验后，任务会进入队列。已有部分成果时按提示选择需要处理的步骤。[看上传实录](https://paper.benchuat.cn:9696/app#upload)
3. 可在入库任务中查看进度。阅读已发布的成果不扣次数；普通用户提交新分析会预留次数，最终失败自动返还。

## 对照原图读报告

- [放大图 1](https://paper.benchuat.cn:9696/paper/20173?variant=automation&section=figures#analysis-asset-fig-1)：点放大镜，双击图中细节，再回到中文解读，核对图例和输入信息。[看图表实录](https://paper.benchuat.cn:9696/app#figures)
- [从 Take-aways 开始读](https://paper.benchuat.cn:9696/paper/20173?variant=automation&section=summary#analysis-8)：先看结论，再看最脆弱假设和一周最小复现。报告中的推断和复现建议不等于论文原文结论。[看精读实录](https://paper.benchuat.cn:9696/app#report)

## 放映已有组会 PPT

[看网页放映实录](https://paper.benchuat.cn:9696/app#meeting) · [登录后打开示例汇报](https://paper.benchuat.cn:9696/paper/4041?section=presentation#presentation)

1. 在网页版文献库筛选「有组会汇报」，进入论文的「05 组会汇报」。选好历史汇报，点「开始演示」，无需重新生成。
2. 电脑按左右方向键翻页，按 `P` 打开演讲稿，点「固定到侧栏」。换页时，讲稿会自动跟到当前页。
3. 手机浏览器点「打开演讲稿」，选择「固定到下方」。在幻灯片上向左滑看下一页，向右滑返回上一页。用 A− / A+ 调整讲稿字号。

## 在安卓上边读边记

1. 在「双语全文」底部点当前阅读模式（默认「对照」），选择「点按翻译」。轻点一段英文，在下方看中文。
2. 登录后，长按原文打开「段落笔记」，勾选「高亮这段原文」，写下问题，点「保存并同步」。点「查看段落笔记」可以重读或修改。
3. 点右上角星标收藏论文，以后从「书架 → 收藏」打开。[看安卓 App 实录](https://paper.benchuat.cn:9696/app#android)

## 安卓图表、精读与组会试讲

- **[图表分析](https://paper.benchuat.cn:9696/app#android-figures)**：点进「图表」，打开图 1，双击放大，拖动对照不同字段。关闭大图后继续往下读中文解读。
- **[精读报告](https://paper.benchuat.cn:9696/app#android-report)**：在「精读」点底部「目录」，先看 Take-aways，再跳到「最脆弱假设」和「一周最小复现」。
- **[组会试讲](https://paper.benchuat.cn:9696/app#android-meeting)**：登录后进入已有汇报的论文，点「组会 → 开始试讲」。向左滑动幻灯片翻页，用 ＋ / − 调整备注字号。暂停计时后仍可滚动讲稿。

[安卓 App 实录](android-demos.md) · [网页版实录](web-demos.md)

## 换设备继续读

同一账号登录网页与安卓 App。在线阅读一段后稍停，让进度同步。同一论文有不同分析版本时，请核对所读版本。

- **手机 → 网页**：在「我的 → 阅读记录」点论文，回到上次的位置，点高亮旁的笔记按钮。收藏的论文也在「我的收藏」里。
- **网页 → 手机**：打开「书架 → 最近阅读」，点论文续读。

[看跨端实录](https://paper.benchuat.cn:9696/app#sync)：示例账号在手机上读到 39%，从网页续读时回到第 3.2 节，并打开同一条笔记。

<a id="install"></a>
## 安装和更新

- [安卓官方下载页](https://paper.benchuat.cn:9696/app)提供当前版本、大小和 SHA-256。电脑扫码或在手机浏览器下载，Android 8.0 及以上。iPhone 和 iPad 请使用网页版。
- 通过系统安装器确认安装。已安装的用户可在登录页或「我的 → 检查更新」获取新版本。升级后如需重新登录，请使用原账号。
- 更新包校验失败时，请重新访问官网下载。对照**同一版本**的 SHA-256，不要绕过系统提示或安装来源不明的包。

[版本记录](../CHANGELOG.md) · [反馈问题](https://github.com/BenChuat/Paper-Radar/issues/new/choose) · [隐私与安全反馈](../SECURITY.md)
