hash 命令用于计算本地文件的哈希值或获取对象存储文件的哈希值。

## 命令格式

```bash
peg hash <path> [option]
```

> 关于此命令的其他通用选项（例如切换存储桶、切换用户账号等），请参见 [通用选项](https://github.com/LemonPrefect/Peg.ts/wiki/%E9%80%9A%E7%94%A8%E9%80%89%E9%A1%B9) 文档。

hash 命令包含以下可选 option：

简写 | 全称 | 用途
--|--|--
-s | --sign-url | 是否使用签名 URL（默认不使用）

> 在使用签名 URL 的情况下将会绕过 CDN 获取源文件，否则将有可能是 CDN 缓存文件。此功能可能会产生额外费用。

## 操作示例

**计算本地文件的 crc64**

```bash
peg hash ~/test.txt
```

**获取 COS 文件的 crc64**

```bash
peg hash doge://bucket1/example.txt
```
