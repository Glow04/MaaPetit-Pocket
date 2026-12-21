<h1 align="center">MaaPetit 口袋版</h1>

<p align="center"><strong>MaaPetit Pocket</strong> · 手机上的《星布谷地》离线图鉴</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/Glow04/MaaPetit-Pocket?style=flat-square&label=release" alt="release">
  <img src="https://img.shields.io/badge/license-AGPL--3.0--only-2f7d57?style=flat-square" alt="license">
  <img src="https://img.shields.io/badge/upstream-MaaPetit%20v0.3.0--beta.4-555?style=flat-square" alt="upstream">
  <img src="https://img.shields.io/badge/mobile-single%20HTML-2f7d57?style=flat-square" alt="single HTML">
</p>

<p align="center">
  <a href="maapetit-pocket.html"><b>直接下载单文件 HTML</b></a>
  ·
  <a href="https://github.com/Glow04/MaaPetit-Pocket/releases/latest">查看 Releases</a>
</p>

<p align="center">
  <a href="#项目介绍">项目介绍</a> ·
  <a href="#功能亮点">功能亮点</a> ·
  <a href="#下载与使用">下载与使用</a> ·
  <a href="#更新日志">更新日志</a> ·
  <a href="#许可证与来源">许可证</a>
</p>

---

## 项目介绍

MaaPetit 口袋版把 [MaaPetit](https://github.com/architect9331/MaaPetit) 的图鉴与规划工作台做成了一个可以直接在手机浏览器打开的单文件 HTML。

> 一个 HTML，装下 17 种作物、93 色花朵、165 道料理和三本图鉴。

适合想随时查配方、规划种植和杂交、翻料理与生物资料的玩家：不连接游戏，不需要电脑端 MaaPetit 运行，也没有账号和后端。核心查询、计算和本地记录可以离线使用。

### 界面预览

<table>
  <tr>
    <td align="center" width="50%">
      <a href="screenshots/crop.jpg"><img src="screenshots/crop.jpg" width="280" alt="作物与堆肥"></a><br>
      <sub><b>作物与堆肥</b> · 阵型与焕彩果王、诱变、肥料 N-P-K 和菜市</sub>
    </td>
    <td align="center" width="50%">
      <a href="screenshots/flower.jpg"><img src="screenshots/flower.jpg" width="280" alt="花朵杂交"></a><br>
      <sub><b>花朵杂交</b> · 花朵图鉴、排阵计算和染发速查</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="screenshots/cooking.jpg"><img src="screenshots/cooking.jpg" width="280" alt="料理食谱"></a><br>
      <sub><b>料理食谱</b> · 165 道料理的图鉴、筛选和本机记录</sub>
    </td>
    <td align="center" width="50%">
      <a href="screenshots/settings.jpg"><img src="screenshots/settings.jpg" width="280" alt="设置与备份"></a><br>
      <sub><b>设置与备份</b> · 默认主页、主题、本机进度导出/导入/清空</sub>
    </td>
  </tr>
</table>

## 功能亮点

- **作物与堆肥**：17 种作物、153 种果实、68 种焕彩果王；九宫格诱变、5 档保底、肥料 N-P-K 凑档/溢出、菜市行情和 1~12 级种植路线。
- **花朵杂交**：14 个花系 93 色；花朵图鉴、配方与收集进度、空间与数量双约束排阵计算、染发速查。
- **料理食谱**：165 道料理的图鉴与筛选；可按食材、友邻礼物、解锁/熟练度条件筛选，收集与状态记录保存在本机。
- **三本手册**：10 位友邻、317 种生物、45 座星屿；跨手册跳转、本地标记收集/结识/到访。
- **手机操作**：底部快捷栏、默认第一屏、命令面板搜索、页面保活、顶部标签点击/左右滑动切换、转场动画、明暗主题。
- **本机数据**：收集记录、料理记录等保存在当前浏览器，支持导出、导入和清空。

## 下载与使用

1. 下载 [maapetit-pocket.html](maapetit-pocket.html)。
2. 用手机浏览器打开，图鉴、计算与本地记录即可离线使用。
3. 物品图标第一次显示需要联网加载，之后会随浏览器缓存保留。
4. 换设备或清理站点数据前，在「设置与备份」里导出进度。

当前版本：**0.9.0**；上游基线：**MaaPetit v0.3.0-beta.4**（应用版本 `2.7.1-maapetit.35`，commit `854ebd5ef305`）。

## 数据与备份

- HTML 文件本身不带进度数据。新设备或新浏览器打开时，展示的是空进度。
- 同一浏览器里看到的收集、料理记录，来自之前保存在当前浏览器 `localStorage` 中的本机数据。
- 设置页提供导出、导入和清空；清理站点数据也会清空这些记录。

## 说明

- 这是一个手机上的查询 HTML，不包含需要电脑端助手的其他功能。
- 不连接游戏、不读取游戏内存，也不控制游戏；不是游戏修改器或外挂。
- 物品图标来自 `patchwiki.biligame.com`，首次显示需要联网加载。

## 更新日志

- **0.9.0**：项目统一命名为 **MaaPetit 口袋版**（英文 **MaaPetit Pocket**）；GitHub 仓库更名为 `MaaPetit-Pocket`，应用标题、PWA 名称、README 和 Release 同步更新。
- **0.8.0**：移除依赖电脑端助手的入口与操作，只保留手机端可用的查询、计算、本地标记与备份。
- **0.7.0**：首次发布，基于 MaaPetit v0.3.0-beta.4 的单文件手机查询 HTML。

## 许可证与来源

- 本项目是 [MaaPetit](https://github.com/architect9331/MaaPetit) 的修改版/派生版，按 **AGPL-3.0-only** 发布。
- 许可证全文见 [LICENSE](LICENSE)，对应的 Release 也附有同一份许可证。
- 上游图鉴数据、配方与计算规则归原作者及贡献者所有；游戏名称、图标与素材权利归相应权利人。

<p align="center"><sub>如果这个项目对你有帮助，欢迎点一个 ⭐ Star 支持维护。</sub></p>
