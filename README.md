[1688 Com Supplier Scraper](https://apify.com/devcake/1688-com-supplier-scraper?fpr=data)

# 🏭 1688.com Supplier Scraper for Dropshippers & Amazon FBA Sellers

Find verified manufacturers and suppliers on China's largest B2B marketplace. Extract company profiles, factory certification levels, trust metrics, and manufacturing capabilities to identify reliable sourcing partners.

## Why This Matters for Dropshippers & FBA Sellers

| Your Need | What We Extract | Why It Matters |
| --- | --- | --- |
| 🛡️ Factory Verification | `factory_level`, `is_factory` | Certified manufacturers vs traders |
| 📊 Trust Score | `composite_score`, `repeat_rate` | Quality metrics for filtering |
| 🔧 Manufacturing | `oem_mode`, `manufacture_type` | OEM/ODM for private labeling |
| 📍 Location | `province`, `city`, `address` | Verify shipping zones |
| 📦 Products | `offers` array with CNY & USD pricing | See actual product portfolio with automatic USD conversion |
| 🔗 Contact | `company_url` | Direct supplier links |
| 💰 Pricing | `offer_price` with USD conversion | Quick price reference in both currencies |

## Perfect For

- 🚀 **New Dropshippers** verifying suppliers before first orders
- 📦 **Amazon FBA Sellers** finding certified factories for private labeling
- 🏷️ **Brand Builders** locating OEM/ODM manufacturers for custom products
- 🔍 **Product Researchers** validating capabilities before sampling
- 💰 **Sourcing Agents** building verified manufacturer databases

## Quick Start

```
{
  "queries": ["wireless earbuds factory"]
}
```

### Input Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `queries` | array | **Required** | Search keywords |
| `maxSuppliers` | integer | 20 | Suppliers per query |

## Output Data

### Supplier Profile

```
{
  "company_name": "Shenzhen Electronics Factory",
  "factory_level": "金牌制造",
  "is_factory": true,
  "composite_score": 4.5,
  "repeat_rate": 0.72,
  "ww_response_rate": 0.89,
  "sale_quantity_3m": 1560,
  "years_on_platform": 5,
  "oem_mode": "OEM;ODM",
  "offer_count": 3,
  "offer_subject": "Wireless Earbuds TWS Bluetooth 5.0",
  "offer_price": "15.50 ($2.17)",
  "company_url": "https://factory.1688.com",
  "offers": [
    {
      "subject": "Wireless Earbuds TWS Bluetooth 5.0",
      "price": 15.50,
      "price_usd": "$2.17",
      "detail_url": "https://detail.1688.com/offer/...",
      "pic_url": "https://cbu01.alicdn.com/img/ibank/...",
      "unit": "个",
      "brief": "Brand: XTKJ"
    }
  ]
}
```

**💡 Price Format:** All prices include automatic USD conversion at 1 CNY = 0.14 USD rate.

### Trust & Reliability Metrics

Filter suppliers using these quality indicators:

| Field | Description | Recommended Filter |
| --- | --- | --- |
| `composite_score` | Overall quality (1-5) | `>= 4.0` |
| `repeat_rate` | Repeat customers (0-1) | `>= 0.6` |
| `ww_response_rate` | Response speed (0-1) | `>= 0.8` |
| `years_on_platform` | Years active | `>= 2` |
| `sale_quantity_3m` | 3-month sales | Higher = popular |

### Factory Certification Levels

| Level | Chinese | Trust |
| --- | --- | --- |
| Gold | 金牌制造 | ⭐⭐⭐⭐⭐ Highest |
| Silver | 银牌制造 | ⭐⭐⭐⭐ |
| Unbranded | 无牌工厂 | ⭐⭐⭐ |

## Manufacturing Capabilities

Find suppliers by service type:

- **OEM** - Custom branding on existing designs
- **ODM** - Full custom design service
- **来样加工** - Sample processing
- **来图加工** - Design-based manufacturing

## Example Use Cases

### Find Gold-Certified Electronics Factories

```
{
  "queries": ["wireless earbuds manufacturer"],
  "maxSuppliers": 50
}
```

## Tips for Best Results

1. **Use "factory" or "manufacturer"** in keywords
2. **Target Guangdong, Zhejiang, Jiangsu** for most factories

**💰 Currency Note:** All prices include automatic USD conversion - e.g., `offer_price: "15.50 ($2.17)"` and each offer includes `price_usd` field.

## Common Keywords by Category

| Category | Keywords |
| --- | --- |
| Electronics | manufacturer, factory, oem, odm |
| Apparel | garment factory, clothing manufacturer |
| Bags | leather factory, bag manufacturer |
| Home Goods | factory direct, wholesale |

---

## Expand Your Sourcing

Diversify your sourcing across multiple B2B platforms:

| Platform | Purpose | Link |
| --- | --- | --- |
| Alibaba Suppliers | Verified international suppliers | [View Actor](https://apify.com/devcake/alibaba-supplier-scraper) |
| Alibaba Products | Product comparison & pricing | [View Actor](https://apify.com/devcake/alibaba-products-scraper) |
| Global Sources Supplier | Extract 300k+ verified suppliers | [View Actor](https://apify.com/devcake/globalsources-supplier-scraper) |
| Global Sources Products | Extract product listings on international Global Sources | [View Actor](https://apify.com/devcake/globalsources-products-scraper) |
| DHgate Products | Explore low-MOQ product listings and brand replicas | [View Actor](https://apify.com/devcake/dhgate-products-scraper) |

### Why Multi-Platform Sourcing?

- 📊 **Compare pricing** - Same products vary by platform
- 🛡️ **Reduce risk** - Don't rely on one source
- 🏭 **Find exclusives** - Some factories use specific platforms
- ⚡ **Better terms** - Compare MOQ, lead times, payment

---

## 💰 650% Profit Margins: Source 1688 → Sell TikTok Shop

| Source on 1688 | Sell on TikTok Shop |
| --- | --- |
| 💵 $3.99 factory price | 📱 $29.99 retail price |
| 🏭 Direct from manufacturer | 🎯 Viral product potential |
| 📊 Proven demand data | ⭐ Millions of buyers |

**[TikTok Shop Product Scraper](https://apify.com/devcake/tiktok-shop-data-scraper)** - Research trending products, analyze competitor pricing, extract reviews. Maximize your sourcing-to-selling profit pipeline.

> 💰 **Factory prices + TikTok demand = Maximum profit margins!**

---

🏭 **Ready to find verified manufacturers?** Start your first scrape now!