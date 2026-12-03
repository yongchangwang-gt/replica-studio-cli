# Replica Studio CLI 0.15.0

新增 `cast` 命令，用角色编号保存选角。通过 `show` 查看人物组 revision、角色编号和当前的 keep_original，然后用 `--revision` 提交本次修改，避免覆盖之后发生的更新。`--keep` 和 `--replace` 可以重复指定。

将 `JOB` 设为人物组 ID，`REV` 设为刚读取的 revision。以下命令保留 C1、C2，只替换 C3：

```sh
replica cast "$JOB" --revision "$REV" --keep C1 --keep C2 --replace C3
```

保存成功后，将返回的 `revision` 赋给 `SAVED_REV`。需要生成视频时执行：

```sh
replica run "$JOB" videos --option "revision=$SAVED_REV" --yes
```

视频生成需要「跑付费步骤」权限和 `--yes`。已有视频默认跳过；要明确重新生成时，增加 `--option force_new=true`，这会再次调用付费服务。选角保存需要服务端支持该操作。服务端 0.14.0 返回 `403 cli_not_allowed` 时，CLI 会保留错误并以失败状态退出，本次保存不会排入付费视频生成。请在支持选角保存的服务端上使用该命令。
