# Paper Radar user guide

[Project home](../README_EN.md) · [简体中文](guide.md) · [Official download](https://paper.benchuat.cn:9696/app)

## Try a paper without signing in

[Open the example paper](https://paper.benchuat.cn:9696/paper/20173?variant=agent&section=bilingual#article-section-4) and start at **Background**.

| Where | How to read |
| --- | --- |
| Desktop browser | Choose Paragraph mode. Double-click the paragraph to see Chinese and again to restore the original. You can also use the button beside the text. |
| Mobile browser | Open the reading menu to select a translation mode. Tap 译 for Chinese or 原 for the original. |
| Web dictionary | Choose Word mode, then select `inhibitor` for a definition. |
| Android app | Under 双语全文 → 对照 choose bilingual, English, Chinese or tap-to-translate. Sign in and long-press a passage to highlight it or add a note. |

[Translation demo](https://paper.benchuat.cn:9696/app#reading) · [Paragraph screenshot](../assets/paragraph.png) · [Dictionary screenshot](../assets/dictionary.png)

## Analyze a PDF

1. [Sign in and open the upload page](https://paper.benchuat.cn:9696/login?next=%2Fme%2Fimport) or use the + button in the Android app. Choose a PDF you have permission to share.
2. For the full web workflow, select the PDF and keep figure analysis enabled. Check the file and credit notice before starting model analysis. Validation comes first, then the task enters the queue. If results already exist, choose the steps you need when prompted. [Watch the upload](https://paper.benchuat.cn:9696/app#upload)
3. Track progress in the task list. Reading existing results costs no credits. Submitting a new analysis reserves a credit, returned if the task ultimately fails.

## Read a report alongside the figures

- [Explore Figure 1](https://paper.benchuat.cn:9696/paper/20173?variant=automation&section=figures#analysis-asset-fig-1): open the magnifier, double-click a detail, then compare the figure and its inputs with the explanation. [Watch the figure demo](https://paper.benchuat.cn:9696/app#figures)
- [Start at Take-aways](https://paper.benchuat.cn:9696/paper/20173?variant=automation&section=summary#analysis-8): compare the findings with the weakest assumption and a one-week reproduction plan. Inferences and proposed reproduction steps are not the authors’ own findings. [Watch the report demo](https://paper.benchuat.cn:9696/app#report)

## Present an existing slide deck

[Watch the web demo](https://paper.benchuat.cn:9696/app#meeting) · [Open the example deck after signing in](https://paper.benchuat.cn:9696/paper/4041?section=presentation#presentation)

1. In the web library, filter for papers with slides. Open **05 组会汇报**, select a saved presentation and choose **开始演示**. There is no need to generate another deck.
2. On desktop, use the arrow keys to change slides. Press `P` to open the speaker notes, then choose **固定到侧栏** to dock them beside the slides. The notes follow the current slide.
3. In a mobile browser, tap **打开演讲稿** and choose **固定到下方**. Swipe left on the slide to advance or right to go back. Use A− / A+ to resize the notes.

## Read and annotate on Android

1. In **双语全文**, tap the current reading mode in the bottom toolbar (initially **对照**). Choose **点按翻译**, then tap an English paragraph to reveal the Chinese translation below it.
2. Once signed in, press and hold the original to open a paragraph note. Check **高亮这段原文**, type your question and tap **保存并同步**. Tap **查看段落笔记** to read or edit it later.
3. Tap the star at the top to save the paper to **书架 → 收藏**. [Watch the Android app](https://paper.benchuat.cn:9696/app#android)

## Android figures, reports and rehearsals

- **[Figures](https://paper.benchuat.cn:9696/app#android-figures)**: In **图表**, open Figure 1. Double-tap to zoom, drag to compare the fields and close the viewer to read the explanation.
- **[Reports](https://paper.benchuat.cn:9696/app#android-report)**: In **精读**, tap **目录** at the bottom to jump between Take-aways, the most fragile assumptions and the one-week reproduction plan.
- **[Rehearsals](https://paper.benchuat.cn:9696/app#android-meeting)**: Sign in and choose a paper with a shared presentation. Tap **组会 → 开始试讲**. Swipe left to advance, resize the notes with + / − and pause the timer to read the script.

[Android app demos](android-demos-en.md) · [Web demos](web-demos-en.md)

## Switch devices

Sign in with the same account and pause briefly while online to allow the position to sync. If a paper has multiple analyses, check which version you are reading.

- **Android → Web:** Open the paper from **我的 → 阅读记录** to return to your last passage. Select the note beside the highlight. Starred papers also appear in **我的收藏**.
- **Web → Android:** Open **书架 → 最近阅读** and tap the paper to resume.

[Watch the handoff](https://paper.benchuat.cn:9696/app#sync): at 39% in the example account, the web reader opens section 3.2 with the same note saved on Android.

<a id="install"></a>
## Install and update

- The [official download page](https://paper.benchuat.cn:9696/app) shows the current version, size and SHA-256. Scan the QR code on a computer or download directly on Android 8.0+. On iPhone and iPad, use the web reader.
- Confirm installation in the system installer. Check for updates on the sign-in screen or under 我的 → 检查更新. If prompted after an upgrade, sign back in to your original account.
- If verification fails, return to the official page and compare checksums for the **same version**. Do not bypass failed checks or install untrusted files.

[Release notes](../CHANGELOG.md) · [Feedback](https://github.com/BenChuat/Paper-Radar/issues/new/choose) · [Private reports](../SECURITY.md)
