#  1 MindSearch

## 1.1 MindSearch简介

MindSearch 是一个开源的 AI 搜索引擎框架，具有与 Perplexity.ai Pro 相同的性能。我们可以轻松部署它来构建自己的专属搜索引擎，可以基于闭源的LLM（如GPT、Claude系列），也可以使用开源的LLM（如经过专门优化的InternLM2.5 系列模型，能够在MindSearch框架中提供卓越的性能） 最新版的MindSearch拥有以下特性：

- 🤔 任何你想知道的问题：MindSearch 通过搜索解决你在生活中遇到的各种问题
- 📚 深度知识探索：MindSearch 通过数百个网页的浏览，提供更广泛、深层次的答案
- 🔍 透明的解决方案路径：MindSearch 提供了思考路径、搜索关键词等完整的内容，提高回复的可信度和可用性。
- 💻 多种用户界面：为用户提供各种接口，包括 React、Gradio、Streamlit 和本地调试。根据需要选择任意类型。
- 🧠 动态图构建过程：MindSearch 将用户查询分解为图中的子问题节点，并根据 WebSearcher 的搜索结果逐步扩展图。

[![output](https://private-user-images.githubusercontent.com/97771966/392211619-6f3c649e-a8db-445d-95bc-7f59562ecb8b.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzYyNDg2MzYsIm5iZiI6MTczNjI0ODMzNiwicGF0aCI6Ii85Nzc3MTk2Ni8zOTIyMTE2MTktNmYzYzY0OWUtYThkYi00NDVkLTk1YmMtN2Y1OTU2MmVjYjhiLmdpZj9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAxMDclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMTA3VDExMTIxNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTRjMTQyYWQyOTU3MDUzYmU1MDBlMDAzMjIxMGJiMjE0ZDU5M2M5YmU1MTE5YWNkMjliNjJjNDU4MzQ1MTcyM2QmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.yY1hEylhs85pOTeYzUml1GFq_MqAbDNz2JL16LIUr7o)](https://private-user-images.githubusercontent.com/97771966/392211619-6f3c649e-a8db-445d-95bc-7f59562ecb8b.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzYyNDg2MzYsIm5iZiI6MTczNjI0ODMzNiwicGF0aCI6Ii85Nzc3MTk2Ni8zOTIyMTE2MTktNmYzYzY0OWUtYThkYi00NDVkLTk1YmMtN2Y1OTU2MmVjYjhiLmdpZj9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAxMDclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMTA3VDExMTIxNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTRjMTQyYWQyOTU3MDUzYmU1MDBlMDAzMjIxMGJiMjE0ZDU5M2M5YmU1MTE5YWNkMjliNjJjNDU4MzQ1MTcyM2QmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.yY1hEylhs85pOTeYzUml1GFq_MqAbDNz2JL16LIUr7o)


## 1.2 开发环境配置

### 1.2.1 配置 codespace

在 https://github.com/codespaces  中选择 Blank 模板并创建
![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L2/G600/01.png)

### 1.2.2 创建conda 环境并安装依赖

创建一个相应的虚拟环境来隔离

```shell
conda create -n mindsearch python=3.10 -y
conda init
```
![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L2/G600/02.png)

![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L2/G600/03.png)

如果是新建的codespace，在第一次创建conda环境时，需要conda init，**再另启一个终端并activate**

```shell
conda activate mindsearch

cd /workspaces/codespaces-blank
git clone https://github.com/InternLM/MindSearch.git && cd MindSearch && git checkout ae5b0c5

pip install -r requirements.txt
```
切换到 mindsearch 环境
![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L2/G600/04.png)
安装完相关依赖
![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L2/G600/05.png)
## 1.3 获取硅基流动 API KEY

注册硅基流动并获取 API KEY ，注意保密。

## 1.4 启动 mindsearch


![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L2/G600/06.png)

![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L2/G600/07.png)

![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L2/G600/08.png)

## 2.5 部署到自己的 HuggingFace Spaces 

克隆InternLM官方部署的[MindSearch Spaces应用](https://huggingface.co/spaces/internlm/MindSearch)，无需编写代码即可部署自己的Spaces应用
### 2.5.1 选择配置

在该页面的右上角，选择Duplicate this Space

|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [![Image 5](https://private-user-images.githubusercontent.com/97771966/392216124-c4517ed5-ad7e-4311-83df-7640969bf2c8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzYyNTA0OTIsIm5iZiI6MTczNjI1MDE5MiwicGF0aCI6Ii85Nzc3MTk2Ni8zOTIyMTYxMjQtYzQ1MTdlZDUtYWQ3ZS00MzExLTgzZGYtNzY0MDk2OWJmMmM4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAxMDclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMTA3VDExNDMxMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTYxODY4YjBkMGQ2NmJhN2FhNjBkMGYyOTk2ZTJkZWY5NWU0YzlkYWIwMTAyODA2YWZmMDU4Mjk4Y2IxMzFhZmEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.Lv5bzh_-2YlmSHdQbjJ4cfRPhnlPcmOutaBXcaX4myQ)](https://private-user-images.githubusercontent.com/97771966/392216124-c4517ed5-ad7e-4311-83df-7640969bf2c8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzYyNTA0OTIsIm5iZiI6MTczNjI1MDE5MiwicGF0aCI6Ii85Nzc3MTk2Ni8zOTIyMTYxMjQtYzQ1MTdlZDUtYWQ3ZS00MzExLTgzZGYtNzY0MDk2OWJmMmM4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAxMDclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMTA3VDExNDMxMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTYxODY4YjBkMGQ2NmJhN2FhNjBkMGYyOTk2ZTJkZWY5NWU0YzlkYWIwMTAyODA2YWZmMDU4Mjk4Y2IxMzFhZmEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.Lv5bzh_-2YlmSHdQbjJ4cfRPhnlPcmOutaBXcaX4myQ) |

选择如下配置后，即可Duplicate Space

- Space Hardware选择第一条，即**Free的2vCPU**即可
- 填写好SILICON_API_KEY，即上面提到的硅基流动的API KEY

![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L2/G600/09.png)

部署完成
https://huggingface.co/spaces/loshunter/MindSearch
### 2.5.2 测试结果

等待Spaces应用启动，当启动好后上方会显示绿色的**running**标志，这时我们可以输入input进行测试了，我们可以在Sapces应用页面的输入框中输入以下内容：

```
# input
What are the top 10 e-commerce websites?
```

但是因为 duckduckgosearch 模块的问题，一直没跑通过。
![](https://github.com/SunXiaoXiang/InternLM_camp4/blob/main/imgs/L2/G600/10.png)

继续，教程上提示：
测试时可能会发现页面卡住了很久（两三分钟），我们可以查看日志，最后两行可能报如下错误：

```shell
graph.add_edge(start_node="root", end_node("contract_enforcement"))
  SyntaxError: positional argument follows keyword argument
```

此时需要在页面右上角选择Restart Space，**待到重启完成后（显示绿色running标志后）再刷新一下网页页面**，再次测试结果如下~