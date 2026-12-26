# 全球 24 国亚马逊站点 · 邮编 · 官方自营 Seller ID 速查表

> 免费开源参考数据，方便跨境运营与开发者快速切换配送地邮编、语言头并过滤 Amazon 官方自营店铺。
> 
> 完整一键采集桌面工具见：[amazon-seller-scraper](https://github.com/luhalucn/amazon-seller-scraper) ｜ 觉得有用欢迎点右上角 **★ Star** 收藏备用！

- **机读 JSON 版本**：[amazon-sites-reference.json](./amazon-sites-reference.json)
- **覆盖范围**：24 个全球亚马逊站点（美洲 4 · 欧洲 11 · 亚太 5 · 中东与非洲 4）+ 21 个官方自营 Merchant ID

| 区域 | 站点代码 | 站点域名 | 货币 | 推荐本土邮编 | 官方自营 Merchant ID | Accept-Language |
| :--- | :---: | :--- | :---: | :---: | :--- | :--- |
| 美洲 | `US` | `www.amazon.com` | USD | `10001` | `ATVPDKIKX0DER` | `en-US,en;q=0.9` |
| 美洲 | `CA` | `www.amazon.ca` | CAD | `M5V 2T6` | `A3DWYIK6Y9EEQB` | `en-CA,en;q=0.9,fr-CA;q=0.8` |
| 美洲 | `MX` | `www.amazon.com.mx` | MXN | `06600` | `AVDBXBAVVSXLQ` | `es-MX,es;q=0.9,en;q=0.8` |
| 美洲 | `BR` | `www.amazon.com.br` | BRL | `01001-000` | `A1ZZFT5FULY4LN` | `pt-BR,pt;q=0.9,en;q=0.8` |
| 欧洲 | `UK` | `www.amazon.co.uk` | GBP | `SW1A 1AA` | `A3P5ROKL5A1OLE` | `en-GB,en;q=0.9` |
| 欧洲 | `DE` | `www.amazon.de` | EUR | `10115` | `A3JWKAKR8XB7XF` | `de-DE,de;q=0.9,en;q=0.8` |
| 欧洲 | `FR` | `www.amazon.fr` | EUR | `75001` | `A1X6FK5RDHNB96` | `fr-FR,fr;q=0.9,en;q=0.8` |
| 欧洲 | `IT` | `www.amazon.it` | EUR | `00100` | `A11IL2PNWYJU7H` | `it-IT,it;q=0.9,en;q=0.8` |
| 欧洲 | `ES` | `www.amazon.es` | EUR | `28001` | `A1AT7YVPFBWXBL` | `es-ES,es;q=0.9,en;q=0.8` |
| 欧洲 | `NL` | `www.amazon.nl` | EUR | `1012` | `A17D2BRD4YMT0X` | `nl-NL,nl;q=0.9,en;q=0.8` |
| 欧洲 | `SE` | `www.amazon.se` | SEK | `111 22` | `ANU9KP01APNAG` | `sv-SE,sv;q=0.9,en;q=0.8` |
| 欧洲 | `PL` | `www.amazon.pl` | PLN | `00-001` | `A2R2221NX79QZP` | `pl-PL,pl;q=0.9,en;q=0.8` |
| 欧洲 | `BE` | `www.amazon.com.be` | EUR | `1000` | `A3Q3FYJVX702M2` | `fr-BE,nl-BE;q=0.9,en;q=0.8` |
| 欧洲 | `IE` | `www.amazon.ie` | EUR | `D01` | — | `en-IE,en;q=0.9` |
| 欧洲 | `TR` | `www.amazon.com.tr` | TRY | `34000` | `A1UNQM1SR2CHM` | `tr-TR,tr;q=0.9,en;q=0.8` |
| 亚太 | `JP` | `www.amazon.co.jp` | JPY | `100-0001` | `AN1VRQENFRJN5` | `ja-JP,ja;q=0.9,en;q=0.8` |
| 亚太 | `AU` | `www.amazon.com.au` | AUD | `2000` | `A39IBJ37TRP1C6` | `en-AU,en;q=0.9` |
| 亚太 | `SG` | `www.amazon.sg` | SGD | `018956` | `A19VAU5U5O7RUS` | `en-SG,en;q=0.9` |
| 亚太 | `IN` | `www.amazon.in` | INR | `110001` | `AT95IG9ONZD7S` | `en-IN,en;q=0.9` |
| 亚太 | `CN` | `www.amazon.cn` | CNY | `100000` | — | `zh-CN,zh;q=0.9,en;q=0.8` |
| 中东与非洲 | `AE` | `www.amazon.ae` | AED | `00000` | `A2KKU8J8O8784X` | `en-AE,ar-AE;q=0.9,en;q=0.8` |
| 中东与非洲 | `SA` | `www.amazon.sa` | SAR | `11564` | `A17E79C6D8DWNP` | `ar-SA,en;q=0.8` |
| 中东与非洲 | `EG` | `www.amazon.eg` | EGP | `11511` | `ARBP9OOSHTCHU` | `ar-EG,en;q=0.8` |
| 中东与非洲 | `ZA` | `www.amazon.co.za` | ZAR | `2000` | — | `en-ZA,en;q=0.9` |

## 使用提示

1. **过滤亚马逊自营**：提取 BuyBox 或 AOD 跟卖列表时，对比 `seller` ID 是否命中上表 **官方自营 Merchant ID**，同时结合店铺名关键字（如 `amazon retail`、`amazon eu s.a.r.l.`、`amazon warehouse`）做双保险过滤。
2. **稳定本土配送地**：抓取 US / DE / UK / JP 等站点前，建议配合对应站点 **推荐本土邮编**（如 US `10001`、DE `10115`、JP `100-0001`）写入地址 Cookie，避免页面因默认 IP 隐藏报价或配送信息。
3. **爱尔兰 (`IE`) / 中国 (`CN`) / 南非 (`ZA`)**：上表中未列出官方自营 ID 的 3 个站点，建议以店铺名称关键词辅助判定。

---

欢迎提 [Issue](https://github.com/luhalucn/amazon-seller-scraper/issues) 或 PR 补充最新站点与自营 ID！
