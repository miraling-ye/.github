<div align="center">

<img src="./assets/banner.png" alt="星泠的魔法铺 · miraling-ye" width="100%" />

<br />

# 星泠的魔法铺

<sub>✦ 欢迎推开 <b>miraling-ye</b> 的木门 ✦</sub>

<p>
叮铃——货架上摆着几个刚捣鼓好的小魔法，拿去试试看吧。
</p>

</div>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## ✦ 货架上的藏品

### 01 · [泠宝让声音更加清晰的魔法](https://github.com/miraling-ye/All_To_DSD_RE_private)

> 编号：`All_To_DSD` &nbsp;·&nbsp; 类别：声音炼金 &nbsp;·&nbsp; [获取发布版 (Releases)](https://github.com/miraling-ye/All_To_DSD_RE_private/releases)

传说在数字信号的旷野里，每一首被压缩和转码过的歌，边缘都容易沾上一层看不见的细沙与噪点。  
泠宝在铺子最安静的角落架起了一只小坩埚，把原本棱角分明的 PCM / FLAC 声音碎片轻轻投入其中，念出校准过的升频咒语，把多余的高频杂音一一拂去，最终凝结成温润清透的 DSF 母带结晶。

只要戴上耳机，就能听见魔法生效时，背景悄然褪去、人声与细节重新浮现的那个瞬间。

<details>
<summary>掀开羊皮纸 · 查看现实技术说明</summary>

<br />

- **项目仓库**：[miraling-ye/All_To_DSD_RE_private](https://github.com/miraling-ye/All_To_DSD_RE_private)（含最终技术结论与 Releases 可执行程序）
- **核心目标**：FLAC / WAV → DSF（DSD64 / 128 / 256 / 512）转换器，完整复刻 FiiO JM21 播放器「All To DSD」数字处理链，已完成与真机数字域逐字节对拍、真机模拟输出频谱及独立第三方 DSD DAC 解码验证。
- **主要特性**：
  - Releases 提供开箱即用的 `flac2dsf.exe`（Windows x64 静态链接，无运行时依赖）
  - 支持实时流式处理与流式落盘（端到端延迟约 12 ms）
  - 支持采集系统音频并以 WASAPI 独占 RAW 模式直接输出 DSD 至声卡
  - 内置 `--web` 本地网页界面入口

</details>

<br />

### 02 · [泠宝的雪王贴贴显影魔法](https://github.com/miraling-ye/Mixue-diy)

> 编号：`Mixue-diy` &nbsp;·&nbsp; 类别：像素显影 &nbsp;·&nbsp; [获取发布版 (Releases)](https://github.com/miraling-ye/Mixue-diy/releases)

在魔法铺靠窗的那张木桌上，放着一台只吃黑白星尘的小小显影机。  
无论是喜欢的角色立绘、随手拍下的光影，还是心里偷偷藏着的小涂鸦，只要轻轻放进托盘里，泠宝就会用细密的像素星点与柔顺的素描线条替它重新描边，定格成一张刚刚好 `900×1230` 的素白印记——然后悄悄贴在你手里的那杯甜甜奶茶上。

<details>
<summary>掀开羊皮纸 · 查看现实技术说明</summary>

<br />

- **项目仓库**：[miraling-ye/Mixue-diy](https://github.com/miraling-ye/Mixue-diy)（仅限个人学习与技术研究，严禁任何商用）
- **核心目标**：将任意图片转换为符合蜜雪冰城 DIY 杯贴规格（`900×1230` / 1-bit 灰度 / `203 DPI`）的 PNG，支持 PC 全链路出图与个人作品上传管理。
- **主要特性**：
  - 提供 Go 单文件版（内嵌极简 WebUI）与 Android 客户端，Releases 可直接下载
  - 内置 Atkinson 艺术抖动、智能线稿（Sauvola + Sobel）、全局二值与复古点阵 4 种转换方案
  - 严格遵守合规边界：人机滑块始终由本人手动完成，凭证仅存内存不落盘

</details>

<!-- 未来新增藏品时，可复制上方「### 02 · ...」到「</details>」区块继续往货架上摆放 -->

<br />

> *更多小物件正在熬制中……*

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## ✦ 关于这间铺子

**miraling-ye** 这个名字，取自「星泠耶」与「泠妹妹」。  
有些时候人会走过一段安静的低谷，建这间小铺子的初衷，也是想把那些想留住的微光收进仓库里，慢慢打磨，慢慢往前走。

如果想翻翻铺子的世界观设定、藏品小故事和杂七杂八的笔记，柜台角落里放着一本 [**星泠的魔法铺手账 (`grimoire`)**](https://github.com/miraling-ye/grimoire)。

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## ✦ 门铃与留信

如果哪天你路过这里，也对声音、小工具或某个奇怪的念头感兴趣，欢迎在对应的仓库里留个 Issue 或 PR——门一直开着。

<!-- 如需展示更多入口，可取消注释并填入链接：
- 📺 Bilibili：[星泠耶](#)
- ✉️ 联系邮箱：`your-email@example.com`
-->

<br />

<div align="center">
  <img src="./assets/mascot-footer.png" alt="星泠的魔法铺小狐狸" width="380" />
  <br />
  <sub>✧ 愿你在安静的夜晚，也能听见清晰的星光 ✧</sub>
</div>
