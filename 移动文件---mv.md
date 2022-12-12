cp 命令用于上传、下载或拷贝文件。

## 命令格式

```bash
peg mv <source_path> <destination_path> [option]
```

> 关于此命令的其他通用选项（例如切换存储桶、切换用户账号等），请参见 [通用选项](https://github.com/LemonPrefect/Peg.ts/wiki/%E9%80%9A%E7%94%A8%E9%80%89%E9%A1%B9) 文档。

mv 命令包含以下可选 option：

简写 | 全称 | 用途
--|--|--
-f | --force | 强制覆盖移动
无 | --include | 包含特定模式的文件
无 | --exclude | 排除特定模式的文件
-r | --recursive | 是否递归遍历文件夹下所有文件


> --include 和 --exclude 支持标准正则表达式的语法，您可以使用它来过滤出符合特定条件的文件。使用 zsh 时，您可能需要在 pattern 串的两端加上双引号。

## 操作示例（限于同地域存储桶）

**桶内移动单文件**

```bash
peg cp doge://bucket1/example.txt doge://bucket1/example_copy.txt
```

**跨桶移动单文件**

```bash
peg mv doge://bucket1/example.txt doge://bucket2/example_copy.txt
```

**将 bucket1 桶中 example1 文件夹下的所有文件移动至 bucket2 桶中 example2 文件夹下**

```bash
peg mv doge://bucket1/example1/ doge://bucket2/example2/ -r
```

**将 bucket1 桶中 example1 文件夹下的所有 .mp4 类型文件移动至 bucket2 桶中 example2 文件夹下**

```bash
peg mv doge://bucket1/example1/ doge://bucket2/example2/ -r --include .*.mp4
```

**将 bucket1 桶中的 example1 文件夹下所有非 .md 类型文件移动至 bucket2 桶中 example2 文件夹下**

```bash
peg mv doge://bucket1/example1/ doge://bucket2/example2/ -r --exclude .*.md
```
