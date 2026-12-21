# json 的 dump / dumps / load / loads

## 一句话区分

 **有 s 处理字符串，无 s 处理文件；dump 往下写，load 往上传。** 

- `dump`  → Python 对象  **写入文件** 
- `dumps` → Python 对象  **转成字符串** （序列化）
- `load`  →  **从文件** 读出 Python 对象
- `loads` →  **从字符串** 解析出 Python 对象

`s` = string，只处理 str；不带 s 的，处理文件对象。

## 对照表

| 函数 | 方向 | 输入 | 输出 | 有无 s |
|---|---|---|---|---|
| `json.dumps(obj)` | 对象→文本 | Python 对象 | `str` | s = string |
| `json.dump(obj, fp)` | 对象→文本 | Python 对象 + 文件对象 | 写入文件（返回 None） | 无 |
| `json.loads(s)` | 文本→对象 | `str` | Python 对象 | s = string |
| `json.load(fp)` | 文本→对象 | 文件对象 | Python 对象 | 无 |

## 实例

#### dumps：对象 → 字符串

```python
import json

data = {"name": "张三", "age": 25, "tags": ["a", "b"]}

s = json.dumps(data)
print(s)        # {"name": "\u5f20\u4e09", "age": 25, "tags": ["a", "b"]}
print(type(s))  # <class 'str'>
```

中文被转义是 ensure_ascii=True 的默认行为，关掉它：

```
s = json.dumps(data, ensure_ascii=False)
print(s)  # {"name": "张三", "age": 25, "tags": ["a", "b"]}
```

#### dump：对象 → 文件
```
data = {"name": "张三", "age": 25}

with open("user.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)

```

- dump  不返回字符串 ，返回值是 None，内容直接写进 f
- 文件模式必须是 文本模式 'w' ，写成 'wb' 会报错（dump 写的是 str 不是 bytes）

#### loads：字符串 → 对象

```
text = '{"name": "张三", "age": 25, "tags": ["a", "b"]}'

obj = json.loads(text)
print(obj)             # {'name': '张三', 'age': 25, 'tags': ['a', 'b']}
print(type(obj))       # <class 'dict'>
print(obj["tags"][0])  # a

```

#### load：文件 → 对象

```
with open("user.json", encoding="utf-8") as f:
    obj = json.load(f)

print(obj)        # {'name': '张三', 'age': 25}
print(type(obj))  # <class 'dict'>

```

##### 常见冗余写法
```
# ❌ 多此一举
obj = json.loads(f.read())

# ✅ 直接
obj = json.load(f)

load(fp) 内部就是“读文件 + loads”，且 一次性读完整文件 ，不能流式。
```

##### 提示
- chunks.jsonl 是 每行一个 JSON ，不是整个文件一个 JSON。