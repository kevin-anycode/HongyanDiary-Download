<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="鸿雁日记：Windows 本地离线日记本，包含日记、电子表格与密码锁">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-2F6FEB?style=flat-square" alt="Windows 10 / 11">
  <img src="https://img.shields.io/badge/offline-100%25-3C8F7B?style=flat-square" alt="完全离线">
  <img src="https://img.shields.io/badge/version-v1.0.0-2F6FEB?style=flat-square" alt="v1.0.0">
</p>

<p align="center">
  <b><a href="https://github.com/kevin-anycode/HongyanDiary-Download/releases/latest">⬇ 下载最新安装包</a></b>
  &nbsp;·&nbsp;
  <span>Windows 10 / 11 · 免安装运行时 · 不需要账号</span>
</p>

> 本仓库只放**安装包与使用说明**，源码不公开。

## 它是什么

鸿雁日记是一款 Windows 单机日记应用：写日记、贴 Excel 表格、设密码锁，**不联网、不上传、不需要账号**，
所有内容都保存在这台电脑的一个文件夹里。

<p align="center">
  <img src="./assets/readme/screenshot-home.png" width="100%" alt="今日页：日期、心情、天气与正文编辑器">
</p>

<table>
  <tr>
    <td width="50%"><img src="./assets/readme/screenshot-timeline.png" alt="时间轴：按日期倒序的日记列表与编辑区"></td>
    <td width="50%"><img src="./assets/readme/screenshot-sheets.png" alt="电子表格：从 Excel 粘贴数据并用公式求和"></td>
  </tr>
  <tr>
    <td align="center"><sub>时间轴：列表 + 编辑器</sub></td>
    <td align="center"><sub>电子表格：粘贴 Excel、公式求和</sub></td>
  </tr>
</table>

## 能做什么

- **写作**：今日页打开就能写，标题、正文、心情、天气、标签在一屏；停笔自动保存。
- **编辑**：富文本、图片四角拖拽缩放、表格增删行列与整格底色；右键还有剪切/复制/粘贴。
- **整理**：时间轴、日历、分类、标签、收藏、搜索、统计（写作曲线、心情分布、常用标签）。
- **电子表格**：从 Excel / WPS 直接粘贴，支持 `SUM` `AVERAGE` `IF` 等常用公式，可导出 CSV。
- **安全**：本机密码锁定，连续输错 5 次会锁定并显示机器码；忘记密码可联系作者解锁。
- **搬家**：导出 `.hydiary` 迁移包，换电脑导入即可；也可以直接把数据目录换到别的盘。
- **外观**：4 套主题、6 种强调色、舒适/紧凑密度、5 档字号、侧边栏折叠、专注模式。

## 安装

1. 打开 **[Releases](https://github.com/kevin-anycode/HongyanDiary-Download/releases/latest)**，下载 `HongyanDiary-Setup-*.exe`；
2. 双击安装（按当前用户安装到 `%LOCALAPPDATA%\Programs\HongyanDiary`，不需要管理员权限）；
3. 从开始菜单或桌面快捷方式启动。

系统要求：Windows 10 19041+ / Windows 11（x64）。已自带 .NET 与 Windows App SDK 运行时，不用另装。

### 如果提示「智能应用控制已阻止可能不安全的应用」

安装包没有商业代码签名，Windows 11 开启「智能应用控制（SAC）」的电脑会拦住它，而且对话框里没有「仍要运行」。解决：

1. 开始菜单搜索 **Windows 安全中心** 并打开；
2. 左侧 **应用和浏览器控制** → **智能应用控制设置**；
3. 选择 **关闭**，确认；
4. 重新双击安装包。

> 关闭后系统不允许再直接开启（微软的限制，只有重装/重置 Windows 才恢复）。如果是公司电脑且选项是灰的，请联系 IT 管理员。

## 数据与隐私

- 数据目录：`%LOCALAPPDATA%\HongyanDiary`（`data\diary.db`、`media\`、`backups\`、`settings.json`、`security.dat`）
- 应用不发起任何网络请求，不收集任何信息；卸载只删程序，会询问是否一并删除日记数据（默认保留）。
- 密码保护的是应用入口，SQLite 文件本身未加密；要防物理拷贝，请配合 BitLocker / EFS。

## 常见问题

**换电脑后日记还在吗？** 用「迁移与备份 → 导出迁移包」，在新电脑导入即可；密码也会一起带过去。

**忘记密码怎么办？** 锁屏页复制机器码，联系作者 QQ 394808300，付费获取与本机绑定的解锁码（100 元 / 次），解锁后重设密码，日记不会丢。

**卸载会删掉日记吗？** 不会，卸载程序只删应用本身，数据需要你自己处理。

---

作者：Anycode · QQ：394808300
