# 祖安语录 · 免服务器版

纯文字内容，不需要服务器。调用方自己下载词库、本地随机抽一条。

词库来源：zuanbot.com 开源版（`cndiandian/zuanbot.com`），共 1679 条。

## 文件

- `data.json`：`{"min": [...682 条...], "max": [...997 条...]}`
  - `min`：口吐芬芳（轻喷）
  - `max`：火力全开（重喷）
- `min.txt` / `max.txt`：每行一条，方便直接按行随机取。

## 外部调用方法

把这几个文件放到任何能公开访问的静态地址即可，例如 GitHub 公开仓库的 Raw 地址、jsDelivr、Google Sheet 发布后的 CSV。调用方下载一次，本地随机。

```bash
# 1. 下载词库（以 GitHub Raw 为例，把地址换成你自己的）
curl -s https://raw.githubusercontent.com/Nergrove/zuanbot-api/main/data.json -o zuan.json

# 2. 随机抽一条（需要 jq）
jq -r '.min | .[env.RANDOM % length]' zuan.json
jq -r '.max | .[env.RANDOM % length]' zuan.json
```

Python：

```python
import json, random, urllib.request
data = json.load(urllib.request.urlopen("https://raw.githubusercontent.com/Nergrove/zuanbot-api/main/data.json"))
print(random.choice(data["min"]))  # 轻喷
print(random.choice(data["max"]))  # 重喷
```

JavaScript：

```js
const data = await (await fetch("https://raw.githubusercontent.com/Nergrove/zuanbot-api/main/data.json")).json();
const pick = a => a[Math.floor(Math.random() * a.length)];
console.log(pick(data.min));
```

只用纯文本文件时也可以直接取 `min.txt` / `max.txt`，按行随机取一行，不用解析 JSON。

## 为什么不用服务器

原接口 `api.php` 本质就是从库里随机读一行返回。随机这一步调用方自己做，和服务器做结果一样，还少了一次请求、少了一个会挂的服务。原站 2022 年关站后，公开的 `zuanbot.com` / `nmsl.shadiao.app` 接口都已失效，实测均 302 跳回 GitHub。
