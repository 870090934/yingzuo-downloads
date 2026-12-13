# 映作 0.1.67.149 Windows 公测版

**[下载 Windows x64 公测安装包](https://github.com/870090934/yingzuo-downloads/releases/download/v0.1.67.149/Yingzuo-0.1.67.149-Windows-x64.zip)** · [SHA-256 校验文件](https://github.com/870090934/yingzuo-downloads/releases/download/v0.1.67.149/SHA256SUMS.txt) · [历史版本](https://github.com/870090934/yingzuo-downloads/releases)

适用于 Windows x64 和 Chrome。请准备 Node.js 24 或更高版本（含 npm）及 Codex。安装连接器时需要联网从 npm 下载锁定版本的图片解码库。各模型通道请使用自己的账号或配置。

## 本次更新

- 人物卡可在选择窗内多选同框，首位为主人物。三视图支持上传、拖入、粘贴和自定义生成提示词。
- 新增正文提示词库，支持快速保存、搜索、填入和追加常用片段。
- 删除参考分组时保留资产库原图。已勾选样片时可以留空正文生成。
- 改进 EvoLink 任务状态查询和成图下载。短暂断线后会尝试核对原任务，不会自动重新提交生成。

## 从旧版升级

1. 等待正在运行的任务结束，关闭映作页面。保留原来的 Chrome 用户资料和扩展目录，**不要卸载扩展**。
2. 将新版 ZIP 完整解压到新文件夹。双击新版的 `安装连接器.cmd`，确认连接器安装成功。本次更新包含连接器改动。
3. 用新版 `extension` 文件夹中的内容覆盖原扩展目录内的同名文件。保持原目录路径不变。
4. 打开 `chrome://extensions`，在映作卡片上点「重新加载」。确认版本为 `0.1.67.149`，再进入映作设置检查本机连接。

## 首次安装

1. 下载 Windows x64 安装包，完整解压到固定目录。GitHub 自动生成的 Source code 压缩包不含安装程序。
2. 双击 `安装连接器.cmd`，确认连接器安装成功。
3. 打开 `chrome://extensions`，开启「开发者模式」，点「加载已解压的扩展程序」，选择解压目录中的 `extension`。
4. 打开映作，在设置中检查本机连接器并配置需要的通道。

扩展 ID 为 `njiggaadepdfngcneidcciogcaiacpnc`。可在下载目录用 PowerShell 执行 `Get-FileHash .\Yingzuo-0.1.67.149-Windows-x64.zip -Algorithm SHA256`，与同版 `SHA256SUMS.txt` 核对。
