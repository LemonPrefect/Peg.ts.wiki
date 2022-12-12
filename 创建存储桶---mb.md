mb 命令用于创建存储桶。

## 命令格式

```bash
peg mb <bucket-alias> [option]
```

mb 命令包含以下可选 option：

简写|全称|用途
--|--|--
-l|--level|存储桶级别，basic：基础；standard：标准
-r|--region|存储桶地域

> 若想在 Peg 中操作以 mb 命令创建的存储桶，需要在 mb 命令成功后，使用 config add 命令在配置文件中更新存储桶配置。

> 关于此命令的其他通用选项（例如切换存储桶、切换用户账号等），请参见 [通用选项](https://github.com/LemonPrefect/Peg.ts/wiki/%E9%80%9A%E7%94%A8%E9%80%89%E9%A1%B9) 文档。

## 操作示例

**创建存储桶 bucket3**

```bash
peg mb bucket3 -r ap-chengdu -l standard
```

**更新配置文件**

```bash
peg config add bucket3
```

更新后可用 doge://bucket3 访问此存储桶。