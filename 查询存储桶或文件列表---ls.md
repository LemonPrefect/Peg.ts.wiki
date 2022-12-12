

ls 命令用于查询所有存储桶列表、查询存储桶下的文件列表和文件夹下的文件列表。

## 命令格式

```bash
peg ls [bucket-uri] [option]
```

> 关于此命令的其他通用选项（例如切换存储桶、切换用户账号等），请参见 [通用选项](https://github.com/LemonPrefect/Peg.ts/wiki/%E9%80%9A%E7%94%A8%E9%80%89%E9%A1%B9) 文档。

ls 命令包含以下可选参数：

参数格式 | 参数用途 | 示例
-- | -- | --
doge://bucketAlias | 指定存储桶 | doge://bucket1
/prefix/ | 指定某一文件夹 | /picture/


ls 命令包含以下可选 option：

简写 | 全称 | 用途
-- | -- | --
无 | --include | 包含特定模式的文件
无 | --exclude | 排除特定模式的文件
-r | --recursive | 是否递归地遍历文件夹，并列出所有文件
无 | --limit | 限制每个文件夹的最大文件数

> --include 和--exclude支持标准正则表达式的语法，您可以使用它来过滤出符合特定条件的文件。使用 zsh 时，您可能需要在 pattern 串的两端加上双引号。

## 操作示例

**列出当前账号下所有存储桶**

```bash
peg ls
```

**列出 bucket1 存储桶中的所有文件**

```bash
peg ls doge://bucket1
```

**列出 bucket1 存储桶中 picture 文件夹下的所有文件和文件夹**

```bash
peg ls doge://bucket1/picture/
```

**递归列出 bucket1 存储桶中 picture 文件夹下的所有文件**

```bash
peg ls doge://bucket1/picture/ -r
```

**递归列出 bucket1 存储桶中所有的 .mp4 类型文件**

```bash
peg ls doge://bucket1 -r --include .*.mp4
```

**递归列出 bucket1 存储桶中的所有不是 .mp4 类型的文件**

```bash
peg ls doge://bucket1 -r --exclude .*.mp4
```

**递归列出 bucket1 存储桶中 picture 文件夹下所有以 test 开头并且类型不是 .jpg 的文件**

```bash
peg ls doge://bucket1/picture -r --include ^picture/test.* --exclude .*.jpg
```