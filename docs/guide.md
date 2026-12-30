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

## 换设备继续读

同一账号登录网页与安卓 App。阅读一段后稍停，让进度同步，再从阅读记录继续。同一论文有不同分析版本时，请核对所读版本。笔记、收藏和进度按账号保存。

<a id="install"></a>
## 安装和更新

- [安卓官方下载页](https://paper.benchuat.cn:9696/app)提供当前版本、大小和 SHA-256。电脑扫码或在手机浏览器下载，Android 8.0 及以上。iPhone 和 iPad 请使用网页版。
- 通过系统安装器确认安装。已安装的用户可在登录页或「我的 → 检查更新」获取新版本。升级后如需重新登录，请使用原账号。
- 更新包校验失败时，请重新访问官网下载。对照**同一版本**的 SHA-256，不要绕过系统提示或安装来源不明的包。

[版本记录](../CHANGELOG.md) · [反馈问题](https://github.com/BenChuat/Paper-Radar/issues/new/choose) · [隐私与安全反馈](../SECURITY.md)
