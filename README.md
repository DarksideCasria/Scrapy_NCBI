# 🧬 Scrapy_NCBI —— 医学/生物学文献数据自动化抓取方案

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square&logo=python)
![Scrapy](https://img.shields.io/badge/Scrapy-2.x-green?style=flat-square&logo=scrapy)
![Data Source](https://img.shields.io/badge/Data%20Source-NCBI-red?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-purple?style=flat-square)

<p align="center">
  <b>🚀 基于 Scrapy 框架的高并发、低延迟 NCBI（美国国家生物技术信息中心）数据采集系统</b>
  <br />
  助力医学、生物学学术研究 · 自动化构建本地异构科研文献/基因序列数据库
</p>

</div>

---

## 📖 项目简介

`Scrapy_NCBI` 是一个专门面向 **NCBI (National Center for Biotechnology Information)** 平台定制的学术数据采集程序。

通过该项目，科研人员和开发者可以自动化地批量检索、解析并下载 **PubMed 文献摘要、PMC 全文、Gene 数据库、BLAST 结果**等公开学术资源。项目基于异步事件驱动架构，提供了强大的解析、流控与反爬应对机制，是生物信息学数据挖掘的理想基石。

---

## 🛠 技术架构与核心技术 (Technology Stack)

| 模块 / 维度 | 选用技术 | 技术优势与落地场景 |
| :--- | :--- | :--- |
| **核心框架** | `Scrapy` | 异步网络请求引擎（基于 Twisted），在海量文献爬取时具备极高的并发性能。 |
| **数据解析** | `XPath` / `CSS Selectors` | 针对 NCBI 复杂的 HTML 结构与 XML 接口进行原生内存级解析，杜绝内存泄漏。 |
| **工程增强** | `Download Middleware` | 定制化中间件，支持动态随机 User-Agent 与智能重试机制，抵抗反爬封锁。 |
| **生态库支持** | `lxml` / `requests` | 用于局部辅助请求（如 NCBI e-utilities API 的参数预验证）。 |

---

## 📦 核心配置与防封策略 (Settings)

为了在保障高效采集的同时**严格遵守学术规范和 NCBI 的频率限制**，建议在 `scrapy_ncbi/settings.py` 中启用并核对以下关键配置：

```python
# 💡 核心安全采集配置示例
ROBOTSTXT_OBEY = True          # 严格遵守 NCBI 的 robots.txt 协议
DOWNLOAD_DELAY = 1.0           # 间隔 1 秒，NCBI 官方非 API-Key 请求上限为 3次/秒
CONCURRENT_REQUESTS = 3        # 限制并发数，避免触发服务器防火墙限制

DOWNLOADER_MIDDLEWARES = {
    'scrapy.downloadermiddlewares.useragent.UserAgentMiddleware': None,
    'scrapy_ncbi.middlewares.RandomUserAgentMiddleware': 400, # 启用随机UA
}
