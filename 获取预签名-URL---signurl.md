signurl 命令用于获取某个对象的预签名 URL，可以通过此 URL 匿名访问对象。

## 命令格式

```bash
./coscli signurl <path> [option]
```

> 关于此命令的其他通用选项（例如切换存储桶、切换用户账号等），请参见 [通用选项](https://github.com/LemonPrefect/Peg.ts/wiki/%E9%80%9A%E7%94%A8%E9%80%89%E9%A1%B9) 文档。

> 在使用签名 URL 的情况下将会绕过 CDN 获取源文件，否则将有可能是 CDN 缓存文件。此功能可能会产生额外费用。

## 操作示例

**获取 bucket1 桶内 pictrue.jpg 的预签名 URL**
```bash
peg signurl cos://bucket1/pictrue.jpg
```