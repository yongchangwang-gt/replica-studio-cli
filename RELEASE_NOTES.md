# Replica Studio CLI 0.14.0

CLI 从这个版本起独立发布。运行 `python replica_cli.py --version` 可直接确认已安装的客户端版本；运行 `python replica_cli.py --json server-info` 可查询当前服务器版本和支持的令牌权限。

安装和升级使用相同的两份资产。下载后先用 `replica_cli.py.sha256` 校验 `replica_cli.py`，再替换原脚本。支持 Python 3.11+ 和 `requests>=2.32,<3`，沿用现有登录配置。完整步骤见[本版安装说明](https://github.com/yongchangwang-gt/replica-studio-cli/blob/v0.14.0/README.md#安装和升级)。
