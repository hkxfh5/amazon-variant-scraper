# Amazon Product Variations Scraper 完整指南：如何抓取 Amazon 商品所有变体数据？颜色、尺寸、ASIN 怎么批量获取？反爬怎么破？（附 Python 代码示例与工具对比）

你有没有遇到过这种情况：

打开一款 Amazon 产品页面，一件 T 恤有 12 种颜色、6 个尺码，理论上有 72 个 SKU 组合。你想把它们的价格、库存、评分全都捞下来，结果写好代码一跑，只抓到了默认显示的那一个变体，其他的全是空。

这是 Amazon product variations scraper 最常见的坑。

本文从问题根源讲起，告诉你 Amazon 变体数据为什么难抓、正确的抓取逻辑是什么、有哪些工具可以用，最后落到实际代码。全程尽量讲人话，不绕弯子。

---

## 为什么 Amazon 变体数据这么难抓？

先搞清楚结构问题。

Amazon 的商品变体在前端是动态渲染的。用户切换颜色、尺寸时，页面会发一个 AJAX 请求，拿到新变体的 ASIN 后刷新部分页面内容。如果你只是用 `requests` 抓默认 URL 返回的 HTML，你只能看到页面初始加载的那个变体，其余的根本不在 HTML 里。

更麻烦的是 Amazon 的反爬机制。它用的是自家的 AWS WAF，会分析你的 IP、请求头、行为模式。一旦判定你是机器人，轻则返回 503，重则直接把你的 IP 段封掉。很多人自建代理池，跑着跑着成功率跌到 30% 以下，运维成本远超预期。

所以 Amazon product variations scraper 的挑战有两层：

1. **数据层**：如何发现并遍历所有变体的 ASIN
2. **基础设施层**：如何绕过反爬，保证请求能真正打到 Amazon 并拿回数据

---

## 变体抓取的正确逻辑

直接说结论：抓变体不能只抓一个 URL，你需要一套递归遍历的策略。

**第一步：抓取父级产品页，找出所有变体维度**

父产品页的 HTML 中通常嵌入了一段 JSON 数据（藏在 `<script>` 标签里），里面包含 `twisterJS_defaultAsin` 或 `dimensionToAsinMap` 这类字段，记录了颜色 × 尺寸对应的 ASIN 映射表。

python
import re, json, requests

# 假设已通过代理 API 拿到 HTML
html = response.text

# 找出变体 ASIN 映射
pattern = r'"dimensionValuesDisplayData"\s*:\s*(\{.*?\})'
match = re.search(pattern, html, re.DOTALL)
if match:
    data = json.loads(match.group(1))


**第二步：遍历每个变体 ASIN，逐一请求详情页**

拿到 ASIN 列表之后，对每个 ASIN 发一个独立请求，URL 格式是：


https://www.amazon.com/dp/{ASIN}


每个 ASIN 对应一个独立的变体页面，上面有该变体专属的价格、库存、评分信息。

**第三步：汇总数据，导出 CSV 或 JSON**

把所有变体的数据收集到一个列表里，再统一写入文件。

这套逻辑本身不复杂，但难点在于：**第一步和第二步的每一个请求，都需要能稳定打穿 Amazon 的反爬墙**。

---

## 自建方案 vs 使用 API 方案

很多工程师的第一反应是自己搭代理池 + 旋转 IP。这条路走得通，但成本比想象中高。

| 维度 | 自建方案 | API 方案（如 ScraperAPI） |
|------|----------|--------------------------|
| 初期开发成本 | 高，需要搭代理池、处理 WAF | 低，几行代码接入 |
| 成功率 | 初期高，随 Amazon 更新下降 | 稳定，由服务商维护 |
| 维护成本 | 持续高，需要跟进反爬策略 | 接近零 |
| 扩展性 | 受限于代理资源 | 按需付费，弹性扩容 |
| 适合场景 | 超大规模、极度定制化需求 | 大多数商业项目 |

如果你的核心业务不是"研究反爬"，自建方案其实是在把精力花在刀刃以外的地方。

---

## ScraperAPI：专门为 Amazon 变体抓取优化的结构化数据接口

说到 API 方案，ScraperAPI 是目前在 Amazon 抓取场景里口碑比较稳的一个选择。它有专门针对 Amazon 产品页面的结构化数据接口（Structured Data Endpoint），可以直接用 ASIN 换回干净的 JSON，不需要你自己解析 HTML。

👉 [免费注册 ScraperAPI，领取 5,000 次免费请求额度](https://www.scraperapi.com/?fp_ref=coupons)

### 核心接口：Amazon Product API

ScraperAPI 的 Amazon Product API 接口地址如下：


GET https://api.scraperapi.com/structured/amazon/product


支持参数：

- `api_key`：你的 API Key（必填）
- `asin`：目标商品的 ASIN（必填）
- `tld`：Amazon 站点后缀，如 `com`、`co.uk`、`de`、`co.jp` 等
- `country_code`：地理定向国家代码，用于模拟特定地区的访问
- `output_format`：输出格式，支持 `json`（默认）和 `csv`

返回数据包含：商品名称、价格、品牌、评分、图片、完整描述，以及**所有变体的详情**（颜色、尺寸、各变体 ASIN 等）。这正是 Amazon product variations scraper 最核心的需求。

### Python 示例代码

python
import requests

payload = {
    'api_key': 'YOUR_API_KEY',
    'asin': 'B07FTKQ97Q',   # 替换为目标商品 ASIN
    'tld': 'com',            # 抓取 amazon.com
    'country_code': 'us'     # 从美国 IP 发起请求
}

response = requests.get(
    'https://api.scraperapi.com/structured/amazon/product',
    params=payload
)

data = response.json()

# 获取商品名称
print(data.get('name'))

# 获取所有变体
variants = data.get('variants', [])
for v in variants:
    print(v.get('asin'), v.get('color'), v.get('size'), v.get('price'))


几行代码搞定，不需要写 HTML 解析器，不需要维护代理池。

### 批量抓取多个 ASIN 的变体

如果你有一批 ASIN 要处理，直接套一个循环：

python
import requests, time, csv

API_KEY = 'YOUR_API_KEY'
asin_list = ['B07FTKQ97Q', 'B098FKXT8L', 'B09RX4KS1G']  # 你的 ASIN 列表

all_variants = []

for asin in asin_list:
    payload = {
        'api_key': API_KEY,
        'asin': asin,
        'tld': 'com'
    }
    r = requests.get(
        'https://api.scraperapi.com/structured/amazon/product',
        params=payload
    )
    data = r.json()
    variants = data.get('variants', [])
    for v in variants:
        v['parent_asin'] = asin
        all_variants.append(v)
    
    time.sleep(1)  # 控制请求速率

# 导出 CSV
if all_variants:
    keys = all_variants[0].keys()
    with open('amazon_variants.csv', 'w', newline='', encoding='utf-8') as f:
        writer = csv.DictWriter(f, fieldnames=keys)
        writer.writeheader()
        writer.writerows(all_variants)

print(f'共抓取 {len(all_variants)} 条变体数据')


---

## Amazon 抓取的 Credit 计费逻辑

ScraperAPI 是按 credit（请求额度）计费的，不同页面的消耗不一样，这一点需要提前搞清楚。

- **普通页面**：1 credit / 次
- **Amazon 产品页**：5 credits / 次（因为 Amazon 的反爬难度更高，ScraperAPI 投入了专门的基础设施）
- **Google / Bing**：25 credits / 次
- **LinkedIn**：30 credits / 次
- **受 Cloudflare 等保护的站点**：额外 +10 credits

也就是说，如果你用 Hobby 计划（100,000 credits/月），纯抓 Amazon 产品页的话，相当于每月可以处理 20,000 次请求。

---

## ScraperAPI 套餐完整对比

| 套餐 | 月付价格 | 年付价格 | API Credits | 并发线程 | 地理定向 | Pay-as-you-go | 购买链接 |
|------|---------|---------|------------|--------|---------|--------------|---------|
| **Hobby** | $49/月 | $44.10/月 | 100,000 | 20 | 仅美国 & 欧盟 | ❌ |  [开始试用](https://www.scraperapi.com/?fp_ref=coupons) |
| **Startup** | $149/月 | $134.10/月 | 1,000,000 | 50 | 仅美国 & 欧盟 | ❌ |  [开始试用](https://www.scraperapi.com/?fp_ref=coupons) |
| **Business** | $299/月 | $269.10/月 | 3,000,000 | 100 | 全球 | ❌ |  [开始试用](https://www.scraperapi.com/?fp_ref=coupons) |
| **Scaling** ⭐ | $475/月 | $427.50/月 | 5,000,000 | 200 | 全球 | ✅ |  [开始试用](https://www.scraperapi.com/?fp_ref=coupons) |
| **Professional** | $975/月 | $877.50/月 | 10,500,000 | 300 | 全球 | ✅ |  [开始试用](https://www.scraperapi.com/?fp_ref=coupons) |
| **Advanced** | $1,975/月 | $1,777.50/月 | 21,500,000 | 500 | 全球 | ✅ |  [开始试用](https://www.scraperapi.com/?fp_ref=coupons) |
| **Enterprise** | 定制 | 定制 | 22,000,000+ | 500+ | 全球 | ✅ |  [联系销售](https://www.scraperapi.com/?fp_ref=coupons) |

**所有套餐均包含的基础功能：**
- JS 渲染
- 高级住宅代理 & 移动端 IP
- CAPTCHA 自动破解
- JSON 自动解析
- 自动重试机制
- 无限带宽
- 99.9% 可用性保证

**年付方案可省 10%**，对于长期运行的抓取项目来说是个不错的省钱方式。新用户注册还有 7 天试用期 + 5,000 免费 credits，不需要绑定信用卡。

> 👉 [点这里免费注册，领取试用额度](https://www.scraperapi.com/?fp_ref=coupons)

---

## 套餐选择建议

**小项目 / 验证阶段**：先免费试用，觉得好用再上 Hobby（$49/月）。100,000 credits 对于小规模 Amazon 变体采集够用了，抓 20,000 个 ASIN 没问题。

**中等规模电商数据需求**：Startup（$149/月）的 1,000,000 credits 是个相对平衡的点，50 个并发线程跑批量任务效率也不差。

**需要全球地理定向**：Business 及以上才支持全球地理定向，如果你要抓不同国家站点的本地化价格（比如对比 amazon.de 和 amazon.co.uk 的同款价格），Business 起步是必须的。

**规模化生产环境**：Scaling（$475/月）是官网标注的"Most Popular"，支持 Pay-as-you-go，不怕月中跑完额度。对于做价格监控、选品工具、竞品分析的团队来说，这个级别基本够用。

---

## 除了变体，还能抓哪些 Amazon 数据？

ScraperAPI 的 Amazon 结构化数据接口不止产品页这一个，整个生态还覆盖：

- **Amazon Search API**：抓搜索结果页，获取关键词下的产品列表、广告位信息
- **Amazon Seller Offers API**：抓某个 ASIN 下所有卖家的报价，监控价格竞争
- **Best Sellers API**：抓分类目下的畅销榜
- **Reviews API**：获取某产品的公开评论数据

配合 DataPipeline 功能（无代码可视化调度），还可以定时任务化运行，自动把数据推送到 Webhook 或者数据库，不用守着跑脚本。

---

## 抓取 Amazon 变体数据合法吗？

这是一个经常被问到的问题。

从法律层面看，抓取 Amazon 上的公开产品数据（价格、标题、变体信息等）通常被认为是合法的，因为这些是公开可访问的信息，不涉及个人隐私数据。多起相关法律判例（包括 hiQ Labs v. LinkedIn 案）也支持抓取公开数据的合法性。

但要注意几条边界：

- 不要抓取需要登录才能访问的数据
- 不要以可能损害 Amazon 服务器正常运行的频率发请求
- 不要将数据用于与 Amazon 直接竞争的商业场景（这会触碰服务条款）

做 市场调研、选品分析、价格监控等正常商业用途，在技术和法律层面都是清晰的。

---

## 小结

抓 Amazon 的商品变体数据，核心问题只有两个：找到所有变体 ASIN、让每一次请求都能正常返回数据。

自建方案解决得了前者，但后者的维护成本会随时间上涨。ScraperAPI 的 Amazon Product API 把两个问题都包掉了——直接传 ASIN，回来就是干净的结构化 JSON，变体信息一并返回，不需要你去解析 HTML，也不需要操心 IP 和 WAF 的问题。

如果你正在做 Amazon 相关的数据项目，值得先拿免费试用额度跑一跑，看看成功率和返回格式是不是符合你的需求。

👉 [免费注册 ScraperAPI，立即开始抓取](https://www.scraperapi.com/?fp_ref=coupons)
