# Windows Package Manager 社区仓库

[English](README.md)

本仓库是 normlanguage 维护的 [microsoft/winget-pkgs 上游仓库](https://github.com/microsoft/winget-pkgs)的 fork。这里的说明介绍上游 Windows Package Manager 社区仓库；提交规范和法律条款请以[上游英文文档](https://github.com/microsoft/winget-pkgs)为准。

本仓库包含 **Windows Package Manager** 默认软件源的清单文件。欢迎为喜爱的应用提交清单。

> [!IMPORTANT]
> 目前安装程序必须是 MSIX、MSI、APPX、MSIXBundle、APPXBundle 或 .exe 应用安装程序。也支持字体文件（.ttf、.ttc、.otf、.otc 和 .fnt），但目前尚不接受社区为字体提交清单。不支持基于脚本的安装程序。

**Windows Package Manager** 是面向命令行的[开源客户端](https://github.com/microsoft/winget-cli)。若要了解提供私有 WinGet 包托管服务的私有仓库，请参见[私有仓库](doc/private/README.md)。

## 文档

详细内容见[总览](doc/README.md)。常见主题包括：

* [编写清单](doc/README.md#authoring-a-manifest)
* [测试清单](doc/README.md#testing-a-manifest)
* [首次贡献者清单](doc/FirstContribution.md)
* [提交清单](doc/README.md#submitting-a-manifest)
* [申请新包](doc/Issues.md#Request-a-New-Package)
* [申请新版本](doc/Issues.md#Request-a-New-Package-Version)

## 贡献

项目欢迎贡献与建议。多数贡献要求签署 Contributor License Agreement（CLA），确认贡献者有权授予使用其贡献的相关权利。详情见 https://cla.opensource.microsoft.com。提交拉取请求后，CLA bot 会自动判断是否需要签署，并通过状态检查或评论提示；按 bot 指引操作即可。在采用该 CLA 的 Microsoft 仓库中只需完成一次。

项目遵循 [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/)。如有其他问题或意见，请参阅[行为准则常见问题](https://opensource.microsoft.com/codeofconduct/faq/)、联系 [opencode@microsoft.com](mailto:opencode@microsoft.com)，或阅读[上游贡献文档](CONTRIBUTING.md)。

不得提交在适用第三方条款下被禁止链接、或以其他方式侵犯第三方权利的材料。相关法律文本以[上游英文 README](https://github.com/microsoft/winget-pkgs/blob/master/README.md)和原始文件为准。
