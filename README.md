# Replica Studio CLI

`replica_cli.py` 是 Replica Studio 的单文件命令行客户端。支持 Python 3.11+，运行依赖为 `requests>=2.32,<3`。客户端使用独立的版本号。下载入口为 [GitHub Releases](https://github.com/yongchangwang-gt/replica-studio-cli/releases)。

## 安装和升级

在 Linux 或 macOS 上，首次安装时为 CLI 创建独立环境：

```sh
app="$HOME/.local/share/replica-studio-cli"
python3 -m venv "$app/venv" &&
  "$app/venv/bin/python" -m pip install 'requests>=2.32,<3'
```

在缺少 ensurepip 的精简 Linux 上，也可运行以下命令，用系统已有的 pip（22.3+）为独立环境安装依赖：

```sh
app="$HOME/.local/share/replica-studio-cli"
python3 -m venv --without-pip "$app/venv" &&
  python3 -m pip --python "$app/venv/bin/python" install 'requests>=2.32,<3'
```

首次安装和后续升级到 0.15.0 或更新版本都使用下面的命令。把 `version` 设为目标 Release 的版本，校验成功后才替换已安装的单文件。原先直接使用 `python replica_cli.py` 的用户也可以把校验过的脚本放回原路径。登录配置独立保存在用户配置目录。

```sh
(
  set -eu
  version=0.15.0
  app="$HOME/.local/share/replica-studio-cli"
  staging=$(mktemp -d "$app/.download.XXXXXX")
  trap 'rm -rf "$staging"' EXIT
  cd "$staging"
  base="https://github.com/yongchangwang-gt/replica-studio-cli/releases/download/v$version"
  for file in replica_cli.py replica_cli.py.sha256; do
    curl -qfsSL --proto '=https' --proto-redir '=https' "$base/$file" -o "$file"
  done
  if command -v sha256sum >/dev/null; then
    sha256sum -c replica_cli.py.sha256
  else
    shasum -a 256 -c replica_cli.py.sha256
  fi
  test "$("$app/venv/bin/python" replica_cli.py --version)" = "replica $version"
  mv replica_cli.py "$app/replica_cli.py"
)
```

Windows 用户可在 Release 页面下载两份文件，用 PowerShell 的 `Get-FileHash .\replica_cli.py -Algorithm SHA256` 对照校验文件，安装上述 Python 依赖后运行 `py replica_cli.py --version`。

## 使用

```sh
app="$HOME/.local/share/replica-studio-cli"
replica() { "$app/venv/bin/python" "$app/replica_cli.py" "$@"; }

replica --version
replica --json server-info
replica login --label "My computer"
replica --json whoami
```

`--version` 显示本机客户端版本。`server-info` 向默认服务 `https://replica-studio.upupup.today` 查询服务端版本和支持的权限，无需登录。全局选项 `--json`、`--server` 放在子命令前。

登录时在已登录工作台的浏览器中核对设备短码并勾选权限。CLI 将令牌保存在 `~/.config/replica-studio/cli.json`，在 POSIX 系统上仅本人可读写。请勿输出或分享令牌文件。付费操作需要 `run` 权限和明确的 `--yes`，删除需要 `delete` 权限和 `--yes`。

## 保存选角并生成视频

将 `JOB` 设为人物组 ID。用 `show` 查看 `job.revision`、角色编号和每个角色的 `keep_original`。将 `REV` 设为刚读到的版本，即可用 `cast` 保留 C1、C2，只替换 C3。

```sh
replica --json show "$JOB"
replica cast "$JOB" --revision "$REV" --keep C1 --keep C2 --replace C3
```

保存成功后，将返回的 `revision` 赋给 `SAVED_REV`。需要生成视频时执行：

```sh
replica run "$JOB" videos --option "revision=$SAVED_REV" --yes
```

保存选角需要授予令牌「上传」权限。`--revision` 用于避免覆盖读取后发生的其他修改。视频生成需要「跑付费步骤」权限，并由 `--yes` 明确确认。已有视频时，默认会跳过生成；确认需要重新生成时，可增加 `--option force_new=true`，这会再次调用付费服务。

选角保存需要服务端支持该操作。服务端 0.14.0 会以 `403 cli_not_allowed` 拒绝选角写入，CLI 会显示服务端错误并以失败状态退出。保存失败不会排入付费视频生成。请先使用支持选角保存的服务端，再运行后续生成命令。
