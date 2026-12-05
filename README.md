# YesAPI Desktop

基于 [DSH Desktop](https://github.com/dataelement/dsh-desktop) 0.15.0 自编译的 **YesAPI 内置版**客户端（Windows x64）。

> 这是一个临时分发仓库，用于给 yesapi.online 的用户下载安装包。验证完成后可直接删除。

## 下载

[**v0.15.0-yesapi.1 → yesapi-desktop-windows-x64-setup.exe**](https://github.com/showhelloworld/yesapi-desktop/releases/download/v0.15.0-yesapi.1/yesapi-desktop-windows-x64-setup.exe)

| 项目 | 值 |
| --- | --- |
| 大小 | 338,785,353 字节（约 324 MB） |
| SHA256 | `bd9dae7eec08b7d72f8d784622f2387005d56cb6096998c431905880e3e2ad19` |
| MD5 | `d7f612854b7d91318cca74d162dbec9e` |

## 安装

1. 双击 `yesapi-desktop-windows-x64-setup.exe`。
2. 未做代码签名，Windows SmartScreen 会拦截：点「更多信息」→「仍要运行」。
3. 安装完成后打开，首次启动若检测到网页版数据会询问是否导入，选「从空白开始」最干净。

## 装完自查三项

- 侧栏底部是 `Y 登录 YesAPI`
- 首页大标题是「连接你的 AI 模型」
- 设置第一项是「YesAPI 账号」，站点地址预填 `https://yesapi.online`

三项都在，说明内置插件已加载。

## 与官方 DSH Desktop 的区别

| | 官方版 | 本包 |
| --- | --- | --- |
| 插件安装方式 | 用户手动装 | 内置进安装包 |
| 账号体系 | DeepSeek 官方 | YesAPI（yesapi.online） |
| userData 目录 | `%APPDATA%\dsh-desktop` | `%APPDATA%\yesapi-desktop` |
| 自动更新 | 跟随官方 feed | 已关闭 |

两套数据完全隔离，装了本包不影响已有的 `.dsh` 会话。

## 构建来源

- 上游：`dataelement/dsh-desktop` v0.15.0（MIT）
- 集成层：`yesapi-dsh-builtin/builtin/`，幂等脚本 `apply-builtin.mjs`
- 关键改动：`package.json` 的 `dshDesktopHostPlugins` 注入 `@yesapi/dsh-plugin-core`、`dshDesktopIdentity` 改品牌、`dshDesktopUpdatesDisabled` 关更新、`publish: []`

## 已知限制

- 未签名，无 EV 证书
- 未做 macOS 构建
- Office 技能探针在构建时被跳过（`YESAPI_SKIP_OFFICE_VERIFY=1`）
