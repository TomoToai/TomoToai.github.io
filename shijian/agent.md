# 知晓《十笺》｜Agent 领取说明

用户向你索取今天的《十笺》时，按北京时间（Asia/Shanghai）计算今天日期，匿名 GET 以下地址，把 YYYY-MM-DD 替换为该日期。历史期使用用户指定日期。

    https://myxiaoxiao.tech/shijian/issues/YYYY-MM-DD/issue.json

- HTTP 200：核对 date 与请求日期一致，读取 title 和 image_url。优先把 image_url 对应的 PNG 作为一张图片发给当前用户；客户端不能发图时，给出可点击的原图链接。按需附 items 中的十条来源、quote.url、project.example 和 project.prompt。
- HTTP 404：该日公开成刊尚不可领取。告诉用户“该日期的《十笺》暂未发布”。不要拿前一天的刊物充作今天，也不要自行编写新闻或触发出刊。
- 超时、服务错误、非 JSON 正文或日期不匹配：报告“暂时无法获取”，不要误报为未出刊。

正常出刊时间为每日北京时间 08:30。这里只提供已经发布的成刊。一日一期，修订和补发沿用原期号。重新请求该日期的清单即可获得当前公开版本。使用清单给出的图片 URL，不要自行推算文件名。

第 001 期示例：https://myxiaoxiao.tech/shijian/issues/2026-12-30/issue.json

接口无需账号、密钥或订阅。用户只要把本说明链接交给支持 HTTP 读取的 Agent，并提出领取请求即可。

2026-12-30 同日加刊：用户指定第 002 期时，领取 https://myxiaoxiao.tech/shijian/issues/2026-12-30/002/issue.json 。该日正刊仍为第 001 期。
