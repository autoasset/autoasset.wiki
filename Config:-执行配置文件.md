## variables

> 变量配置

内置变量集:

| 支持版本 | 变量名 | 描述 |
| ------------------------------------ | -------------------------------------------------- | ---- |
| 27 | ${autoasset.date.now} | 获取当前时间 |
| 27 | ${autoasset.date.format} | 设置时间格式, 默认为 yyyy-MM-dd HH:mm:ss |
| 27 | ${autoasset.git.branch.current} | 获取当前 Git Branch 名称 |
| 27 | ${autoasset.git.branch.current.number} | 获取当前 Git Branch 名称中的数字部分 |
| 27 | ${autoasset.git.tag.max.number} | 获取远端 Git Tags 中最大的数字, 未创建分支为 0 |
| 27 | ${autoasset.git.tag.next.number} | 获取远端 Git Tags 中最大的数字 + 1, 未创建分支为 1 |
| 28 | ${autoasset.git.commit.current.hash} | 获取当前 Git Commit hash |
| 28 | ${autoasset.git.commit.current.author} | 获取当前 Git Commit 作者信息 |
| 28 | ${autoasset.git.commit.current.date} | 获取当前 Git Commit 提交日期 |
| 28 | ${autoasset.git.commit.current.message} | 获取当前 Git Commit 提交信息 |
| 34 | ${autoasset.git.remote.url} | 获取远程 URL |
| 35 | ${recommend.package.name} | 获取当前 git URL 后缀名/根文件夹名 |
| 35 | ${recommend.package.name(.camelCase)} | 获取当前 git URL 后缀名/根文件夹名(驼峰命名) |
| 35 | ${recommend.package.name(.snakeCase)} | 获取当前 git URL 后缀名/根文件夹名(下划线分割命名) |
| 45 | ${autoasset.git.tag.max.version} | 按照 Semantic Versioning 格式, 过滤出最大的版本号 |
| 45 | ${autoasset.git.tag.next.majorVersion} | 按照 Semantic Versioning 格式, Major 位数字 +1 |
| 45 | ${autoasset.git.tag.next.minorVersion} | 按照 Semantic Versioning 格式, Minor 位数字 +1 |
| 45 | ${autoasset.git.tag.next.patchVersion} | 按照 Semantic Versioning 格式, Patch 位数字 +1 |

支持覆盖的系统变量

```
  [27] autoasset.date.format: yyyy-MM-dd
  [40] recommend.package.name: as-asset
  [40] recommend.package.name(.camelCase): as-asset-camel
  [40] recommend.package.name(.snakeCase): as-asset-snakeCase
```

自定义变量:

- 格式: <#key#>: <#value#>

- 使用: 在文本中插入${<#key#>}, 则在使用到该变量时自动替换.

- tips: 支持嵌套定义, 例如:

  ```yaml
  variables:
    MessageVersion: ${autoasset.git.tag.max.number}
    Message: ${MessageVersion}
  ```

- 范围: 只在以下两种情况下 `variables` 失效.

  - 不适用: mode 中 <xxx>: <name>, 需要搜索的任务名需要明确.
  - 不适用: tidy 中 copies 输入的文本内容. 因为直接复制文件,不读取内容, 需要替换可以使用`create`代替.

## mode

> 任务编排模块, 由上至下依次执行任务.

- `download: <name>`: 执行 `download` 模块中同名任务.
- `tidy: <name>`: 执行 tidy模块中同名任务.
- `xcassets`: 执行 iOS中xcassets 资源文件处理模块任务.
- `cocoapods`: 内置的 cocoapods 校验上传模块.
- `config: <name>`: 执行 `configs` 模块中同名任务.
- `bash: <command>`: 执行 bash 语句.
