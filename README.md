# Awesome-One-Click-Accelerated-Checkout

![Awesome One-Click Accelerated Checkout Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-One-Click-Accelerated-Checkout?style=flat-square&color=yellow&logo=github" alt="Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-One-Click-Accelerated-Checkout?style=flat-square&color=orange&logo=github" alt="Forks" />
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-One-Click-Accelerated-Checkout?style=flat-square&color=red&logo=github" alt="Issues" />
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-One-Click-Accelerated-Checkout?style=flat-square&color=blue&logo=github" alt="License" />
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome" />
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-One-Click-Accelerated-Checkout?style=flat-square&color=purple&logo=github" alt="Last Commit" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **accelerated checkout / one-click checkout market** is estimated at **$15–25 billion** globally (2024), driven by rising e-commerce volumes (~$6T+ GMV), mobile-first shopping, and conversion-rate optimization demands. The sector is **moderately concentrated** at the wallet-network layer (Stripe Link, Shop Pay, Bolt, PayPal, Apple/Google Pay dominate cross-merchant recognition), while the **integration/platform layer** remains fragmented with many open-source and SaaS options competing on processor flexibility, customization, and vertical focus.

---

## 🏪 SaaS/Hosted Platforms

| Product | Pricing (Specific) | Free Tier / Trial Limits | Company Size (Valuation/Revenue) | Best For |
|---------|-------------------|-------------------------|----------------------------------|----------|
| **[Apple Pay](https://www.apple.com/apple-pay/)** 🍎 | No extra fees — standard processor rates apply (e.g., Stripe 2.9% + 30¢) | Free to implement; no monthly fees; processor fees per transaction | Apple Inc. — **~$3T valuation**, $383B revenue (FY24) | Merchants wanting biometric-authenticated checkout on Apple devices |
| **[Google Pay](https://developers.google.com/pay/api)** 🤖 | No extra fees — standard processor rates apply | Free to implement; no monthly fees; processor fees per transaction | Alphabet — **~$2T valuation**, $307B revenue (FY24) | Android/Chrome shoppers wanting saved payment & address auto-fill |
| **[Shop Pay](https://shopify.com/shop-pay)** 🛍️ | Included in Shopify plans: Basic $39/mo, Shopify $105/mo, Advanced $399/mo + 2.9% + 30¢ online | 3-day free trial; then paid plan required; no standalone free tier | Shopify — **~$60B+ valuation**, $7B+ revenue (FY24) | Shopify merchants & platforms wanting cross-merchant wallet recognition |
| **[Stripe Link](https://stripe.com/payments/link)** 🔗 | No additional fees — included in Stripe pricing (2.9% + 30¢ per successful charge) | No monthly fees; pay-per-transaction only; no free transaction allowance | Stripe — **~$50B+ valuation**, $14B+ revenue (2024) | Stripe merchants wanting accelerated checkout without separate wallet integration |
| **[PayPal One Touch](https://www.paypal.com/)** 💙 | 2.9% + 30¢ (US domestic); 3.49% + 49¢ (international); no monthly fee | No monthly fees; pay-per-transaction; no free transaction tier | PayPal — **~$70B+ valuation**, $30B+ revenue (FY24) | PayPal-heavy customer bases wanting persistent login across merchants |
| **[Amazon Pay Checkout v2](https://pay.amazon.com/)** 📦 | 2.9% + 30¢ (US domestic); 3.9% + 30¢ (cross-border); no monthly fee | No monthly fees; pay-per-transaction; no free transaction tier | Amazon — **~$1.8T+ valuation**, $574B+ revenue (FY24) | Merchants with Amazon-heavy customer bases wanting wallet-based checkout |
| **[Checkout.com Flow Remember Me](https://www.checkout.com/)** 🌐 | Custom enterprise pricing; typical ~2.9% + 30¢ standard; volume discounts available | No free tier; custom enterprise contracts only; proof-of-concept trials case-by-case | Checkout.com — **~$40B valuation** (2022), $1B+ revenue | Merchants on Checkout.com wanting cross-merchant saved card recognition |
| **[Bolt](https://bolt.com/)** ⚡ | Custom pricing; typically 2.5–3.5% + 30¢ per transaction; enterprise contracts | No free tier; enterprise sales only; demo/trial on request | Bolt — **~$11B valuation** (2021), $100M+ revenue | Merchants with negotiated processing rates wanting one-click without switching processors |
| **[Klarna Express Checkout](https://docs.klarna.com/)** 💳 | Merchant fees 3.29% + 30¢ to 5.99% + 30¢ depending on region/volume; no monthly fee | No free tier for merchants; custom pricing per merchant agreement | Klarna — **~$6.7B valuation** (2024), $2B+ revenue | WooCommerce merchants wanting BNPL express checkout from product/cart pages |

> **Sorting**: Table sorted by **Company Size (Valuation/Revenue) — Descending** 📈

---

## 🔓 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description |
|---------|--------|-------------|
| **[Ghost](https://github.com/tryghost/ghost)** | [![GitHub_Stars](https://img.shields.io/github/stars/tryghost/ghost?style=social&color=white)](https://github.com/tryghost/ghost/stargazers) | Modern headless Node.js publishing platform with built-in memberships, subscriptions, and Stripe/Apple Pay/Google Pay checkout. **56,051★** |
| **[Medusa](https://github.com/medusajs/medusa)** | [![GitHub_Stars](https://img.shields.io/github/stars/medusajs/medusa?style=social&color=white)](https://github.com/medusajs/medusa/stargazers) | Open-source headless commerce platform with Express Checkout via `@gorgo/medusa-payment-stripe` (Apple Pay, Google Pay, Link). **37,749★** |
| **[Saleor](https://github.com/saleor/saleor)** | [![GitHub_Stars](https://img.shields.io/github/stars/saleor/saleor?style=social&color=white)](https://github.com/saleor/saleor/stargazers) | Headless GraphQL commerce platform (Python/Django) with Stripe, Apple Pay, Google Pay support via plugins. **23,672★** |
| **[Spree Commerce 5](https://github.com/spree/spree)** | [![GitHub_Stars](https://img.shields.io/github/stars/spree/spree?style=social&color=white)](https://github.com/spree/spree/stargazers) | Fully open-source Rails eCommerce platform with **native Quick Checkout** — Apple Pay, Google Pay, Link via official Stripe Elements. **15,900★** |
| **[Vercel Commerce](https://github.com/vercel/commerce)** | [![GitHub_Stars](https://img.shields.io/github/stars/vercel/commerce?style=social&color=white)](https://github.com/vercel/commerce/stargazers) | **Archived/Reference** — Next.js commerce starter with Shopify, BigCommerce, Saleor, Medusa adapters. **14,301★** |
| **[WooCommerce](https://github.com/woocommerce/woocommerce)** | [![GitHub_Stars](https://img.shields.io/github/stars/woocommerce/woocommerce?style=social&color=white)](https://github.com/woocommerce/woocommerce/stargazers) | WordPress eCommerce plugin (PHP) — powers 28%+ of online stores; extensive gateway ecosystem including Stripe, PayPal, Apple Pay, Google Pay. **10,640★** |
| **[PrestaShop](https://github.com/PrestaShop/PrestaShop)** | [![GitHub_Stars](https://img.shields.io/github/stars/PrestaShop/PrestaShop?style=social&color=white)](https://github.com/PrestaShop/PrestaShop/stargazers) | Open-source PHP eCommerce platform (300k+ stores); native modules for Stripe, PayPal, Apple Pay, Google Pay, Amazon Pay. **9,282★** |
| **[Sylius](https://github.com/Sylius/Sylius)** | [![GitHub_Stars](https://img.shields.io/github/stars/Sylius/Sylius?style=social&color=white)](https://github.com/Sylius/Sylius/stargazers) | Headless PHP/Symfony eCommerce platform with Stripe, PayPal, Apple Pay/Google Pay via plugins. **8,583★** |
| **[Django Oscar](https://github.com/django-oscar/django-oscar)** | [![GitHub_Stars](https://img.shields.io/github/stars/django-oscar/django-oscar?style=social&color=white)](https://github.com/django-oscar/django-oscar/stargazers) | Domain-driven Django eCommerce framework; flexible checkout with Stripe, PayPal, Apple Pay/Google Pay integrations. **6,638★** |
| **[Kirki eCommerce](https://github.com/aristath/kirki)** | [![GitHub_Stars](https://img.shields.io/github/stars/aristath/kirki?style=social&color=white)](https://github.com/aristath/kirki/stargazers) | Free WordPress eCommerce plugin with **no transaction fees** — PayPal, Stripe, Mollie, Square, Razorpay, Klarna, Paddle gateways free. **1,270★** |

> **Sorting**: By **GitHub_Stars — Descending** ⭐ (badges link to each repo's stargazers page)

### 💡 Frameworks for Building Custom Systems

| Use Case | Recommended Project |
|----------|-------------------|
| Open-source eCommerce platform with **native wallet express checkout** (Apple Pay, Google Pay, Link) + full checkout flow control | **Spree Commerce 5** |
| Headless commerce with **wallet buttons via maintained plugin** (Apple Pay, Google Pay, Link) | **Medusa + @gorgo/medusa-payment-stripe** |
| Modern headless GraphQL commerce with **strong TypeScript/DX** | **Saleor** |
| WordPress stores wanting **free gateways, no per-transaction fees** | **Kirki eCommerce** |
| Django/Python teams needing **domain-driven checkout flexibility** | **Django Oscar** |
| Symfony/PHP teams wanting **headless, API-first commerce** | **Sylius** |

> **⚠️ Critical Gap**: No open-source project provides a **cross-merchant wallet network**. Stripe Link's 300M+ consumers, Bolt's 100M+ shoppers, and Shop Pay's cross-site recognition are **proprietary identity graphs**. Open-source gives you the **integration layer** to accept these wallets — not the network itself.

---

## 🤝 How to Contribute

1. **Fork** the repo
2. **Add/edit entries** in `README.md` (follow existing table format)
3. **Include**: name, link, 1–2 sentence description, pricing, free tier, company size, category (SaaS/OSS)
4. **Submit PR** with a short explanation

⭐ **Star the repo** if you find it useful!

---

## 📜 Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Wallet networks vs. checkout platforms are distinct**: Stripe Link, Shop Pay, Bolt, and Checkout.com Flow Remember Me are **proprietary wallet networks** — they recognize shoppers across merchants and store credentials. Spree, Medusa, Saleor, Ghost, WooCommerce, PrestaShop, Sylius, Django Oscar, and Kirki are **open-source checkout platforms** — they integrate with these wallets but do **not** provide cross-merchant recognition. You cannot self-host a wallet network.
- **Processor lock-in varies significantly**:
  - **Shop Pay** requires Shopify Payments eligibility — payment volume moves to Shopify's rails
  - **Stripe Link** processes through Stripe
  - **Bolt** is **payment-agnostic** — recognizes shoppers and hands payment to your existing processor, preserving negotiated rates and routing
  - Evaluate processor flexibility against wallet network reach
- **Express checkout is not always one-click**: Klarna's **two-step flow** returns shipping details and sends the customer to WooCommerce checkout — it is not a single-click purchase. **One-step** skips checkout entirely but requires webhook configuration and Cart/Mini Cart blocks.
- **Apple Pay and Google Pay require HTTPS for local testing**: Stripe verifies the payment method domain from the internet — testing Apple Pay/Google Pay locally needs a public HTTPS URL (Cloudflare Tunnel or similar).
- **Vercel Next.js Commerce is archived**: Do not start new builds from it — Vercel Shop (Shopify storefront on Next.js) is the maintained successor. Read the archived repo for App Router commerce patterns, then start from a maintained template.

---

## 💖 Support

If this curated list helped you evaluate accelerated checkout options, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team or network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

> **Thank you!** Your support keeps this list updated and useful for ecommerce developers, platform engineers, and merchants worldwide. 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-One-Click-Accelerated-Checkout&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-One-Click-Accelerated-Checkout&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-One-Click-Accelerated-Checkout&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-One-Click-Accelerated-Checkout&type=date&legend=top-left)

---

**Made for ecommerce developers, platform engineers, and merchants evaluating accelerated checkout and wallet integration infrastructure.** 🚀

*Let's be honest about the gap between open-source checkout platforms and proprietary wallet networks.*
