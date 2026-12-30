<div align="center">
  <img src="assets/brand.svg" alt="" width="64">
  <h1>Paper Radar</h1>
  <p><strong>一座能翻译全文、解读图表、自动生成精读报告的在线文献库</strong></p>
  <p>上传自己的 PDF，或直接读库里的论文。电脑上读到哪一段，手机上就从哪一段继续。</p>
  <p><a href="https://paper.benchuat.cn:9696/"><b>免登录试读</b></a>　·　<a href="https://paper.benchuat.cn:9696/app"><b>获取最新版 Android App</b></a>　·　<a href="mailto:chuatben@gmail.com">商业合作</a>　·　<a href="README_EN.md">English</a></p>
</div>

## 读英文论文，遇到难懂的地方再翻译

**双击译一段。** 在网页版「双语全文」中选择「段落翻译」，双击英文段落，中文就在原位显示。再双击一次恢复原文，其余段落不变。

[![网页实拍：Background 已切换成中文，Methods 仍保留英文](assets/paragraph.png)](https://paper.benchuat.cn:9696/paper/20173?variant=agent&section=bilingual#article-section-4)

**划词查一个词。** 只是不确定 `inhibitor` 是什么意思？切到「划词翻译」，选中它就能在原句旁查到“抑制剂”，不用来回切换词典。

[![网页实拍：选中 inhibitor，原句旁弹出音标、词性和中文释义](assets/dictionary.png)](https://paper.benchuat.cn:9696/paper/20173?variant=agent&section=bilingual#article-section-4)

[打开示例论文，亲手试试双击和划词 →](https://paper.benchuat.cn:9696/paper/20173?variant=agent&section=bilingual#article-section-4)

## 上传一篇 PDF，带着问题读结果

[登录并上传 PDF](https://paper.benchuat.cn:9696/login?next=%2Fme%2Fimport)，或从文献库选择论文。选择「一键全流程入库」，保留图表分析选项并提交大模型分析，平台会自动处理全文翻译、图表解读和精读报告。也可以只做其中一项。

以 **irAE-GPT** 为例，不用上传文件就能看三种结果：

| 你想知道 | 直接看这篇论文 |
| --- | --- |
| 作者究竟怎么定义研究问题？ | [双语全文](https://paper.benchuat.cn:9696/paper/20173?variant=agent&section=bilingual#article-section-4) · 从研究背景跳到方法，逐段核对原文。 |
| 两张表都在评估模型，为什么不能直接比？ | [图表分析](https://paper.benchuat.cn:9696/paper/20173?variant=agent&section=figures#figures) · 对照原图和解读，看看表 2 的“每位患者”和表 3 的“每份病历”有何区别。 |
| 如果只有一周，先复现哪一步？ | [精读报告](https://paper.benchuat.cn:9696/paper/20173?variant=agent&section=summary#summary) · 从核心结论、薄弱假设读到最小复现方案。 |

提交新分析会使用账号的论文分析次数，最终失败自动返还。请只上传有权分享的论文。引用数据、公式和结论前，请核对原文。

## 在电脑上精读，在手机上接着看

从[今日推荐](https://paper.benchuat.cn:9696/)按年份、期刊和分区选论文。登录同一账号，网页和安卓端同步阅读进度、收藏、高亮和笔记。手机上可点按翻译、长按标注。

<p align="center">
  <img src="assets/android.png" width="35%" alt="Android 今日推荐：年份、分区与论文首图">
  &nbsp;&nbsp;&nbsp;
  <img src="assets/reader.png" width="35%" alt="安卓阅读器：目录、中英对照、显示设置与笔记">
</p>

**[前往官网下载最新版 Android App →](https://paper.benchuat.cn:9696/app)**　Android 8.0+ · 已安装可在「我的 → 检查更新」升级。

准备组会时，登录即可浏览已有汇报，逐页查看演讲备注并下载 PPTX。自动生成汇报仍在内测。

<details>
<summary>查看网页版 · 今日精读</summary>

[![网页端今日精读：发表年份、期刊分区与中英文标题](assets/web.png)](https://paper.benchuat.cn:9696/)

</details>

## 反馈与合作

使用中遇到问题，欢迎[提交反馈](https://github.com/BenChuat/Paper-Radar/issues/new/choose)。请先遮盖个人信息，不要上传未公开论文、私人笔记、密钥或登录凭据。

欢迎高校、实验室和企业洽谈科研协作、机构部署、产品集成与商业授权。请邮件联系 [chuatben@gmail.com](mailto:chuatben@gmail.com)，简要介绍团队、使用场景和希望解决的问题。

本仓库用于产品展示、版本分发和问题反馈，不包含平台或客户端源码。[权利说明](NOTICE.md)
