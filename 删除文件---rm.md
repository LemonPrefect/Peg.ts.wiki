rm 命令用于删除文件。

## 命令格式

```bash
peg rm [bucket-uri] [option]
```

> 关于此命令的其他通用选项（例如切换存储桶、切换用户账号等），请参见 [通用选项](https://github.com/LemonPrefect/Peg.ts/wiki/%E9%80%9A%E7%94%A8%E9%80%89%E9%A1%B9) 文档。

rm 命令包含以下可选 option：

| 简写 | 全称     | 用途                            |
| --------- | ------------- | ------------------------------------ |
|     无      | --include     | 包含特定模式的文件                   |
|     无      | --exclude     | 排除特定模式的文件                   |
| -r        | --recursive   | 是否递归地遍历文件夹下所有文件       |

> `--include` 和 `--exclude` 支持标准正则表达式的语法，您可以使用它来过滤出符合特定条件的文件。使用 zsh 时，您可能需要在 pattern 串的两端加上双引号。

## 操作示例

**删除文件**

```bash
peg rm doge://bucket1/fig1.png
```

**删除 pictrue 文件夹下的所有文件**

```bash
peg rm doge://bucket1/pictrue/ -r
```
