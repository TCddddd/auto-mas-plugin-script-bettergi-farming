<!-- auto-mas:i18n
{"display_name_i18n":{"de_DE":"BetterGI锄大地","sv_SE":"BetterGI锄大地","zh_TW":"BetterGI锄大地","zh_CN":"BetterGI锄大地","en":"BetterGI锄大地","ja":"BetterGI锄大地"},"description_i18n":{"de_DE":"Eine Variante des BetterGI-Adapters für AUTO-MAS mit Fokus auf BetterGI-Farming-Aufgaben; enthält derzeit alle Funktionen des BetterGI-Adapters.","sv_SE":"En variant av BetterGI-adaptern för AUTO-MAS med fokus på BetterGI-farmningsuppdrag. Innehåller för närvarande BetterGI-adapterns alla funktioner.","zh_TW":"BetterGI 專項的衍生版本，專注於 BetterGI 的鋤大地任務，目前版本完整承接 BetterGI 專項能力。","zh_CN":"BetterGI 专项的衍生版本，专注于 BetterGI 的锄大地任务，当前版本完整承接 BetterGI 专项能力。","en":"A derivative of the BetterGI adapter for AUTO-MAS focused on BetterGI farming runs, currently carrying all BetterGI adapter features.","ja":"BetterGI アダプターの派生版で、BetterGI の農地任務に特化しています。現在は BetterGI アダプターの全機能を引き継いでいます。"},"tags_i18n":{"de_DE":["Genshin Impact","Skriptadapter"],"sv_SE":["Genshin Impact","Skriptadapter"],"zh_TW":["原神","腳本轉接"],"zh_CN":["原神","脚本适配"],"en":["Genshin Impact","Script adapter"],"ja":["原神","スクリプト"]}}
-->

<h1 align="center">AUTO-MAS · BetterGI锄大地</h1>

<p align="center">BetterGI 专项的衍生版本，专注于 BetterGI 的锄大地任务，当前版本完整承接 BetterGI 专项的全部功能。</p>

<p align="center">
  <a href="https://github.com/TCddddd/auto-mas-plugin-script-bettergi-farming/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/TCddddd/auto-mas-plugin-script-bettergi-farming?style=flat-square"></a>
  <a href="https://github.com/TCddddd/auto-mas-plugin-script-bettergi-farming/forks"><img alt="Forks" src="https://img.shields.io/github/forks/TCddddd/auto-mas-plugin-script-bettergi-farming?style=flat-square"></a>
  <a href="https://github.com/TCddddd/auto-mas-plugin-script-bettergi-farming/commits/main"><img alt="最近提交" src="https://img.shields.io/github/last-commit/TCddddd/auto-mas-plugin-script-bettergi-farming?style=flat-square"></a>
  <a href="https://github.com/TCddddd/auto-mas-plugin-script-bettergi-farming/graphs/contributors"><img alt="贡献人数" src="https://img.shields.io/github/contributors/TCddddd/auto-mas-plugin-script-bettergi-farming?style=flat-square"></a>
  <a href="https://github.com/TCddddd/auto-mas-plugin-script-bettergi-farming/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/TCddddd/auto-mas-plugin-script-bettergi-farming/ci.yml?style=flat-square"></a>
  <a href="https://pypi.org/project/auto-mas-bettergi-farming-adapter/"><img alt="PyPI" src="https://img.shields.io/pypi/v/auto-mas-bettergi-farming-adapter?style=flat-square"></a>
  <a href="https://github.com/TCddddd/auto-mas-plugin-script-bettergi-farming/blob/main/LICENSE"><img alt="许可证" src="https://img.shields.io/github/license/TCddddd/auto-mas-plugin-script-bettergi-farming?style=flat-square"></a>
</p>

<!-- maintainers:start -->
**主要负责人**　[@TCddddd](https://github.com/TCddddd)
<!-- maintainers:end -->

## 功能介绍

BetterGI锄大地基于 BetterGI 专项派生，当前版本保留 BetterGI 专项的全部能力。

为各账号选择《原神》客户端和 BetterGI 一条龙配置，再由 AUTO-MAS 按队列安排运行。已有托管升级后沿用原账号、队列和配置目录，可继续管理配置备份。

## 首次使用

1. 在插件中心启用 BetterGI锄大地，创建托管并选择 BetterGI 安装目录。
2. 打开账号页，选择《原神》客户端，配置一条龙任务。
3. 先手动运行并查看任务报告，再安排定时调度。

## 问题反馈

遇到问题或有功能建议，请前往 [BetterGI锄大地 Issues](https://github.com/TCddddd/auto-mas-plugin-script-bettergi-farming/issues) 反馈。

## 参与贡献

先阅读[插件开发与调试](https://doc.auto-mas.top/developer/plugins/fundamentals/develop.html)。插件源码位于 [src](https://github.com/TCddddd/auto-mas-plugin-script-bettergi-farming/tree/main/src)，SDK 和第三方依赖见 [pyproject.toml](https://github.com/TCddddd/auto-mas-plugin-script-bettergi-farming/blob/main/pyproject.toml)。历次更新见[更新日志](https://github.com/TCddddd/auto-mas-plugin-script-bettergi-farming/blob/main/CHANGELOG.md)。

<details>
<summary>开发、测试与发布说明</summary>

桌面分身写回剩余天数和同步节点报告模式需要包含[主仓 #2630](https://github.com/AUTO-MAS-Project/AUTO-MAS/pull/2630) 的宿主。

### 发布验收

CI、演练和发布按插件声明的 `auto-mas-core` 依赖匹配主仓 SDK 标签。手动运行 `publish.yml` 可在 Windows 和 Linux 上严格验收，不会上传 PyPI。

</details>

## 关于

本项目派生自 [AUTO-MAS-Project/auto-mas-plugin-script-bettergi](https://github.com/AUTO-MAS-Project/auto-mas-plugin-script-bettergi)（基线版本 `2.0.5.261230`），沿用其 AGPL-3.0-or-later 许可证。

### 特别鸣谢

- 感谢 BetterGI 开发者维护《原神》一条龙和原生配置工具。

### 贡献者

感谢以下贡献者对本项目做出的贡献

<a href="https://github.com/TCddddd/auto-mas-plugin-script-bettergi-farming/graphs/contributors">

  <img src="https://contrib.rocks/image?repo=TCddddd/auto-mas-plugin-script-bettergi-farming" />

</a>

### Star History

[![仓库 Star 趋势](https://api.star-history.com/chart?repos=TCddddd/auto-mas-plugin-script-bettergi-farming&type=date)](https://www.star-history.com/?repos=TCddddd/auto-mas-plugin-script-bettergi-farming&type=date)

### 官方社区

欢迎加入 AUTO-MAS 项目组官方社群！

- QQ 交流群：[957750551](https://qm.qq.com/q/bd9fISNoME)
- QQ 开发者交流群：[1094208135](https://qm.qq.com/q/MJYbfjwScM)
- Telegram：[@AUTO_MAS_top](https://t.me/AUTO_MAS_top)
