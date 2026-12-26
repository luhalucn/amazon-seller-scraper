<div align="center">

<img src="images/logo.png" width="108" alt="亚马逊商家详细信息采集软件 Logo" />

# 亚马逊商家详细信息采集软件

<h3>覆盖全球 24 国站点的一键式亚马逊卖家工商档案采集桌面工作台</h3>

<p>
  <a href="https://luhalu.cn/doc/amazon.html">
    <img src="images/badge_cta.svg" height="34" alt="立即查看使用指南与官方下载" />
  </a>
</p>

<p>
  <img src="images/badges_row.svg" height="24" alt="v1.0.0 · Windows 桌面便携版 · 24 国亚马逊站点 · SQLite WAL + Excel · 官方手册" />
</p>

<p><a href="https://luhalucn.github.io/amazon-seller-scraper/">官网展示页 (GitHub Pages)</a> · <a href="https://luhalu.cn/doc/intro-amazon.html">产品详细介绍</a> · <a href="https://luhalu.cn/doc/amazon.html">官网试用引导</a> · <a href="https://gitcode.com/luhalucn/amazon-seller-scraper/releases">国内高速下载</a> · <a href="https://github.com/luhalucn/amazon-seller-scraper/releases/latest">GitHub 下载</a></p>

<p><strong>亚马逊商家详细信息采集软件</strong> 是一款面向跨境电商选品、供应链开发与 B2B 商家调研场景的 Windows 桌面采集工具。内置 <strong>SQLite WAL 高并发引擎、三层 HTTP 传输降级架构与智能代理 IP 管理池</strong>，只需输入关键词或导入 ASIN / Seller ID，即可一键完成 <strong>「搜索商品 → 提取店铺与 AOD 跟卖 → 采集工商详情与邮箱」</strong> 全流程，并导出中文美化格式 Excel 报表。</p>

<br />

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <h4>🌍 24 国站点全覆盖</h4>
      <sub>美 / 加 / 墨 / 巴 · 英 / 德 / 法 / 意 / 西<br />内置本土邮编与 21 国自营过滤</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <h4>⚡ 三步流程 + AOD 跟卖</h4>
      <sub>一键全流程 (1→2→3)<br />收紧 BuyBox 防广告污染 · 失败重试</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <h4>🔀 三层 HTTP 传输引擎</h4>
      <sub>curl_cffi → requests → curl.exe<br />指纹轮换 · 死代理快速熔断</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <h4>🛡️ 智能代理 IP 池</h4>
      <sub>多行代理缓冲 · 提取限流 · TTL<br />Captcha / 失效节点即刻淘汰</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <h4>🏢 工商档案与邮箱清洗</h4>
      <sub>公司名 / 税号 / 地址 / 电话 / 邮箱<br />多语种国家智能推断去噪</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <h4>📊 SQLite WAL + Excel</h4>
      <sub>历史 JSON 无感迁移 · 原子写盘<br />全文检索分页 · 中文美化 .xlsx</sub>
    </td>
  </tr>
</table>

<p><code>免装 Python 环境</code> · <code>本地 127.0.0.1 服务</code> · <code>四重 CSRF 防护</code> · <code>Nuitka 原生编译</code></p>

</div>

<br />

## 📊 真实采集成果展示（德国站 `amazon.de` 实测 + 脱敏样例下载）

一次真实批处理任务（**90 个关键词 → 13,494 条商品 ASIN → 2,764 家去重卖家 → 2,762 份完整工商档案，成功率 99.9%**）：

| 字段 | 真实提取数量 | 完整率 | 归属地 Top 4 |
| :--- | :---: | :---: | :--- |
| 公开电话 | 2,761 家 | **100.0%** | 🇨🇳 中国大陆：**2,222 家（80.4%）** |
| 店铺评价摘要 | 2,760 家 | **99.9%** | 🇭🇰 中国香港：**245 家（8.9%）** |
| 公开电子邮箱 | 2,755 家 | **99.7%** | 🇩🇪 德国本土：**92 家（3.3%）** |
| 法定公司名 / 营业地址 | 2,731 / 2,730 家 | **98.9% / 98.8%** | 🇬🇧 英国：**82 家（3.0%）** |
| VAT 税号 | 1,861 家 | **67.4%** | 另有西班牙/美国/法国/罗马尼亚等 |

- 👉 **[在线预览完整统计与脱敏样例表（sample-data/README.md）](sample-data/README.md)**
- 📥 **[下载 4-Sheet 美化 Excel 样例（amazon_de_sample_showcase.xlsx）](sample-data/amazon_de_sample_showcase.xlsx)**（含统计汇总 + 三步各 20 条脱敏样例）
- 📄 CSV 样例：[Step 1 商品](sample-data/sample_de_products_20.csv) · [Step 2 店铺](sample-data/sample_de_sellers_20.csv) · [Step 3 工商详情（已脱敏）](sample-data/sample_de_seller_details_20_masked.csv)

> *为保护隐私并遵守平台规范，公开样例中的法定公司名、VAT 税号、电话、邮箱与门牌地址均已做脱敏处理。*

<br />

## 🎁 免费开源数据：全球 24 国亚马逊站点与官方自营 ID 速查表

即使暂不使用本软件，也可以直接免费收藏复用我们整理维护的：
- **[Markdown 速查表：amazon-sites-reference.md](open-data/amazon-sites-reference.md)**（24 国站点域名 / 货币 / 推荐本土邮编 / 21 国官方自营 Merchant ID / Accept-Language）
- **[机读 JSON 数据：amazon-sites-reference.json](open-data/amazon-sites-reference.json)**（开发者可直接导入项目使用）

觉得有用欢迎点右上角 **★ Star** 收藏备用，后续站点更新不错过！

<br />

## 界面演示

<p align="center">
  <sub>现代本地 Web 采集工作台 · 24 国站点切换、一键三步流水线、关键词批量导入与实时日志</sub><br />
  <img src="images/showcase_workbench.png" width="100%" alt="亚马逊商家信息采集工作台" />
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <sub>代理 IP 池、站点 Cookie、并发线程与 AOD 跟卖参数配置</sub><br />
      <img src="images/showcase_proxy_config.png" width="100%" alt="代理 IP 池与并发参数配置" />
    </td>
    <td width="50%" align="center">
      <sub>零跨域官网网页扫码授权 / 本页扫码 / 账密与卡密激活</sub><br />
      <img src="images/showcase_web_login.png" width="100%" alt="账号登录与会员授权弹窗" />
    </td>
  </tr>
</table>

<br />

## 核心特性全景

<p align="center">
  <img src="images/feature_mindmap.svg" alt="亚马逊商家详细信息采集软件功能全景图" width="100%" />
</p>

### 三步全流程与功能速览

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>1️⃣ 第一步：关键词批量搜索 ASIN</h4>
      <ul>
        <li>支持多行手动输入或导入 TXT 关键词列表</li>
        <li>自定义每词采集页数，或勾选「采集到底」</li>
        <li>内置各站点本土推荐邮编（如 US <code>10001</code>），配合 Cookie 稳定配送地</li>
        <li>支持跳过第一步直接导入外部 ASIN 列表</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>2️⃣ 第二步：提取店铺与 AOD 跟卖</h4>
      <ul>
        <li>收紧版 BuyBox 解析器，严格杜绝广告位与关联模块误污染</li>
        <li>可选开启 <b>AOD 跟卖卖家提取</b>，挖掘自营占坑与多卖家商品</li>
        <li>内置 <b>21 国官方自营 Seller ID</b>，自动过滤亚马逊自营仅留第三方商家</li>
        <li>支持直接导入外部 Seller ID 列表</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>3️⃣ 第三步：商家工商详情与邮箱</h4>
      <ul>
        <li>深度解析商家档案页法定公司名称、注册号/VAT、营业地址</li>
        <li>提取公开客服电话与电子邮箱，自动过滤无效噪声与占位符</li>
        <li>多语种国家字段智能推断，归一化整理跨站商家数据</li>
        <li>每步均支持<b>失败项一键重试</b>与断点增量继续</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🛡️ 代理池与多通道传输</h4>
      <ul>
        <li><code>curl_cffi</code> → <code>requests</code> → <code>curl.exe</code> 自动降级兜底</li>
        <li>支持提取 API 链接或直填 <code>IP:PORT</code> 多行代理，留空直连</li>
        <li>自定义代理池上限、单 IP 并发、TTL 存活与 ±30% 随机访问延迟</li>
        <li>遇验证码（Captcha）或死链立即淘汰并熔断，保护采集吞吐</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>💾 SQLite WAL 与美化导出</h4>
      <ul>
        <li>SQLite WAL 模式支持高并发采集读写，防止锁库与数据丢失</li>
        <li>原子写盘保护，兼容历史 JSON 数据自动无感迁移入库</li>
        <li>内置 ASIN / 店铺 / 邮箱 / 电话快速检索、全文匹配与分页浏览</li>
        <li>三步数据均可一键导出排版美观的中文表头 <code>.xlsx</code> Excel 报表</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🔐 安全本地控制台与便携交付</h4>
      <ul>
        <li>默认绑定 <code>127.0.0.1</code> 本地回环地址，搭配四重 CSRF 防护</li>
        <li>桌面小窗一键启停与状态提示，另保留 <code>--legacy-tk</code> 传统界面模式</li>
        <li>Nuitka 原生编译绿色便携包，解压即用无需配置 Python 环境</li>
        <li>实时分级日志监控与「打开本地输出目录」快捷入口</li>
      </ul>
    </td>
  </tr>
</table>

<details>
<summary>展开完整技术规格与模块架构</summary>

<br />

- **核心模块分层**：
  - `sites.py`：全球 24 国亚马逊站点注册表、21 国官方自营 ID 识别、多语种国家推断。
  - `proxy_pool.py`：多行缓冲、提取限流、TTL 过期回收、Captcha / 死链即刻淘汰。
  - `http_transport.py`：三层通道（`curl_cffi` → `requests` → `curl.exe`）与指纹轮换、死代理快速熔断。
  - `parsers.py`：搜索列表、收紧版 BuyBox、AOD 跟卖弹窗、商家工商档案与邮箱清洗。
  - `storage.py` & `excel_exporter.py`：SQLite WAL 存储引擎、原子写盘、历史 JSON 迁移、中文美化 Excel 生成。
  - `pipeline_runner.py` & `scraper_service.py`：三步流水线编排、一键全流程、失败重试与外部导入服务层。
  - `web_server.py` & `launcher_window.py`：本地 `127.0.0.1` HTTP 控制台（四重 CSRF 防护）及桌面启动小窗。
- **可选环境变量**：`APP_AUTH_BASE_URL`、`APP_DOC_URL`、`APP_MALL_URL`。
- **本地配置与数据**：参数持久化于 `scraper_config.json`，采集数据库与导出的 `.xlsx` 报表集中存放于 `output/` 目录。
- **打包与交付**：内置 `installer/build_nuitka.ps1`，支持一键生成纯净核心目录、绿色 `.zip` 便携包及 Inno Setup `Setup.exe` 安装向导。

</details>

<br />

## 下载安装与快速上手

### 最新版高速下载（三平台 Releases 实时同步）

| 下载渠道 | 适用网络 | 最新版 `amazon-seller-scraper-v1.0.0.zip` 入口 |
| :--- | :--- | :--- |
| **GitCode（CSDN / AtomGit）** | 🇨🇳 国内推荐（高速直连） | [前往 GitCode Releases 下载](https://gitcode.com/luhalucn/amazon-seller-scraper/releases) |
| **Gitee（码云）** | 🇨🇳 国内备用镜像 | [前往 Gitee Releases 下载](https://gitee.com/luhalucn/amazon-seller-scraper/releases) |
| **GitHub（主仓库）** | 🌍 全球 / 海外 / 跨境网络 | [前往 GitHub Releases 下载](https://github.com/luhalucn/amazon-seller-scraper/releases/latest) |

### 客户端使用（推荐）

1. 从上方任一 **Releases** 入口下载并解压 **`amazon-seller-scraper-v1.0.0.zip`**（Windows 便携完整版，解压即用）。
2. 双击主程序启动桌面小窗，浏览器自动打开本地工作台（`127.0.0.1`）。
3. 顶部选择目标国家站点 → 点击 **「网页扫码登录」** 完成授权 → 填入关键词并点击 **「一键全流程 (1→2→3)」** 即可开始采集并导出 Excel。

### 源码运行与验收测试

```bash
# 使用 Python 运行（默认打开本地 Web 控制台 + 桌面小窗）
python 采集软件完整.py

# 使用传统 Tkinter 界面模式启动
python 采集软件完整.py --legacy-tk

# 运行全量优化验收测试套件
python 测试文件夹/test_optimizations_suite.py
```

## 生态联动

| 产品 | 定位 | 适用场景 |
| :--- | :--- | :--- |
| **亚马逊商家详细信息采集软件**（本项目） | 桌面端 24 国亚马逊商家深采 | 大规模关键词 / ASIN 批处理、AOD 跟卖、代理池高并发与工商详情导出 |
| **[全域数据采集与AI创作神器](https://luhalu.cn/doc/plugin.html)** | Chrome / Edge 原生侧边栏扩展 | 17 大社媒 / 跨境（含 Amazon、eMAG、Cdiscount 等）/ AI 自动发布 |
| **[插件中枢软件 · AI 与视频生成工作台](https://luhalu.cn/doc/ai-video.html)** | 本地 AI 网关 + 视频生成 + MCP 中枢 | AI 智能体调用、自动配音出片与浏览器自动化编排 |

## 技术交流与定制支持

欢迎加入交流群或添加作者微信，获取软件安装包、代理配置答疑，或咨询 **跨境数据定制 / 爬虫脚本 / 自动化工具开发**。

- **QQ 交流群**：`1132553822`（数据采集运营插件交流群）
- **官方使用指南**：[https://luhalu.cn/doc/amazon.html](https://luhalu.cn/doc/amazon.html) ｜ **产品手册中心**：[https://luhalu.cn/doc/](https://luhalu.cn/doc/)

<table>
  <tr>
    <td width="33%" align="center">
      <img src="images/wechat_contact_qr.jpg" width="160" alt="作者微信二维码" /><br />
      <sub><b>作者微信</b>（长期有效）</sub>
    </td>
    <td width="33%" align="center">
      <img src="images/qq_group_qr.jpg" width="160" alt="QQ 交流群二维码" /><br />
      <sub><b>QQ 交流群</b>（群号 <code>1132553822</code>）</sub>
    </td>
    <td width="33%" align="center">
      <img src="images/wechat_group_qr.jpg" width="160" alt="微信交流群二维码" /><br />
      <sub><b>微信交流群</b>（至 1月2日有效，失效请加作者微信）</sub>
    </td>
  </tr>
</table>
