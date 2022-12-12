rb 命令用于删除存储桶。

## 命令格式

```bash
peg rb <bucket-alias> [option]
```

rb 命令包含以下可选 option：

简写 | 全称 | 用途
-- | -- | --
-r | --region | 存储桶地域

> 关于此命令的其他通用选项（例如切换存储桶、切换用户账号等），请参见 [通用选项](https://github.com/LemonPrefect/Peg.ts/wiki/%E9%80%9A%E7%94%A8%E9%80%89%E9%A1%B9) 文档。

## 操作示例

**删除存储桶 bucket3**

```bash
./coscli rb bucket3 -r ap-chengdu
```

**更新配置文件**

```bash
./coscli config delete -a bucket3
```