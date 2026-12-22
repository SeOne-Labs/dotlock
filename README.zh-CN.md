<p align="center"><img src="assets/dotlock.png" width="88" alt="DotLock"></p>

<h1 align="center">DotLock</h1>

<p align="center"><a href="README.md">English</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.zh-CN.md">简体中文</a></p>

在本地加密保险库中管理环境变量。先比较开发、预发布和生产环境，再复制选定的变量。

**[下载 Windows x64 版 · v0.5.0](https://github.com/SeOne-Labs/dotlock/releases/download/v0.5.0/DotLock_0.5.0_x64-setup.exe)**

> 安装程序未签名。请与发布页的 SHA-256 校验值核对。此版本未启用自动更新。

[Releases](https://github.com/SeOne-Labs/dotlock/releases) · [Security](SECURITY.md) · [SeOne Labs](https://github.com/SeOne-Labs)

## 赞助 DotLock

[![Saweria](https://img.shields.io/badge/Saweria-FFB627?style=for-the-badge&logoColor=black)](https://saweria.co/xseone) [![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/xseone)

[通过 Saweria 捐赠](https://saweria.co/xseone) · [请我喝杯咖啡](https://buymeacoffee.com/xseone)

## 快速入门

1. 使用至少 12 个字符的独立主密码创建保险库。主密码无法重置。
2. 选择 **New project**，打开 Development，点击 **Import .env** 并尝试下方示例。原文件会保留在磁盘上。

   ```dotenv
   PORT=3000
   LOG_LEVEL=debug
   ```

3. 打开 **Compare**，按 **Ctrl+Shift+P**，选择 **Sync variables**。选择 Staging 和 PORT，检查后确认。Production 保持不变。
4. 通过 **Version history** 撤销更改。每个项目的加密历史最多保留 100 次变量更改，包括旧值。按 **Ctrl+L** 锁定保险库。

## 备份和恢复

选择 **Encrypted backup**，将下载目录中的 .age 文件移至安全位置。在空白用户配置中选择 **Restore encrypted backup**，输入备份时使用的密码进行测试。恢复操作不会覆盖已有保险库。

> 剪贴板历史可能保留复制的值。DotLock 尚未经过独立安全审计。请先使用测试数据。

## CLI

命令行会独立请求主密码，无需桌面端设备验证。将 Demo 替换为项目名。目标环境缺少变量时 check 返回 1。export 输出变量名和空值。run 将变量传给子进程及其后代。请仅运行可信程序。

```sh
dotlock diff --project Demo --env development --to staging
dotlock check --project Demo --env staging --to production
dotlock export --example --project Demo --env development
dotlock run --project Demo --env development -- node server.js
```

## MCP

选择 **Export schema**，将变量名 JSON 数组保存为 schema.json。共享前请检查内容。按照下方示例配置 stdio 客户端，并将两个路径替换为绝对路径。

```json
{
  "mcpServers": {
    "dotlock": {
      "command": "/path/to/dotlock",
      "args": ["mcp", "/path/to/schema.json"]
    }
  }
}
```

`list_keys` · `missing_keys`

工具读取静态列表。重命名变量后请重新导出。切勿向 MCP 提供保险库或 .env 文件。变量名可能泄露项目细节。
