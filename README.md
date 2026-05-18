# Scrapy 配合 Scraper API 抓数据，我踩过的坑和最终跑通的方案

刚开始用 Scrapy 写爬虫那会儿，我以为反爬不过是个小问题。结果第一个项目上线三天，IP 就被封了一批，换代理池又要维护，JavaScript 渲染的页面更是直接卡死。折腾了两周，我才意识到自己在用 20% 的时间写业务逻辑，剩下 80% 全在跟反爬机制死磕。

后来换了 Scraper API，情况完全不一样了。

**产品速览：**

- **是什么**：一个专为爬虫场景设计的代理 API，内置 IP 轮换、浏览器指纹伪装、JavaScript 渲染

- **适合谁**：用 Scrapy / Requests / Playwright 写爬虫、需要稳定绕过反爬的开发者

- **价格起步**：免费套餐可用，付费套餐从 $49/月起

---

## Scrapy 接入 Scraper API 的实际方式，不只是换个代理地址

很多人第一反应是把 Scraper API 当普通代理用，直接塞进 Scrapy 的 `PROXY` 设置里。这样能跑，但没发挥出它的价值。

Scraper API 提供两种接入方式：一种是把目标 URL 拼接到它的 API endpoint，另一种是用它的 SDK 直接调用。Scrapy 里最干净的做法是写一个自定义 Middleware，把所有请求的 URL 自动转换成 Scraper API 格式，业务代码完全不用动。

大概长这样：

```python
import scrapy
from urllib.parse import urlencode

API_KEY = 'your_api_key'

class ScraperApiMiddleware:
    def process_request(self, request, spider):
        payload = {
            'api_key': API_KEY,
            'url': request.url,
            'render': 'true',  # 需要 JS 渲染时开启
        }
        request = request.replace(
            url='https://api.scraperapi.com/?' + urlencode(payload)
        )
        return request
```

然后在 `settings.py` 里启用这个 Middleware，所有 Spider 就自动走 Scraper API 了。我自己用这套方案跑了一个电商价格监控项目，原来每天要手动换一次代理，现在完全不用管。

👉 [在官网查看 Scraper API 完整文档与 SDK](https://www.scraperapi.com/?fp_ref=coupons)

---

## JavaScript 渲染这关，Scrapy 原生过不了

Scrapy 本身不渲染 JS，这是它的设计取舍，不是缺陷。但现实是，越来越多的目标站点用 React / Vue 动态加载内容，`response.css()` 拿到的全是空壳。

以前的解法是接 Splash 或者 Playwright，配置复杂，还要自己维护渲染服务。Scraper API 的 `render=true` 参数直接在云端帮你渲染好再返回 HTML，Scrapy 这边收到的就是完整 DOM，解析逻辑一行不用改。

老实说，我一开始对这个功能半信半疑，觉得渲染质量可能不稳定。实际跑下来，主流电商和新闻站的渲染成功率相当高，偶尔遇到特别复杂的 SPA 才需要额外调参。

渲染请求会消耗更多 API 积分（通常是普通请求的 5-25 倍，具体看套餐），所以建议只对真正需要 JS 的页面开 `render=true`，静态页面走普通模式，省积分。

👉 [锁定支持 JS 渲染的 Scraper API 套餐](https://www.scraperapi.com/?fp_ref=coupons)

---

## 反爬这件事，自己维护代理池有多累

我维护过一个自建代理池，高峰期要管几百个 IP，每天有 10%-20% 的 IP 失效，要写脚本定时检测、剔除、补充。遇到目标站升级反爬策略，整个池子可能一夜之间全废。

Scraper API 把这些全包了：IP 轮换、User-Agent 轮换、请求头伪装、地理位置模拟，都在 API 层面处理。你只管发请求，它负责让请求看起来像真实用户。

它还有一个 Geotargeting 功能，可以指定请求从特定国家/地区发出，对需要抓取地区限定内容的场景很有用。这个功能在 Hobby 套餐以上才有，免费套餐不包含。

---

## 全套餐对比，按实际用量选

| 套餐 | 月API 积分 | 并发请求数 | JS 渲染 | 地理定向 | 价格 | 行动 |
| ------ | ------------ | -------- | --------- | ------ | --- | --- |
| Free | 1,000 积分 | 5 | ✓ | ✗ | $0 | [免费开始用 Free 套餐](https://www.scraperapi.com/?fp_ref=coupons) |
| Hobby | 250,000 积分 | 10 | ✓ | ✗ | $49/月 | [直达 Hobby 套餐官网下单](https://www.scraperapi.com/?fp_ref=coupons) |
| Startup | 1,000,000 积分 | 25 | ✓ | ✗ | $149/月 | [直达 Startup 套餐官网下单](https://www.scraperapi.com/?fp_ref=coupons) |
| Business | 3,000,000 积分 | 50 | ✓ | ✗ | $299/月 | [直达 Business 套餐官网下单](https://www.scraperapi.com/?fp_ref=coupons) |

*积分消耗说明：普通请求 1 积分，JS 渲染请求根据复杂度消耗 5-25 积分。*

---

## 常见问题

### Scrapy 能直接用 Scraper API 吗，还是要装额外的库？

不需要额外安装 Scraper API 专属库。通过自定义 Middleware 改写请求 URL 就能接入，Scrapy 原生支持。如果想用官方 Python SDK，`pip install scraperapi-sdk` 即可，但 Scrapy 项目里 Middleware 方式更灵活。

👉 [查看官方 Python SDK 文档](https://www.scraperapi.com/?fp_ref=coupons)

### 免费套餐的 1000 积分够用吗？

够测试和小规模验证。1000 个普通请求，或者 40-200 个 JS 渲染请求。用来跑通 Scrapy 接入流程、测试目标站的抓取逻辑完全够，正式项目建议升 Hobby。

### 请求失败了会扣积分吗？

Scraper API 对成功返回 2xx 状态码的请求才计费，请求失败不扣积分。这一点我亲自测过，目标站返回 404 或者连接超时，积分余额没有变化。

### Scrapy 的并发设置要怎么配合 Scraper API 的并发限制？

在 `settings.py` 里把 `CONCURRENT_REQUESTS` 设置成不超过你套餐并发数的值。比如 Hobby 套餐并发 10，就设 `CONCURRENT_REQUESTS = 10`，超出会被 API 端限流返回 429。

👉 [对比各套餐并发数，选适合你的方案](https://www.scraperapi.com/?fp_ref=coupons)

### 有退款保障吗？

有。Scraper API 提供退款政策，具体条款在官网账户条款页面可以查到。我自己没走过退款流程，但看过几个用户的反馈，客服响应速度还可以。

---

## 最后帮你做个决策

如果你只是想测试 Scrapy 接入流程、跑几个小项目，Free 套餐直接开始，不用掏钱。

如果你在做持续运行的爬虫项目，目标站有基本反爬措施，Hobby 套餐的 25 万积分加地理定向功能，够支撑中等规模的日常抓取任务。

如果你的项目需要大量 JS 渲染，或者同时跑多个 Spider，Startup 或 Business 套餐的积分量和并发数才能撑住，别在 Hobby 上硬撑然后月底积分不够用。

👉 [按我推荐的 Startup 套餐直接开通](https://www.scraperapi.com/?fp_ref=coupons)
