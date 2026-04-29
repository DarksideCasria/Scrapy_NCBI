# Scrapy_NCBI

## 项目简介
本项目是一个用于爬取 **NCBI (National Center for Biotechnology Information，美国国家生物技术信息中心)** 医学网站数据的爬虫程序。旨在自动化获取医学、生物学等相关的文献和公开数据资源。

## 所用技术
- **编程语言**: Python 3.x
- **核心框架**: Scrapy（基于项目命名推测，这是一个强大且快速的网络爬虫框架）
- **数据提取**: XPath / CSS Selectors（Scrapy 原生支持的数据解析技术）
- **其他相关**: 可能涉及 `requests`、`lxml` 等常用 Python 爬虫生态库。

## 安装与使用

### 1. 安装依赖
请确保你的系统中已经安装了 Python 3 环境。接着在项目根目录下安装 Scrapy 及其它依赖：

```bash
pip install scrapy
# 如果项目内包含 requirements.txt，请使用以下命令：
# pip install -r requirements.txt
```

### 2. 启动爬虫
进入项目爬虫所在的目录，运行以下命令启动爬虫获取数据：

```bash
scrapy crawl <爬虫名称>
```
*(注：请将 `<爬虫名称>` 替换为代码中实际定义的 name 属性)*

## 注意事项
1. **合规性**：请务必遵守 NCBI 网站的 `robots.txt` 协议以及其 API/数据使用的相关频率限制。
2. **频率控制**：建议在 `settings.py` 中合理设置 `DOWNLOAD_DELAY`，避免对目标服务器造成过大的访问压力。
3. **用途说明**：本项目抓取的数据建议仅用于个人学习、学术科研等非商业用途。