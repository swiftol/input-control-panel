# 控制面板

在 Windows 上管理已安装的输入法、语音工具和快捷键。可单独运行，不附带输入法、第三方账号或个人配置。

**1.2.0 · Windows x64**　[直接下载 EXE](https://github.com/swiftol/input-control-panel/releases/download/v1.2.0/ControlPanel.exe)　·　[便携 ZIP（含「控制面板.exe」）](https://github.com/swiftol/input-control-panel/releases/download/v1.2.0/ControlPanel-v1.2.0-Windows-x64.zip)　·　[版本说明和校验值](https://github.com/swiftol/input-control-panel/releases/tag/v1.2.0)

两种下载包含同一个程序，选其一即可。程序未签名，请核对发布页的 SHA256SUMS。旧版用户先在托盘退出，再替换原文件。若已固定到任务栏，保持原来的文件名和目录即可沿用原入口。首次使用默认暂停全局输入模式，已有用户沿用之前的选择。

## 先测试，再决定是否打开全局模式

1. 打开「测试台」，在 Windows 原生编辑框中打字。可以点「微信输入法」或「水杉输入法」切换本窗口的输入法。对应的输入法需要预先安装并在 Windows 中启用。
2. 如需两套候选，在「接力」中按顺序拖入已安装的输入法，勾选「启用原生候选切换」。该开关是全局的。默认用 Tab 换位、数字选上窗、Ctrl + 数字选下窗；可在面板里改键。输入框和各输入法的兼容性会影响结果。
3. 「打字输入」可管理 Win + 空格的列表。水杉行和测试台可打开水杉设置。切换「中日 / 中 / 日」需要另装兼容的[水杉中日混输插件](https://github.com/swiftol/msime-zhongri-plugin)，面板只调用已安装插件的设置工具，并读取实际模式。单独管理其他输入法不需要此插件。

## 其他功能

- **Win + 空格接力**：输入中切换输入法时，将尚未提交的字母交给新输入法。接力与全局原生候选切换互斥。
- **语音输入**：管理支持的语音工具、当前账号启动项和豆包语音快捷键。程序需要自行安装。部分工具的非标准安装目录可能不能自动识别。
- **其他**：查看默认浏览器，打开 Windows 默认应用设置。
- **暂停与退出**：全局模式运行时，关闭窗口会保留托盘图标。可以从托盘暂停或退出。修改系统级的输入法注册时可能需要管理员确认。

## 验证范围

发布前检查了独立 EXE 和 ZIP 解压后的程序、原生编辑框的 TSF 状态、内嵌候选辅助程序及模式按钮布局。用独立数据目录实际调用了插件的按键表工具，切换并读回三种模式。未在用户系统上改动输入法注册，未把这些检查等同于所有外部应用的兼容性实测。

## 来源与致谢

控制面板在原独立项目上更新。感谢 [Windows TSF](https://learn.microsoft.com/windows/win32/tsf/text-services-framework)、[Windows Forms](https://github.com/dotnet/winforms)、[水杉输入法](https://github.com/metasequoiaime/msime-windows) 和 [微信输入法](https://z.weixin.qq.com/)。这些产品与本项目独立发布。面板没有打包微信、水杉或其他第三方输入法，也不是厂商官方管理程序。插件开发历程和词典、翻译、Linux 输入法项目的来源见[插件致谢](https://github.com/swiftol/msime-zhongri-plugin/blob/v5.3.0-msime-0.15.0/docs/来源与致谢.md)。
