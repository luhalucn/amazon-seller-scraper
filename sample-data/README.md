# 亚马逊德国站 (`amazon.de`) 真实采集成果样例（脱敏展示）

> 为保护第三方商家隐私并遵守平台规范，样例中的 **法定公司名、VAT 税号、电话、邮箱及详细门牌地址** 均已脱敏处理；以下任务统计与字段完整率均来自本软件单次真实批处理任务（`2026-11-15`）。
>
> 完整一键采集工具见：[amazon-seller-scraper](https://github.com/luhalucn/amazon-seller-scraper) ｜ 觉得效果不错欢迎点右上角 **★ Star** 收藏！

## 一、 真实任务统计与字段完整率

| 统计项 | 真实结果 | 完整率 | 说明 |
| :--- | :---: | :---: | :--- |
| 搜索关键词 | **90** 个 | — | 德国站多类目批量导入 |
| Step 1：商品 ASIN | **13,494** 条 | 100.0% | 含标题、售价、评分、评论数、广告标识 |
| Step 2：去重第三方卖家 | **2,764** 家 | 100.0% | 自动排除 21 国官方自营 ID |
| Step 3：成功提取商家档案 | **2,762** 家 | **99.9%** | 深度解析 `/sp?seller=ID` |
| ↳ 法定公司名 | 2,731 家 | **98.9%** | 公开样例已脱敏 |
| ↳ 营业地址 | 2,730 家 | **98.8%** | 公开样例保留邮编前缀/国家 |
| ↳ 公开电话 | 2,761 家 | **100.0%** | 公开样例中间位已脱敏 |
| ↳ 公开邮箱 | 2,755 家 | **99.7%** | 公开样例已脱敏 |
| ↳ 店铺评价摘要 | 2,760 家 | **99.9%** | 好评率与评分数 |
| ↳ VAT 税号 | 1,861 家 | **67.4%** | 欧洲合规卖家特征 |

### 商家归属国家 / 地区分布（Top 8）

| 国家 / 地区 | 卖家数量 | 占比 |
| :--- | :---: | :---: |
| 中国 (CN) | 2,222 | 80.4% |
| 中国香港 (HK) | 245 | 8.9% |
| 德国 (DE) | 92 | 3.3% |
| 英国 (UK) | 82 | 3.0% |
| 未知 | 32 | 1.2% |
| 西班牙 (ES) | 19 | 0.7% |
| 其他 | 14 | 0.5% |
| 美国 (US) | 14 | 0.5% |

## 二、 导出文件直接下载体验

- **[amazon_de_sample_showcase.xlsx](./amazon_de_sample_showcase.xlsx)**（推荐！含 **4 个美化工作表**：统计汇总 + 三步各 20 条样例）
- **[sample_de_products_20.csv](./sample_de_products_20.csv)**（Step 1 商品样例，UTF-8-SIG）
- **[sample_de_sellers_20.csv](./sample_de_sellers_20.csv)**（Step 2 店铺样例，UTF-8-SIG）
- **[sample_de_seller_details_20_masked.csv](./sample_de_seller_details_20_masked.csv)**（Step 3 工商详情样例·已脱敏，UTF-8-SIG）

## 三、 Step 3 工商详情样例预览（前 12 条 · 已脱敏）

| Seller ID | 店铺名称 | 法定公司名（脱敏） | 国家 | VAT（脱敏） | 电话（脱敏） | 邮箱（脱敏） | 评价摘要 |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| `A3LQD8M87ZGGWK` | UJAUBKJOG | Guan***gSi | 中国 (CN) | `DE46*****11` | `+86 **** 620` | `lu***@ou***.com` | 100% positive lifetime (4 to |
| `A3QRCDO9GT1LAE` | Rapidly | yiwu***gsi | 中国 (CN) | `DE32*****78` | `+86 **** 526` | `ye***@16***.com` | 100% positive in the last 12 |
| `A3E6A52RF308DA` | Peakvite | shen***gsi | 中国 (CN) | `DE45*****84` | `+86 **** 971` | `pe***@ou***.com` | 100% positive in the last 12 |
| `A2V1N8SV4S16IU` | SZFHTD-EU | shen***gsi | 中国 (CN) | `DE46*****17` | `+86 **** 790` | `sz***@12***.com` | 92% positive in the last 12  |
| `A8G0JWAAO6IIS` | TecTake GmbH | TecTake *** Roland | 德国 (DE) | `DE27*****51` | `+49 **** 920` | `ve***@te***.de` | 92% positive in the last 12  |
| `A9QS9ONKQK6GW` | MissPretty | JYUN *** LIMITED | 中国香港 (HK) | `GB51*****36` | `+86 **** 041` | `du***@jy***.com` | 58% positive in the last 12  |
| `A3QWT2A932BQ49` | jijuii | ZHAN***GSI | 中国 (CN) | `DE46*****92` | `+86 **** 042` | `ji***@12***.com` | 25% positive in the last 12  |
| `AA7UXG0OEA7HQ` | Ziqingyun | Dongguan *** LTD | 中国 (CN) | `DE36*****06` | `+86 **** 060` | `zh***@16***.com` | 95% positive lifetime (19 to |
| `A3UOHSNYAM13KK` | Funidelia DE-AT | Funiglobal *** S.L. | 西班牙 (ES) | `DE29*****13` | `+34 **** 841` | `ru***@fu***.de` | 83% positive in the last 12  |
| `A3F3IDALFN4ORD` | bwoosa | CHENG *** LTD | 英国 (UK) | `DE36*****12` | `+44 **** 176` | `zh***@ou***.com` | 97% positive in the last 12  |
| `A2K27ICXCE6HF8` | LoudShop | Completely *** Limited | 英国 (UK) | `DE36*****30` | `+44 **** 725` | `re***@ci***.com` | 25% positive in the last 12  |
| `AQ5URF32EP45N` | Sthxyfaith | AL *** L.L.C | 其他 | `DE46*****07` | `+86 **** 462` | `33***@q***.com` | 100% positive lifetime (1 to |

## 四、 Step 1 商品样例预览（前 8 条）

| ASIN | 商品标题（截断） | 售价 (EUR) | 评分 | 评论数 |
| :--- | :--- | :---: | :---: | :---: |
| `B004MNROMS` | Fever 22016 Women's Sister Costume Dress a | 43.62 | 4.0 out of 5 stars | 1.1K |
| `B0C629Y2WH` | Morph Women's Zombie Costume, Scary Hallow | 22.14 | 4.3 out of 5 stars | 307 |
| `B099PMHSPT` | VALICLUD Police Costume for Women, Police  | 28.36 | 3.6 out of 5 stars | 52 |
| `B08194WLPD` | W Widmann Milano Party Fashion Police Cost | 26.58 | 3.4 out of 5 stars | 68 |
| `B0HCV685VZ` | Women's Police Costume 8 Pieces Police Off | 27.67 | 3.5 out of 5 stars | 2 |
| `B001CVI0ZI` | Leg Avenue 85463 Deluxe Swat Commander Cos | 72.27 | 4.0 out of 5 stars | 434 |
| `B01DZWYWKI` | Leg Avenue 85555 Fancy Dress, Black, Size: | 79.72 | 3.9 out of 5 stars | 58 |
| `B0HBQW6N7S` | Police Costume Women's Men's Set with Hand | 16.60 | 5.0 out of 5 stars | 5 |

---

需要获取完整采集软件或定制其他国家站点报表？前往 **[GitCode 免登录高速下载](https://gitcode.com/luhalucn/amazon-seller-scraper/releases)** 或访问 **[官网展示页](https://luhalucn.github.io/amazon-seller-scraper/)**。
