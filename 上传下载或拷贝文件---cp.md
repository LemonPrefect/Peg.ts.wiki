cp 命令用于上传、下载或拷贝文件。

## 命令格式

```bash
peg cp <source_path> <destination_path> [option]
```

> 关于此命令的其他通用选项（例如切换存储桶、切换用户账号等），请参见 [通用选项](https://github.com/LemonPrefect/Peg.ts/wiki/%E9%80%9A%E7%94%A8%E9%80%89%E9%A1%B9) 文档。

cp 命令包含以下可选 option：

简写 | 全称 | 用途
--|--|--
无 | --include | 包含特定模式的文件
无 | --exclude | 排除特定模式的文件
-r | --recursive | 是否递归遍历文件夹下所有文件
无 | --part-size | （上传）文件分块大小（默认32MB），单位MB
无 | --thread-num |（上传） 并发线程数（默认并发5）
-s | --sign-url | 是否使用签名 URL（默认不使用）
无 | --sync | （上传/下载）同步模式
无 | --meta | （上传）设置请求头，除了用于控制的响应头之外，都会带 `x-cos-meta-` 前缀。此选项允许多次使用。

> 用于控制的响应头有 "Cache-Control", "Content-Disposition", "Content-Encoding", "Content-Type", "Expires", "Expect"。`--meta` 传入时必须与文中的写法一致。

> --include 和 --exclude 支持标准正则表达式的语法，您可以使用它来过滤出符合特定条件的文件。使用 zsh 时，您可能需要在 pattern 串的两端加上双引号。

> 在同步模式下，将会校验文件的 CRC64，只传输不一致的数据。

> 在使用签名 URL 的情况下将会绕过 CDN 获取源文件，否则将有可能是 CDN 缓存文件。此功能可能会产生额外费用。

## 操作示例

### 上传操作

**上传单文件**

```bash
peg cp ~/example.txt doge://bucket1/example.txt
```

**上传单文件，设置请求头**

```bash
peg cp ~/example.txt doge://bucket1/example.txt --meta hello:world --meta this:test
```

**将本地 test 文件夹下的所有文件上传至 bucket1 桶中的 example 文件夹下**

```bash
peg cp ~/test/ doge://bucket1/example/ -r
```

**将本地 test 文件夹下的所有文件上传至 bucket1 桶中的 example 文件夹下，设置请求头**

```bash
peg cp ~/test/ doge://bucket1/example/ -r --meta hello:world --meta this:test --meta Content-Type:text/plain
```

**将本地 test 文件夹下的所有 .mp4 类型文件上传至 bucket1 桶中的 example 文件夹下**

```bash
peg cp ~/test/ doge://bucket1/example/ -r --include .*.mp4
```

**将本地 test 文件夹下的所有非 .md 类型文件上传至 bucket1 桶中的 example 文件夹下**

```bash
peg cp ~/test/ doge://bucket1/example/ -r --exclude .*.md
```

**将本地 dir 文件夹下有 dirA、dirB、dirC、dirD 四个文件夹，将 dir 文件夹下除 dirD 文件夹之外的所有内容上传**

```bash
peg cp dir/ doge://bucket1/example/ -r --exclude dirD/.*
```

### 下载操作

> 在非 sign-url 手段下，需要确保 QPS 在请求范围内，否则可能有文件下载失败，可以尝试带上 --sync 运行多次或将 QPS 调大。

**下载单文件**

```bash
peg cp doge://bucket1/example.txt ~/example.txt
```

**将 bucket1 桶中的 example 文件夹下的所有文件下载到本地 test 文件夹下**

```bash
peg cp doge://bucket1/example/ ~/test/ -r
```

**将 bucket1 桶中的 example 文件夹下所有 .mp4 类型文件下载至本地 test 文件夹下**

```bash
peg cp doge://bucket1/example/ ~/test/ -r --include .*.mp4
```

**将 bucket1 桶中的 example 文件夹下所有非 .md 类型文件下载至本地 test 文件夹**

```bash
peg cp doge://bucket1/example/ ~/test/ -r --exclude .*.md
```


### 拷贝操作（限于同地域存储桶）

**桶内拷贝单文件**

```bash
peg cp doge://bucket1/example.txt doge://bucket1/example_copy.txt
```

**跨桶拷贝单文件**

```bash
peg cp doge://bucket1/example.txt doge://bucket2/example_copy.txt
```

**将 bucket1 桶中 example1 文件夹下的所有文件拷贝至 bucket2 桶中 example2 文件夹下**

```bash
peg cp doge://bucket1/example1/ doge://bucket2/example2/ -r
```

**将 bucket1 桶中 example1 文件夹下的所有 .mp4 类型文件拷贝至 bucket2 桶中 example2 文件夹下**

```bash
peg cp doge://bucket1/example1/ doge://bucket2/example2/ -r --include .*.mp4
```

**将 bucket1 桶中的 example1 文件夹下所有非 .md 类型文件拷贝至 bucket2 桶中 example2 文件夹下**

```bash
peg cp doge://bucket1/example1/ doge://bucket2/example2/ -r --exclude .*.md
```
