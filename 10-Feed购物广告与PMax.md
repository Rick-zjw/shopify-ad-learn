# 第10章 Feed、购物广告与 PMax

版本：1.0  
日期：2026-12-15  
对应周次：第 10 周，8 小时  
总控文件：`Shopify运营与广告投放-学习路径.md`  
上一章：`09-Google搜索与AI-Max.md`  
本章产出：`产出/10-Feed方案.md`

本章给两件商品写 Feed 标题和投放范围。标准购物广告负责主机，PMax 负责滤芯。两边不投放同一件商品。

第 16 节是答案。做完第 15 节再打开。

---

## 目录

1. 这 8 小时怎么用
2. 本章要解决的问题
3. 学完你能做什么
4. 和前面各章的关系
5. Feed 里哪些字段必须来自商品资料
6. 标题公式
7. GTIN、价格和有货状态
8. 三个自定义标签
9. 购物广告和 PMax 怎么分
10. PMax 里本章要看的控制项
11. 价格不一致时先改哪里
12. 标准方案
13. 没有账户时怎么完成
14. 常见误判
15. 练习
16. 答案
17. 验收
18. 资料来源

---

## 1. 这 8 小时怎么用

| 次序 | 时间 | 做什么 | 做完的标志 |
|---|---|---|---|
| 1 | 2 小时 | 读第 5 节到第 7 节 | 标题里每个片段都能指到字段 |
| 2 | 2 小时 | 写两个 SKU 的标题和标签 | 主机和滤芯标签不同 |
| 3 | 2 小时 | 写购物和 PMax 的范围 | 没有「全部商品」 |
| 4 | 2 小时 | 收成 Feed 方案 | 通过第 17 节 |

---

## 2. 本章要解决的问题

搜索广告用关键词选择意图。购物广告用商品数据选择展示。数据里的标题、价格和有货状态错了，广告会在错误的价格或错误的商品上出现。

本章把 `NS-RO-01` 和 `NS-FILTER-01` 分成两套投放，并规定价格不一致时先改数据。

---

## 3. 学完你能做什么

1. 用字段拼出可维护的标题，而不是写一句无法更新的广告语。
2. 没有 GTIN 时按规范声明，不编一个号码。
3. 用贡献利润率给主机打上高贡献标签，给滤芯打上耗材标签。
4. 让标准购物和 PMax 的商品范围不重叠。
5. 说出渠道优先级、预算分配、素材实验和受众排除是 PMax 里要查看的控制项。

---

## 4. 和前面各章的关系

| 已定内容 | Feed 里的用法 |
|---|---|
| 主机 499，滤芯标价 79，订阅 48 | Feed 价格用顾客当前会付的标价。订阅价不是默认价，除非商品页默认就是订阅 |
| 主机广告前贡献利润率 55.91% | 用来贴 high_margin，不是写进标题 |
| 滤芯打折后贡献约 20.31 | 不把滤芯叫成 high_margin |
| 投放集合只含主机 | 购物广告的落地必须是这个商品自己的页面 |
| 搜索战役已经负责非品牌主机词 | 购物广告不拿同一件主机再开一个「全部商品」PMax |
| 去除率待核实 | 标题里不写 |
| 尺寸待核实 | 标题里不写厘米 |

商品页默认展示一次购买价：主机 499，滤芯 79。Feed 与这个默认价一致。订阅 48 是另一种购买方式，不写进滤芯的默认 price 字段。

---

## 5. Feed 里哪些字段必须来自商品资料

| 字段 | 主机 | 滤芯 |
|---|---|---|
| brand | Northspring | Northspring |
| title | 按第 6 节公式生成 | 按同一公式生成 |
| id / SKU | NS-RO-01 | NS-FILTER-01 |
| price | 499 USD | 79 USD |
| availability | in_stock（教学设定为可售） | in_stock |
| link | 该商品的公开 URL | 该商品的公开 URL |
| GTIN | 没有就声明不存在 | 同样处理 |

标题公式里的每一个词都要能在商品资料或运营卡里找到。找不到的词，例如「99%」或具体尺寸，不能手写进 Feed。

商品数据规范：https://support.google.com/merchants/answer/7052112

---

## 6. 标题公式

```text
{brand} {installation} {product_type} {sku}
```

主机：

```text
Northspring Under-Sink Reverse Osmosis System NS-RO-01
```

滤芯：

```text
Northspring Replacement Filter NS-FILTER-01
```

installation 和 product_type 来自运营卡。主机是 Under-Sink 和 Reverse Osmosis System。滤芯没有台下安装方式，不用 Under-Sink 去凑格式，避免耗材看起来像另一台机器。

标题不放：

- 499 或 79。价格走 price 字段，避免标题和价格两处不一致。
- 去除率、健康词、每年两套。
- 520 或 48。

---

## 7. GTIN、价格和有货状态

没有真实 GTIN 时，按 Merchant Center 的规则把标识声明为不存在。不生成一个看起来像条码的数字。教学方案写：

```text
NS-RO-01：identifier_exists = no
NS-FILTER-01：identifier_exists = no
以后有真实条码，再改成 yes 并填 GTIN
```

价格用货币 USD。第 05 章的其他市场没有核实本地价格之前，不把 499 乘一个汇率写进那些国家的 Feed。

availability 只有在能履约时写 in_stock。第 03 章规定缺货时用到货通知，那时 Feed 改为 out_of_stock，并从购物投放里去掉。不要一边缺货一边保持 in_stock。

---

## 8. 三个自定义标签

自定义标签用来分组，不展示给顾客。

| 标签值 | 谁用 | 依据 |
|---|---|---|
| high_margin | 只有 NS-RO-01 | 未打折时广告前贡献利润率 55.91% |
| replenishment | 只有 NS-FILTER-01 | 耗材。订阅后贡献约 20.31，不叫高贡献 |
| clearance | 当前没有 SKU | 预留给真正降价清仓的商品 |

主机和滤芯不共用标签。新品标签本章也不贴，因为没有上架日期。

55.91% 是内部标签的理由，不写进 title。

---

## 9. 购物广告和 PMax 怎么分

| 投放 | 商品范围 | 不包含 |
|---|---|---|
| 标准购物 | custom label 等于 high_margin，且 in_stock。也就是 NS-RO-01 | 滤芯、清仓、缺货 |
| PMax | custom label 等于 replenishment，且 in_stock。也就是 NS-FILTER-01 | 主机、清仓、缺货 |

两边都不要选「全部商品」。范围重叠时，同一件商品的花费和认领会搅在一起，第 07 章的差额更难读。

搜索战役 `nb_ro_undersink` 继续负责主机的文字搜索。标准购物负责同一台主机在购物位上的展示。这是两种位置，不是两个互相包含全部库存的战役。主机不进入本章的 PMax。

滤芯没有搜索广告组。它的付费试投只放在这一个 PMax 里。第 13 章的邮件是另一条路径，不把邮件花费写进这个 PMax 的预算。

---

## 10. PMax 里本章要看的控制项

2026 年的 PMax 已经有这些控制项。名字以帮助中心当天页面为准。本章要求你在方案里给每一项留一个值，而不是写成「全部交给系统」。

| 控制项 | 本章的值 |
|---|---|
| 商品范围 | 只有 replenishment |
| 渠道优先级 | 先看购物和搜索是否吃掉了本应留给主机的预算。滤芯 PMax 不为主机词去抢 `nb_ro_undersink` |
| 预算 | 单独一笔，不和主机搜索的 179 美元 CPA 混成一个预算池 |
| 素材实验 | 只比较滤芯的两种素材，不把主机尺寸实验塞进来 |
| 受众排除 | 排除已经购买该滤芯、且第 13 章流程还在提醒的人。具体名单第 13 章再接 |

官方说明：https://support.google.com/google-ads/answer/10724817

2026 年更新入口：https://business.google.com/us/accelerate/announcements/google-ads-highlights-of-2026/

---

## 11. 价格不一致时先改哪里

Feed 的 price 和商品页上的默认价格必须相同。

不一致时的顺序：

1. 改商品资料里的价格或 Feed 规则，让两边都变成顾客现在看到的默认价。
2. 再检查购物广告。
3. 不先去改广告文案里的价格句。购物广告的价格来自数据，不来自那句文案。

主机默认价是 499。如果页面因为实验或折扣变成别的数，Feed 跟着默认购买价，而不是跟着客单价 520。

滤芯页面如果默认仍是 79，Feed 就是 79。订阅 48 写在购买选项里，不替换 Feed 的 price。否则购物广告会用订阅价吸引只想看标价的人，落地后又不一致。

---

## 12. 标准方案

```text
标题公式：{brand} {installation 或 replacement} {product_type} {sku}

NS-RO-01
title = Northspring Under-Sink Reverse Osmosis System NS-RO-01
price = 499 USD
availability = in_stock
identifier_exists = no
custom_label = high_margin
投放 = 标准购物
不进入 = PMax

NS-FILTER-01
title = Northspring Replacement Filter NS-FILTER-01
price = 79 USD
availability = in_stock
identifier_exists = no
custom_label = replenishment
投放 = PMax
不进入 = 标准购物，不进入 nb_ro_undersink

clearance = 空
缺货时 = availability 改为 out_of_stock，并退出对应投放

价格不一致时 = 先改数据和商品页默认价
```

---

## 13. 没有账户时怎么完成

用第 12 节。Merchant Center 的字段名以公开规范为准，不需要登录才能把标题公式写出来。

---

## 14. 常见误判

### 14.1 标题写成广告口号

「Save money and drink healthier」无法从字段更新，也含有未证实的健康承诺。

### 14.2 编造 GTIN

没有条码就声明不存在。

### 14.3 主机和滤芯都标 high_margin

滤芯订阅后的贡献靠近 20 美元，不是主机那一档。

### 14.4 两个战役都选全部商品

范围重叠。本章主机走购物，滤芯走 PMax。

### 14.5 用 48 当滤芯 Feed 价格

48 是订阅实付，不是默认标价。

### 14.6 价格不一致时先改文案

先改 price 和商品页默认价。

---

## 15. 练习

写进 `产出/10-Feed方案.md`。

1. 两个标题。
2. 两个价格、两个标签、GTIN 的处理。
3. 标准购物和 PMax 各包含哪个 SKU。
4. 价格不一致时的顺序。
5. clearance 当前为空。

---

## 16. 答案

与第 12 节一致。标题允许大小写差异，不允许额外的效果承诺。把主机放进 PMax 且同时留在标准购物里，不算通过。

---

## 17. 验收

1. 标题片段都能在运营卡里找到。
2. 没有编造的 GTIN，没有去除率。
3. 主机标签是 high_margin，滤芯标签是 replenishment。
4. 两种投放的商品范围不重叠。
5. 默认价格是 499 和 79，不是 520 和 48。
6. 价格冲突时先改数据。

---

## 18. 资料来源

- 商品数据规范：https://support.google.com/merchants/answer/7052112
- Performance Max：https://support.google.com/google-ads/answer/10724817
- 2026 年广告更新中的 PMax 控制项：https://business.google.com/us/accelerate/announcements/google-ads-highlights-of-2026/

Feed 是商品数据。它不代替第 09 章的关键词，也不代替第 08 章的页面实验。
