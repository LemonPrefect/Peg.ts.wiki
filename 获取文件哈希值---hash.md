hash 命令用于计算本地文件的哈希值或获取对象存储文件的哈希值。

## 命令格式

```bash
peg hash [option]
```

> 关于此命令的其他通用选项（例如切换存储桶、切换用户账号等），请参见 [通用选项]() 文档。

hash 命令包含以下可选 option：

简写 | 全称 | 用途
--|--|--
-s | --sign-url | 是否使用签名 URL（默认不使用）

## 操作示例

**计算本地文件的 crc64**

```bash
peg hash ~/test.txt
```

**获取 COS 文件的 crc64**

```bash
peg hash doge://bucket1/example.txt
```
