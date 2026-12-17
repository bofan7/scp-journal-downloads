<p align="center">
  <img src="assets/cover.png" width="100%" alt="SCP Journal · 基金会异常档案终端">
</p>

<p align="center">
  <img src="assets/terminal-strip.svg" width="100%" alt="SITE-CN TERMINAL V2.1.2">
</p>

<p align="center">
  <strong>基金会档案室　/　夜班交接簿 · V2.1.2</strong><br>
  免登录离线阅读终端 · 收录 9,954 篇异常档案 · 专属插画 · 关系图谱 · 原声配乐<br><br>
  <a href="https://github.com/bofan7/scp-journal-downloads/releases/download/v2.1.2-oil279/SCP.Journal.V2.exe"><strong>下载 Windows x64 单文件版 ↓</strong></a>
  &nbsp; · &nbsp; <a href="https://github.com/bofan7/scp-journal-downloads/releases/download/v2.1.2-oil279/SCP.Journal.V2.1.2-mac-arm64.zip"><strong>下载 macOS (Apple Silicon) ↓</strong></a>
  &nbsp; · &nbsp; <a href="https://github.com/bofan7/scp-journal-downloads/releases/download/v2.1.2-oil279/SCP.Journal.V2.1.2-mac-x64.zip">下载 macOS (Intel) ↓</a>
  &nbsp; · &nbsp; <a href="https://github.com/bofan7/scp-journal-downloads/releases/tag/v2.1.2-oil279">Release v2.1.2-oil279</a>
</p>

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="">
</p>

### V2.1.2　／　异常档案终端

> *`[CLEARANCE: LEVEL-02]`　终端已就绪。全部 9,954 份异常卷宗已完成本地归档——包含 7,527 篇中文档案、2,414 篇英文档案、3 篇图像档案与 10 个在线入口。前 1,000 篇编号已配备 658 张专属插画（全库共 1,646 张专属插画和 1 张档案照片，其余卷宗配图精选自大都会艺术博物馆 Open Access 馆藏）。*

![SCP Journal V2 卷宗阅读界面，左页为 SCP-035 吞噬面具插画，右页为收容措施与值班手记](assets/v2-reader.png)

打开一份卷宗，循着正文里的编号追踪它引用的其他异常。在关系图谱中共有 **5,450 条有向引用**，研究手册会自动记住你读过的页面、阅读进度、收藏夹、成就与私人批注。

**不要忽视某些档案的异常状态。** 停留在九篇特殊卷宗前时，终端可能触发视觉事件。*试着在《吞噬面具》前多留一会儿。*

---

### 终端分发　／　Windows · macOS 免登录直链

| 平台与架构 | 发行文件 | 体积 | 校验与启动方式 |
| :--- | :--- | :--- | :--- |
| **Windows x64**（单文件版） | [`SCP.Journal.V2.exe`](https://github.com/bofan7/scp-journal-downloads/releases/download/v2.1.2-oil279/SCP.Journal.V2.exe) | ~860 MB | 双击直接运行，无需安装与配置 |
| **macOS · Apple Silicon**（M1–M4） | [`SCP.Journal.V2.1.2-mac-arm64.zip`](https://github.com/bofan7/scp-journal-downloads/releases/download/v2.1.2-oil279/SCP.Journal.V2.1.2-mac-arm64.zip) | ~600 MB | 完整解压后首次执行 `sh Prepare.command` |
| **macOS · Intel**（x86_64） | [`SCP.Journal.V2.1.2-mac-x64.zip`](https://github.com/bofan7/scp-journal-downloads/releases/download/v2.1.2-oil279/SCP.Journal.V2.1.2-mac-x64.zip) | ~608 MB | 完整解压后首次执行 `sh Prepare.command` |

> **macOS 首次启动指引（未公证说明）**
> 1. 将下载的 `.zip` **完整解压**到一个文件夹中（不要在压缩包预览中直接打开）。
> 2. 在解压后的文件夹内打开「终端」（Terminal），运行：
>    ```sh
>    sh Prepare.command
>    ```
>    脚本会自动清除浏览器下载附带的隔离属性（`xattr -cr`）、为本地应用执行临时签名（`codesign --force --deep --sign -`）并拉起终端界面。
> 3. 首次启动成功后，之后可直接双击 `SCP Journal V2.app` 打开，或将其拖入「应用程序」目录。

<details>
<summary><strong>校验指纹 · SHA-256 完整性验证</strong></summary>

下载完成后，可按系统核对文件指纹是否一致：

| 文件名 | SHA-256 |
| :--- | :--- |
| `SCP.Journal.V2.exe` | `31d4d2745cfa5a121322017dc6bd5dd28bb0850e619d052035e332be8215db05` |
| `SCP.Journal.V2.1.2-mac-arm64.zip` | `ff7c260eab0552802f1bd2ff5df60ab4007a62f37540ced186fcd486f40a6e3e` |
| `SCP.Journal.V2.1.2-mac-x64.zip` | `23b49e52ae962142a53fca894e4c2fa724b2e438839271efcf8c3b329f055b6e` |

- **Windows (PowerShell)**：`Get-FileHash .\SCP.Journal.V2.exe -Algorithm SHA256`
- **macOS (Terminal)**：`shasum -a 256 SCP.Journal.V2.1.2-mac-*.zip`

</details>

---

### 关系图谱与档案视窗

![SCP Journal V2 关系图谱，展示 SCP-035 与周边异常的引用连线](assets/v2-graph.png)

<details>
<summary><strong>调阅终端界面快照</strong>　／　档案目录与研究手册</summary>

<br>

![档案目录网格视图，按项目等级筛选与检索](assets/v2-catalog.png)

![研究手册视图，保存最近阅读、笔记、收藏夹与探索成就](assets/v2-desk.png)

</details>

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="">
</p>

### SCP-2980　鬼故事夜灯

`20:30`　宿舍已经断电三天了。那盏小灯还是准时亮了，红光一直漫到走廊尽头。

`20:31`　访客把椅子挪到床边，戴好眼镜，翻到昨晚折了角的那一页。

`20:52`　上铺先睡着。下铺的孩子翻了个身，也睡着了。

以往，只要最后一个听众睡着，访客就会消失。

`20:53`　他又翻了一页。

<details>
<summary><strong>20:54　调阅床头录音 · 末尾 11 秒</strong></summary>

> *〔纸张摩擦声〕*
>
> **值班员**　两个都睡了。你还在给谁念？
>
> **访客**　第三个还醒着。
>
> **值班员**　哪个？
>
> *〔停顿〕*
>
> **访客**　刚把这段记录展开的那个。

</details>

<br>

![SCP-2980 鬼故事夜灯，左页为插画，右页为收容记录和值班手记](assets/Nightlight.png)

### 交班留言

我把档案室的离线副本留在了这台电脑上。打开 **SCP Journal**，左页是照片或插画，右页是中文卷宗。几份关键卷宗里，夹着前几任值班员的手记。

今晚要是听到有人敲门，先别开。按 `Ctrl` + `F`（macOS 为 `⌘` + `F`），在全部档案里搜「敲门声」。

翻到《楼梯间》的附录。看看他们往门里填了什么。

你可以随时合上日志。它记得你读到了哪里。

<details>
<summary><strong>夜班操作手册</strong>　／　快捷键、检索、主题与声音</summary>

| 想做什么 | 操作 |
| :--- | :--- |
| 查找编号、名称或正文 | `Ctrl` + `F` / `⌘` + `F` |
| 翻到上一篇或下一篇 | `←`　`→` |
| 直达附录或访谈 | 点阅读页工具栏的列表图标 |
| 留下书签或分类归档 | 点星标收藏，或放入自定义收藏夹 |
| 换曲、导入音频或静音 | 点右上角音频频谱或扬声器按钮 |
| 切换主题、字号与视觉事件 | 打开右上角设置面板（内含四套主题） |
| 追溯引用关系 | 切到「关系图谱」，悬停预览、点击阅读、拖拽与缩放 |

- 资料库与个人记录分开存放。阅读进度、收藏夹、私人批注保存在本地 Electron 用户数据目录的 `profile.db`，导入音频保存在 `tracks`。仅点击「资料来源」访问原站时需要联网。

</details>

<details>
<summary><strong>卷末署名与声明</strong>　／　原作、插画、配乐与许可</summary>

**SCP Journal** 是非官方同人离线阅读终端。正文档案取自 [SCP 基金会中文分部](https://scp-wiki-cn.wikidot.com/)，经 [SCP-Spider](https://github.com/zhufree/SCP-Spider/releases/tag/db-20261129-1) 与 [SCP Data API](https://scp-data.tedivm.com/) 整理并重新排版；其余卷宗配图精选自 [The Met Open Access](https://www.metmuseum.org/hubs/open-access)，可在应用内「资料来源」查看画名与出处。本页夜班交接记录与录音文字稿取材自 djkaktus 的 [SCP-2980](https://scp-wiki.wikidot.com/scp-2980)。

**十二篇手记对应的原作**

- [SCP-035 吞噬面具](https://scp-wiki.wikidot.com/scp-035) · Kain Pathos Crow
- [SCP-2980 鬼故事夜灯](https://scp-wiki.wikidot.com/scp-2980) · djkaktus
- [SCP-590 与汝共苦](https://scp-wiki-cn.wikidot.com/scp-590) · TheDuckman（Dr Bright） · 中文分部存档
- [SCP-049 疫医](https://scp-wiki.wikidot.com/scp-049) · Gabriel Jade / djkaktus
- [SCP-087 楼梯间](https://scp-wiki.wikidot.com/scp-087) · Zaeyde
- [SCP-096 害羞的人](https://scp-wiki.wikidot.com/scp-096) · Dr Dan
- [SCP-079 旧人工智能](https://scp-wiki.wikidot.com/scp-079) · 作者不详
- [SCP-682 不灭孽蜥](https://scp-wiki.wikidot.com/scp-682) · Dr Gears / Epic Phail Spy
- [SCP-3008 无限宜家](https://scp-wiki.wikidot.com/scp-3008) · Mortos
- [SCP-001 破晓之时](https://scp-wiki.wikidot.com/shaggydredlocks-proposal) · S. D. Locke · 001 提案
- [SCP-427 洛夫克拉夫特吊坠](https://scp-wiki.wikidot.com/scp-427) · Dr Ouros
- [SCP-999 痒痒怪](https://scp-wiki.wikidot.com/scp-999) · ProfSnider

原作署名另见 [SCP Wiki 署名表](https://scp-wiki.wikidot.com/attribution-metadata)。中文译者及原站图片的来源与许可见应用内各篇「资料来源」和页面历史。正文与改编图文按 [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/deed.zh-hans) 共享。

**配乐**　Hania Rani《Glass》、L1VET..《scarlet》、心动收音机《怪物之歌（纯音版）》。音乐权利归各自权利人所有，以上图文许可不涵盖配乐，仅限本地阅读终端内置播放。

**仓库说明**　本仓库（`scp-journal-downloads`）仅用于面向公众免登录分发编译后的客户端与终端使用文档，项目源代码仓库保持私有。

</details>
