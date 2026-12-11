# 映作 0.1.67.133 Windows 公测版

适用 Windows x64 与 Chrome。连接器需要 Node.js 24 或更高版本（含 npm），以及已安装的 Codex。安装连接器时会从 npm 下载固定版本的图片解码运行库。

## 首次安装

1. 下载 Release 附件里的 Windows ZIP，把全部文件解压到固定目录。Chrome 会从这里读取扩展。
2. 双击「安装连接器.cmd」。看到连接器注册回读成功后再继续。
3. 在 Chrome 打开 `chrome://extensions`，开启「开发者模式」，点「加载已解压的扩展程序」，选择解压目录里的 `extension`。
4. 点击工具栏里的映作，在设置中检查本机连接器。启用哪个模型通道，就使用自己相应的账号或配置。

已有安装请保留原扩展的目录和 Chrome 用户资料。关闭映作页面后在原目录更新扩展文件，再到扩展管理页点「重新加载」。请勿先卸载扩展，以免清除其中的本地资料。需要同步连接器时，在新 ZIP 解压目录运行「安装连接器.cmd」。

版本号为 `0.1.67.133`，固定扩展 ID 为 `njiggaadepdfngcneidcciogcaiacpnc`。可以用 PowerShell 的 `Get-FileHash -Algorithm SHA256 <ZIP 文件路径>` 对照下载页的校验文件。

## 下载文件

- **Yingzuo-0.1.67.133-Windows-x64.zip** 为完整的映作扩展与连接器安装文件。首次安装连接器时会从 npm 下载图像解码库。
- **SHA256SUMS.txt** 为安装包校验值。
[官网下载页](https://github.com/870090934/yingzuo-downloads/releases)