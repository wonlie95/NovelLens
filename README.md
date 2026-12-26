<h1 align="center"><img src="docs/images/novellens.svg" width="36" alt=""> 小说伴读 NovelLens</h1>

<p align="center">
  <strong>读日语小说，逐句对照中文。圈词查读音，收藏生词随时复习。</strong>
  <br>Windows x64 · TXT / EPUB / PDF · 平假名注音 · 日语朗读
</p>

<p align="center">
  <a href="https://github.com/wonlie95/NovelLens/releases/download/v2.0.0/NovelLens-2.0.exe"><img src="docs/images/download.svg" alt="直接下载 Windows 版 EXE" width="242"></a>
</p>

<p align="center">
  <a href="https://github.com/wonlie95/NovelLens/releases/download/v2.0.0/NovelLens-2.0.exe">v2.0.0 · 151 MB</a> &nbsp;·&nbsp; <a href="https://github.com/wonlie95/NovelLens/releases/latest">更新日志</a> &nbsp;·&nbsp; <a href="https://github.com/wonlie95/NovelLens-Android">Android 版</a>
</p>

<p align="center">
  <a href="docs/images/reading.png"><img src="docs/images/reading.png" alt="Windows 版主界面：左侧逐句对照日文和中文，右侧记录切符和潮風两个生词" width="100%"></a>
</p>

<p align="center">
  <em>Windows 版实际界面。把「切符」加入生词本后，下一句里的同一个词也会高亮。</em>
</p>

## 先读一段，再试着查一个词

[下载 EXE](https://github.com/wonlie95/NovelLens/releases/download/v2.0.0/NovelLens-2.0.exe)，在 64 位 Windows 上双击运行，需要 Microsoft Edge WebView2 Runtime。首次启动就能读内置短篇《海辺の切符》，不用先找电子书。

1. 用鼠标拖选第一句中的「切符」。气泡会显示读音 **きっぷ**、释义「车票、入场券」和例句。
2. 点「加入生词本」。生词会出现在右侧栏。点词条可以改释义、写笔记、选颜色或标为重点。
3. 点「复习生词」，先回想读音和含义，再显示答案。每轮结束可以只练忘记的词，累计选过 10 次「记得」的词会退出复习队列。

<p align="center">
  <a href="docs/images/lookup.png"><img src="docs/images/lookup.png" alt="圈选切符后弹出读音、释义和例句" width="49%"></a>
  <a href="docs/images/review.png"><img src="docs/images/review.png" alt="复习終点，查看例句并记录记忆次数" width="49%"></a>
</p>

## 换成自己的小说

- 点「打开电子书」导入小说，或点「粘贴文本」输入日文。重新选择同一份文件可回到上次读的页，粘贴的草稿单独保存。阅读时可用键盘左右方向键翻页。
- 点「原文」隐藏译文，点「双语」再对照。点「Aa」调整字号和纸张颜色。
- 点句子旁的喇叭只听这一句，点「朗读」听整页日文。请先在 Windows 设置中安装日语语音包。

### 哪些功能需要联网？

打开电子书、阅读原文、汉字注音和复习生词都能离线使用。EPUB 和 PDF 支持显示插图。扫描版 PDF 可以查看原页，但没有 OCR，不能直接圈选图片中的文字。

双语模式会把当前页的原文逐句发送给所选翻译服务。免费自动模式无需个人密钥，依次尝试 Google、Bing、MyMemory 和 Lingva。遇到限流，可以单句重试或切换服务。查询新词时会把选中的词发送给 Jisho；已保存的词优先显示你的释义和笔记。

<details>
<summary><strong>从源码构建 Windows 版</strong></summary>

准备 Windows、.NET 10 SDK 和 Microsoft Edge WebView2 Runtime。首次还原依赖需要访问 NuGet。在仓库根目录运行：

```powershell
dotnet publish windows/NovelLens.csproj -c Release -r win-x64
```

</details>

<details>
<summary><strong>开源许可与第三方组件</strong></summary>

项目代码采用 [MIT 许可](LICENSE)。各组件遵循各自的许可：

- [Noto Sans JP](shared/OFL.txt) 使用 SIL Open Font License。
- [kuromoji.js](shared/kuromoji-LICENSE.txt) 使用 Apache License 2.0，另见[词典许可](shared/kuromoji-NOTICE.md)。
- [JSZip 3.10.1](shared/vendor/jszip-LICENSE.txt) 使用 MIT 许可。
- [PDF.js 4.10.38](shared/vendor/pdf-LICENSE.txt) 使用 Apache License 2.0。legacy 版由 esbuild 0.25.12 转为经典脚本，另见 [Adobe 字符映射表许可](shared/vendor/cmaps/LICENSE)。

</details>
