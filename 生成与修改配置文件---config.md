## 命令格式

以下 config 命令用于生成与修改配置文件。

```bash
peg config [command] [option]
```

> 此命令支持的全局选项有 `--config-path`。
> 此命令只操作配置文件，不操作远程，远程操作不向配置文件同步。

### 子命令

config 命令包含了如下子命令。

|名称|用途|
|--|--|
|add | 添加一个新的存储桶配置。|
|delete|删除一个已经存在的存储桶配置。|
|init|交互式地生成配置文件。|
|set|修改配置文件 base 组中的一个或多个配置项。|
|show|打印指定配置文件中的信息。|

#### config add - 添加存储桶配置

`config add` 命令包含了如下选项。

简写|全称|用途
-- | -- | --
-a | --alias | 存储桶别名。

#### config delete - 删除存储桶配置

`config delete` 命令包含了如下选项。

简写|全称|用途
-- | -- | --
-a | --alias | 存储桶别名。

#### config set - 更新基础配置信息

`secretId` 和 `secretKey` 必须要成对更新。`config set` 命令包含了如下选项。

简写|全称|用途
-- | -- | --
无 | --secret_id | 设置 secret ID。
无 | --secret_key | 设置 secret key。

## 操作示例

**添加一个新的存储桶配置**

```bash
peg config add -a bucket3
```

**删除一个存储桶配置**

```bash
peg config delete -a bucket3
```

**修改鉴权配置信息**

```bash
peg config set -i 123 -k 234
```

**打印指定配置文件中的信息**

```bash
peg config show -c /your/config/path.yaml
```