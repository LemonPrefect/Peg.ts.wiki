meta 命令用于修改响应头，只能合法地增删改如下的响应头 "Cache-Control", "Content-Disposition", "Content-Encoding", "Content-Type", "Expires", "Expect"。

## 命令格式

```bash
peg meta <bucket-uri> [option]
```

> 关于此命令的其他通用选项（例如切换存储桶、切换用户账号等），请参见 [通用选项](https://github.com/LemonPrefect/Peg.ts/wiki/%E9%80%9A%E7%94%A8%E9%80%89%E9%A1%B9) 文档。

rm 命令包含以下可选 option：

| 简写 | 全称     | 用途                            |
| --------- | ------------- | ------------------------------------ |
|     无      | --include     | 包含特定模式的文件                   |
|     无      | --exclude     | 排除特定模式的文件                   |
|     无      | --meta        | 响应头:值（允许使用多次）             |
| -r        | --recursive   | 是否递归地遍历文件夹下所有文件           |

> 当需要删除指定的 header 时使用 `--meta -<headerName>`，部分响应头无法真正删除。

> `--include` 和 `--exclude` 支持标准正则表达式的语法，您可以使用它来过滤出符合特定条件的文件。使用 zsh 时，您可能需要在 pattern 串的两端加上双引号。

## 操作示例

**删除 Expires 响应头并修改 Content-Type 响应头**

```bash
peg meta doge://bucket1/fig1.png --meta "-Expires" --meta "Content-Type:text/png"
```

**删除 pictrue 文件夹下的所有文件的 Expires 响应头**

```bash
peg rm doge://bucket1/pictrue/ -r --meta "-Expires"
```

**删除 pictrue 文件夹和 docs 文件夹下的所有文件的 Expires 响应头**

```bash
peg rm doge://bucket1/pictrue/ doge://bucket1/docs/ -r --meta "-Expires"
```

**删除 pictrue 文件夹和 docs 文件夹下的所有 png 文件的 Expires 响应头并修改 Content-Type 响应头**

```bash
peg rm doge://bucket1/pictrue/ doge://bucket1/docs/ -r --meta "-Expires"  --meta "Content-Type:text/png" --include .*.png
```