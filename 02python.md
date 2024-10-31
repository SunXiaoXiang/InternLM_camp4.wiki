# Python任务一 Leetcode 383

## 代码

方法1 字典法
```python
class Solution: def canConstruct(self, ransomNote: str, magazine: str) -> bool: 
# 创建一个字典来统计magazine中每个字符的频率 
	magazine_count = {} 
	for char in magazine: 
		if char in magazine_count: 
			magazine_count[char] += 1 
		else: 
			magazine_count[char] = 1 
# 检查ransomNote是否可以从magazine中构造 
	for char in ransomNote: 
		if char in magazine_count and magazine_count[char] > 0: 
			magazine_count[char] -= 1 
		else: 
			return False 
		
	return True
```

方法2 字符替换法
```python
class Solution:
    def canConstruct(self, ransomNote: str, magazine: str) -> bool:
        for i in ransomNote:
            if i in magazine:
                magazine = magazine.replace(i, "", 1)
            else:
                return False
        else:
            return True
```

| 方法          | 时间复杂度                                                                                                                                        | 空间复杂度                                                    | 适用说明        |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- | ----------- |
| 方法1 字典法     | 总时间复杂度为 O(n + m)<br>- 统计 `magazine` 中字符频率的时间复杂度为 O(n)，其中 n 是 `magazine` 的长度。<br>- 统计 `magazine` 中字符频率的时间复杂度为 O(n)，其中 n 是 `magazine` 的长度。<br> | 空间复杂度为 O(k)，其中 k 是 `magazine` 中不同字符的数量，通常 k ≤ 26（小写英文字母） | 时间复杂度低，空间可控 |
| 方法2 直接操作字符串 | 总时间复杂度为 O(m * n)，其中 m 是 `ransomNote` 的长度，n 是 `magazine` 的长度                                                                                  | 空间复杂度为 O(n)，其中 n 是 `magazine` 的长度                        | 代码简单直观      |
- **使用字典的方案** 在时间复杂度和空间复杂度上都优于直接操作字符串的方案，尤其是在处理大规模字符串时，性能优势更加明显。
- **直接操作字符串的方案** 虽然代码简单直观，但在效率和性能上不如使用字典的方案。
- 如果追求更高的效率和性能，推荐使用字典的方案。如果代码简洁性和可读性更为重要，且处理的字符串规模较小，可以选择直接操作字符串的方案。

结果截图
![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L0/python/01.png)

![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L0/python/02.png)


# Python 任务2  下面是一段调用书生浦语API实现将非结构化文本转化成结构化json的例子，其中有一个小bug会导致报错。请大家自行通过debug功能定位到报错原因并做修正。

## 原代码（其中有bug）
```python
from openai import OpenAI
import json
def internlm_gen(prompt,client):
    '''
    LLM生成函数
    Param prompt: prompt string
    Param client: OpenAI client 
    '''
    response = client.chat.completions.create(
        model="internlm2.5-latest",
        messages=[
            {"role": "user", "content": prompt},
      ],
        stream=False
    )
    return response.choices[0].message.content

api_key = ''
client = OpenAI(base_url="https://internlm-chat.intern-ai.org.cn/puyu/api/v1/",api_key=api_key)

content = """
书生浦语InternLM2.5是上海人工智能实验室于2024年7月推出的新一代大语言模型，提供1.8B、7B和20B三种参数版本，以适应不同需求。
该模型在复杂场景下的推理能力得到全面增强，支持1M超长上下文，能自主进行互联网搜索并整合信息。
"""
prompt = f"""
请帮我从以下``内的这段模型介绍文字中提取关于该模型的信息，要求包含模型名字、开发机构、提供参数版本、上下文长度四个内容，以json格式返回。
`{content}`
"""
res = internlm_gen(prompt,client)
res_json = json.loads(res)
print(res_json)
```


使用vscode远程创建这个py文件
![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L0/python/03.png)

debug过程：
1. 未安装openai，使用pip install openai
![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L0/python/04.png)
2. json loads报错，已经是json格式了，这里需要json dumps，而不是loads
![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L0/python/05.png)
3. 修改后，debug完成，直接python parse2json.py，输出正确json格式。
![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L0/python/06.png)

# Python 任务3 使用VScode连接开发机后使用`pip install -t`命令安装一个numpy到看开发机`/root/myenvs`目录下，并成功在一个新建的python文件中引用。

1. 在/root/myenvs环境中安装numpy
```bash
# 首先激活环境
conda activate /root/share/pre_envs/pytorch2.1.2cu12.1

# 创建一个目录/root/myenvs，并将包安装到这个目录下
mkdir -p /root/myenvs
pip install <somepackage> --target /root/myenvs
pip install -t /root/myenvs numpy
```

![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L0/python/07.png)
2. 编写测试test_numpy.py
test_numpy.py文件
```python
# test_numpy.py

# 设置 Python 路径，包含你安装 numpy 的目录
import sys
sys.path.insert(0, '/root/myenvs')

# 引用 numpy 包
import numpy as np

# 使用 numpy
arr = np.array([1, 2, 3, 4, 5])
print(arr)
```
3. 在上述环境中，引用已安装好的numpy，并测试test_numpy.py通过
![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L0/python/08.png)
