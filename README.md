# Ngordnet - CS61B Ngrams 项目

本项目是 UC Berkeley CS61B（数据结构）课程的 Project 2A：Ngordnet。

这是一个基于 N-grams 数据的后端实现，用于探索英语单词随时间推移的使用频率。项目从 Google Ngram 数据集的子集中读取数据，并提供一个 Web 界面（由课程提供）来查询和可视化这些数据。

## 项目简介

"Ngordnet" (N-gram Viewer) 的核心功能是读取和处理大量的 N-grams 数据文件（包含单词、出现年份、出现次数等），并能够：

1.  **处理时间序列数据**：实现一个 `TimeSeries` 类来存储和操作某个单词在不同年份的使用频率。
2.  **构建 N-gram 地图**：实现一个 `NGramMap` 类来解析数据文件，并构建一个可以快速查询任意单词历史频率的数据结构。
3.  **提供后端服务**：运行一个 Java 后端服务器，响应来自 Web 前端（`ngordnet_2a.html`）的请求，并返回查询结果。

## 核心组件

* `ngordnet.ngrams.TimeSeries`：一个自定义的数据结构（通常继承自 `TreeMap<Integer, Double>`），用于存储年份到数值（如频率）的映射。它支持 `plus`、`dividedBy` 等时间序列操作。
* `ngordnet.ngrams.NGramMap`：项目的主要数据处理类。它负责读取指定的 N-gram 数据文件（一个包含单词列表的文件和一个包含单词计数的文件），并提供方法（如 `countHistory`）来检索一个或多个单词的历史使用数据。
* `ngordnet.main.Main`（或类似的启动类）：包含 `main` 方法，用于启动后端服务器。
* `ngordnet.main.HistoryTextHandler`：处理来自前端的 `/historytext` HTTP 请求，调用 `NGramMap` 来获取数据，并将其格式化为字符串返回给前端。

## 如何运行

**前提条件:**
* Java 运行环境 (JRE/JDK)
* （可能需要）IntelliJ IDEA 或其他 Java IDE
* 项目所需的数据文件（通常是 `data/ngrams` 目录下的文件，如 `top_49887_words.csv` 和 `total_counts.csv`）

---
**[重要]：** 你需要根据你的项目设置，**检查并修改**下面的文件路径和类名！
---

### 1. 编译项目

如果你的项目使用 Maven 或 Gradle，请使用相应的命令。如果是标准的 IntelliJ 项目，你可以直接在 IDE 中构建。

对于简单的 `.java` 文件，你可能需要编译它们：
```bash
# （假设你在 src 目录下，或者已经设置了 CLASSPATH）
javac ngordnet/main/Main.java ngordnet/ngrams/NGramMap.java ...
```

### 2. 运行后端服务器

你需要运行 `Main` 类，并将数据文件作为参数传入。

```bash
# 假设你的主类是 ngordnet.main.Main
# 并且你的数据文件在 'data/ngrams/' 目录下

java ngordnet.main.Main data/ngrams/top_49887_words.csv data/ngrams/total_counts.csv
```
*(请将 `ngordnet.main.Main` 替换为你的实际主类名，并将文件路径替换为你的实际数据文件路径。)*

服务器启动后，你会在控制台看到类似这样的信息：
```
Starting server on port 4567
```

### 3. 查看前端界面

当后端服务器运行时：

1.  在你的项目文件中找到 `.html` 文件（例如 `static/ngordnet_2a.html`）。
2.  在你的网页浏览器（如 Chrome）中**直接打开这个 HTML 文件**。
3.  在网页的输入框中输入单词（例如 "cat", "dog"），然后点击 "History" 按钮。

浏览器中的 JavaScript 将向你本地运行的 `localhost:4567` 服务器发送请求，后端处理后返回数据，前端将其绘制成图表。

## 示例查询

在 Web 界面的输入框中输入：
```
cat, dog
```
点击 "History" 按钮，你将看到 "cat" 和 "dog" 这两个词从 1500 年到 2000 年左右的年度使用频率对比图表。
