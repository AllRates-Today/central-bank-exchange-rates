# 各国央行官方汇率数据

[English](./README.md) | 简体中文

来自 **[140 多家中央银行和 60 多家税务及海关机关](https://allratestoday.com/zh/central-bank-rates-api/)** 的官方汇率，每天更新四次，历史数据最早可追溯至 1914 年。

包括中国人民银行人民币汇率中间价、国家外汇管理局折算率、中国海关计征汇率、欧洲央行欧元参考汇率、美联储 H.10、英格兰银行、日本银行，以及英国 HMRC 的月度汇率。这些是各机构自己的官方汇率，不是市场价，适用于开票、增值税申报、报关、转让定价和审计。

> **数据文件需要免费账户。** 本仓库不再存放 JSON 和 CSV 文件。[注册免费 API 密钥](https://allratestoday.com/zh/register/)后，可通过 API 或下方的 Hugging Face 数据集获取。

## 获取数据

1. 在 [allratestoday.com/zh/register/](https://allratestoday.com/zh/register/) 注册即可获取免费 API 密钥，无需信用卡。
2. 使用密钥调用 API，例如查询中国人民银行的最新官方汇率：

```sh
curl -H "Authorization: Bearer $ALLRATES_API_KEY" \
  "https://allratestoday.com/api/v1/central-bank/pboc/latest"
```

**Python**

```python
import os, requests

r = requests.get('https://allratestoday.com/api/v1/central-bank/pboc/latest',
                 params={'source': 'USD', 'target': 'CNY'},
                 headers={'Authorization': f"Bearer {os.environ['ALLRATES_API_KEY']}"}).json()
print(r['rate'], r['rate_date'])
```

**JavaScript**

```js
const r = await fetch('https://allratestoday.com/api/v1/central-bank/pboc/latest?source=USD&target=CNY', {
  headers: { Authorization: `Bearer ${process.env.ALLRATES_API_KEY}` },
}).then((r) => r.json());
```

最新汇率表适用于所有套餐；按日期查询和时间序列需要付费套餐。周末和节假日返回最近一次的官方汇率，并在 `rate_date` 中注明日期。完整参数见 [API 文档](https://allratestoday.com/zh/docs/)。

## 常用来源代码

| 机构 | 代码 | 本币 |
|---|---|---|
| [中国人民银行（人民币汇率中间价）](https://allratestoday.com/zh/central-bank-rates-api/pboc/) | `pboc` | CNY |
| [国家外汇管理局（各种货币对美元折算率）](https://allratestoday.com/zh/central-bank-rates-api/safe/) | `safe` | USD |
| [中国海关总署（计征汇率）](https://allratestoday.com/zh/tax-authority-rates-api/gacc/) | `gacc` | CNY |
| [香港金融管理局](https://allratestoday.com/zh/central-bank-rates-api/hkma/) | `hkma` | HKD |
| [香港银行公会](https://allratestoday.com/zh/central-bank-rates-api/hkab/) | `hkab` | HKD |
| [澳门金融管理局](https://allratestoday.com/zh/central-bank-rates-api/amcm/) | `amcm` | MOP |
| [欧洲中央银行](https://allratestoday.com/zh/central-bank-rates-api/ecb/) | `ecb` | EUR |
| [美联储](https://allratestoday.com/zh/central-bank-rates-api/fed/) | `fed` | USD |
| [日本银行](https://allratestoday.com/zh/central-bank-rates-api/boj/) | `boj` | JPY |
| [英国税务海关总署（HMRC）](https://allratestoday.com/zh/tax-authority-rates-api/hmrc/) | `hmrc` | GBP |

全部来源见[央行列表](https://allratestoday.com/zh/central-bank-rates-api/)和[税务与海关机关列表](https://allratestoday.com/zh/tax-authority-rates-api/)。

## 批量下载：Hugging Face

完整历史数据（每个机构一个 CSV）在 [Hugging Face](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates)。登录后在 **Get access** 表单中填写您的 AllRatesToday API 密钥，有效密钥约 5 分钟内获批。

```python
from datasets import load_dataset
ds = load_dataset("AllRatesToday/central-bank-exchange-rates", "rates")
```

引用格式与许可说明见[英文 README](./README.md#cite-this-dataset)。

## 相关链接

- [AllRatesToday 中文官网](https://allratestoday.com/zh/)
- [汇率 API](https://allratestoday.com/zh/exchange-rate-api/) · [API 文档](https://allratestoday.com/zh/docs/) · [套餐与价格](https://allratestoday.com/zh/pricing/)
- [央行官方汇率 API](https://allratestoday.com/zh/central-bank-rates-api/) · [中国人民银行人民币汇率中间价](https://allratestoday.com/zh/central-bank-rates-api/pboc/) · [国家外汇管理局折算率](https://allratestoday.com/zh/central-bank-rates-api/safe/)
- [税务与海关汇率 API](https://allratestoday.com/zh/tax-authority-rates-api/) · [中国海关计征汇率](https://allratestoday.com/zh/tax-authority-rates-api/gacc/)
- [中国内地银行外汇牌价 API](https://allratestoday.com/zh/bank-exchange-rate-api/cn/) · [香港银行外汇牌价 API](https://allratestoday.com/zh/bank-exchange-rate-api/hk/)
