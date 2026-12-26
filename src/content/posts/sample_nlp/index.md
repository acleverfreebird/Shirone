---
title: 'Python 自然语言处理入门：从零开始的 NLP 之旅'
published: 2025-08-13
description: '介绍 Python NLP 基础入门内容，包括 NLTK 和 spaCy 的安装使用、分词、词性标注、命名实体识别，以及用朴素贝叶斯跑通一个 IMDB 影评情感分析例子。'
image: ''
tags: ['Python', 'NLP', 'NLTK', 'spaCy', '情感分析']
category: 'Python'
draft: false
lang: 'zh-CN'
excerpt: '介绍 Python 做自然语言处理的基础流程，对比 NLTK 和 spaCy 的用法，并用 IMDB 影评数据写一个朴素贝叶斯情感分析例子。'
keywords: ['自然语言处理', 'Python NLP', 'NLTK教程', 'spaCy使用', '情感分析', '文本挖掘', '分词算法']
readingTime: 18
series: 'AI与机器学习'
seriesOrder: 1
---
# Python自然语言处理入门：从零开始的NLP之旅

## 一、什么是自然语言处理（NLP）？

自然语言处理（Natural Language Processing, NLP）要解决的核心问题，是怎么让计算机处理非结构化的人类文本。与规整的数据库表格不同，日常语言充满了一词多义（比如“苹果”既可以是水果也可以是公司）和上下文省略，所以在喂给模型之前，往往需要先做分词、清洗和特征提取。

## 二、NLP基础任务一览

处理自然语言一般会碰到下面几类基础任务，从拆词到判断整句话的意思：

1. 分词（Tokenization）：把连续文本切分成词语单元。  
   *例："我爱自然语言处理" → ["我", "爱", "自然语言", "处理"]*

2. 词性标注（POS Tagging）：给每个词标上词性（名词、动词、形容词等）。  
   *例："他吃苹果" → [("他", "代词"), ("吃", "动词"), ("苹果", "名词")]*

3. 命名实体识别（NER）：找出文本里的专有名词（人名、地名、组织名等）。  
   *例："小明在北京大学学习" → 人名："小明"，组织名："北京大学"*

4. 情感分析（Sentiment Analysis）：判断文本的情感倾向（正面/负面/中性）。  
   *例："这部电影太精彩了！" → 正面情感*

## 三、常用 Python NLP 工具库

### 3.1 NLTK

NLTK（Natural Language Toolkit）是最经典的 Python NLP 库，经常出现在入门教材里。它自带 50 多个语料库和词汇资源，查原理、练基础操作比较顺手。

#### 安装与基础配置
```bash
pip install nltk  # 安装库
```

```python
import nltk
# 下载必要数据包（首次使用时）
nltk.download('punkt')      # 分词模型
nltk.download('stopwords')  # 停用词表（如"的"、"是"等无意义词）
nltk.download('averaged_perceptron_tagger')  # 词性标注模型
```

#### 基础功能示例

**1. 文本分词**
```python
from nltk.tokenize import word_tokenize, sent_tokenize

text = "Natural language processing is fascinating! It allows computers to understand human language."
# 句子分词
sentences = sent_tokenize(text)
print("句子分词结果:", sentences)
# 单词分词
words = word_tokenize(text)
print("单词分词结果:", words)
```

**2. 去除停用词**
```python
from nltk.corpus import stopwords

# 获取英文停用词表
stop_words = set(stopwords.words('english'))
# 过滤停用词
filtered_words = [w for w in words if w.lower() not in stop_words]
print("过滤后单词:", filtered_words)  # 移除了"is", "it", "to"等
```

**3. 词性标注**
```python
from nltk.tag import pos_tag

tagged_words = pos_tag(words)
print("词性标注结果:", tagged_words)
# 输出示例：[('Natural', 'JJ'), ('language', 'NN'), ('processing', 'NN'), ...]
```

> NLTK 文档比较全（[官方教程](https://www.nltk.org/book/)），适合拿来学原理；缺点是速度偏慢，不大适合跑大规模文本。

### 3.2 spaCy

spaCy 更偏向工程项目，特点是速度和准确率都不错。它内置预训练模型，支持 70 多种语言，装完下载模型就能直接做分词、NER 等任务。

#### 安装与模型下载
```bash
pip install spacy  # 安装库
python -m spacy download en_core_web_sm  # 下载英文小模型（3MB）
# python -m spacy download zh_core_web_sm  # 中文模型（需额外下载）
```

#### 核心功能演示

**1. 命名实体识别**
```python
import spacy

# 加载英文模型
nlp = spacy.load("en_core_web_sm")
doc = nlp("Apple is looking at buying U.K. startup for $1 billion")

# 提取命名实体
for ent in doc.ents:
    print(f"{ent.text}: {ent.label_}")
# 输出：
# Apple: ORG（组织）
# U.K.: GPE（国家/地区）
# $1 billion: MONEY（货币）
```

**2. 依存句法分析**
```python
# 可视化句子语法结构（需在Jupyter环境中运行）
from spacy import displacy
displacy.render(doc, style="dep", jupyter=True)
```

> spaCy 处理速度比 NLTK 快 10 倍（每秒 10 万字），也支持中文，更适合放进实际项目；代价是预训练模型占点空间（最小模型 3MB，大模型 1.5GB）。

### 3.3 工具选择指南

| 场景 | 推荐工具 | 理由 |
|------|----------|------|
| 学习NLP原理 | NLTK | 代码透明，教程丰富 |
| 处理中文文本 | spaCy+中文模型/Jieba | 专门优化的中文分词 |
| 生产环境部署 | spaCy | 速度快，内存占用低 |
| 教学/科研 | NLTK | 支持自定义算法实验 |

## 四、从零开始的情感分析项目

这里用 IMDB 电影评论数据集做一个简单的情感分析练习：自动判断影评是正面还是负面评价。

### 4.1 项目准备

**1. 下载数据集**  
IMDB数据集包含5万条标注好的电影评论（2.5万训练/2.5万测试）：  
[http://ai.stanford.edu/~amaas/data/sentiment/aclImdb_v1.tar.gz](http://ai.stanford.edu/~amaas/data/sentiment/aclImdb_v1.tar.gz)  
下载后解压到本地，得到`train/pos`（正面评论）、`train/neg`（负面评论）等文件夹。

**2. 安装必要库**
```bash
pip install nltk pandas scikit-learn
```

### 4.2 数据预处理

```python
import os
import random
import pandas as pd
from nltk.tokenize import word_tokenize
from nltk.corpus import stopwords

# 读取数据集
def load_imdb_data(data_dir):
    texts = []
    labels = []
    # 遍历正面/负面评论文件夹
    for label in ['pos', 'neg']:
        folder_path = os.path.join(data_dir, label)
        for file in os.listdir(folder_path):
            with open(os.path.join(folder_path, file), 'r', encoding='utf-8') as f:
                texts.append(f.read())
                labels.append(1 if label == 'pos' else 0)  # 正面=1，负面=0
    # 打乱数据顺序
    combined = list(zip(texts, labels))
    random.shuffle(combined)
    return zip(*combined)  # 返回(texts, labels)

# 加载训练集（取前1000条作为演示，完整数据集需去掉切片）
train_texts, train_labels = load_imdb_data('aclImdb/train')
train_texts, train_labels = train_texts[:1000], train_labels[:1000]

# 文本预处理函数
def preprocess_text(text):
    # 分词
    tokens = word_tokenize(text.lower())
    # 去除停用词和非字母字符
    stop_words = set(stopwords.words('english'))
    tokens = [token for token in tokens if token.isalpha() and token not in stop_words]
    return ' '.join(tokens)  # 拼接成字符串供特征提取

# 预处理所有文本
processed_texts = [preprocess_text(text) for text in train_texts]
```

### 4.3 特征提取与模型训练

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.naive_bayes import MultinomialNB
from sklearn.metrics import accuracy_score

# 将文本转换为数值特征（TF-IDF）
vectorizer = TfidfVectorizer(max_features=5000)  # 保留5000个最关键的词汇
X_train = vectorizer.fit_transform(processed_texts)
y_train = train_labels

# 训练朴素贝叶斯分类器
model = MultinomialNB()
model.fit(X_train, y_train)

# 简单测试
test_reviews = [
    "This movie was amazing! The acting was superb and the plot was gripping.",
    "Terrible film. I walked out after 10 minutes. Waste of money."
]
processed_tests = [preprocess_text(review) for review in test_reviews]
X_test = vectorizer.transform(processed_tests)
predictions = model.predict(X_test)

for review, pred in zip(test_reviews, predictions):
    print(f"评论: {review[:50]}...")
    print(f"预测情感: {'正面' if pred == 1 else '负面'}\n")
```

### 4.4 项目改进方向

1. 换更复杂的模型，比如把朴素贝叶斯换成 SVM 或深度学习模型（如 LSTM）。
2. 改进预处理，比如加上词形还原（把 "running" 归到 "run"）。
3. 调整参数，比如 TF-IDF 的 `max_features` 和模型超参数。
4. 换成中文数据试试，可以用 [ChnSentiCorp 中文情感数据集](https://github.com/open-source-toolkit/78ecd) 替代 IMDB。

## 五、2025年NLP学习资源推荐

### 入门教程
- **CSDN博客**：《Python自然语言处理入门指南:从基础到实战》  
  [https://blog.csdn.net/2501_91483145/article/details/148747780](https://blog.csdn.net/2501_91483145/article/details/148747780)（2025年6月更新）

- **Udemy课程**：《2025 Natural Language Processing (NLP) Mastery in Python》  
  [https://www.udemy.com/course/nlp-in-python/](https://www.udemy.com/course/nlp-in-python/)（包含38小时视频教程）

### 免费数据集
- **英文资源**：
  - IMDB影评（情感分析）：[http://ai.stanford.edu/~amaas/data/sentiment/](http://ai.stanford.edu/~amaas/data/sentiment/)
  - 20 Newsgroups（文本分类）：[http://qwone.com/~jason/20Newsgroups/](http://qwone.com/~jason/20Newsgroups/)

- **中文资源**：
  - CLUE基准数据集：[https://github.com/CLUEbenchmark/CLUEDatasetSearch](https://github.com/CLUEbenchmark/CLUEDatasetSearch)（包含情感分析、NER等任务）
  - 酒店评论数据集：[https://github.com/open-source-toolkit/78ecd](https://github.com/open-source-toolkit/78ecd)

### 进阶工具
- Hugging Face Transformers：直接加载和使用 BERT、GPT 等预训练模型  
  [https://huggingface.co/docs/transformers](https://huggingface.co/docs/transformers)
- Jieba 分词：常用的中文分词库  
  [https://github.com/fxsjy/jieba](https://github.com/fxsjy/jieba)

## 六、小结与下一步

传统 NLP 的基本套路其实就是这三步：**文本清洗分词 → 转成数值向量（如 TF-IDF） → 喂给分类器训练**。跑通上面的 IMDB 影评分类后，如果想继续往下学，可以顺着这几个方向试手：

1. **词向量（Word2Vec / GloVe）**：解决 TF-IDF 无法表达近义词关系的问题；
2. **中文分词与数据集**：试试用 `jieba` 配合中文评论数据集跑一遍同样的流程；
3. **预训练模型**：直接用 Hugging Face `transformers` 加载 BERT 做微调，看看准确率比朴素贝叶斯能提升多少。

--- 

**附录：常用NLP术语表**
- **语料库（Corpus）**：用于训练模型的文本集合
- **词向量（Word Embedding）**：将词语映射为数值向量的技术
- **TF-IDF**：衡量词语在文档中重要性的指标
- **NER**：命名实体识别（识别人名、地名等）
- **依存句法分析**：分析句子中词语之间的语法关系