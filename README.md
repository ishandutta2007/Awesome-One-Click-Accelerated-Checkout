# Awesome-One-Click-Accelerated-Checkout

# Top One-Click Accelerated Checkout Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Wallet Networks, Express Checkout & Self-Hosted Accelerated Checkout*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **One-Click Accelerated Checkout**. These tools let returning shoppers complete purchases without re-entering payment and shipping details—recognizing them through a wallet network, stored credentials, or device biometrics—turning checkout from a multi-step form into a single confirmation.

**Examples** include Stripe Link, Shop Pay, Bolt, Apple Pay, Google Pay, PayPal One Touch, Amazon Pay, Klarna Express Checkout, Checkout.com Flow Remember Me, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the platform-integration layer**, though the tools solve different problems. **Spree Commerce 5** ships **native Quick Checkout with Apple Pay, Google Pay, and Link** through its official Stripe integration—no paid plugins required . **Medusa** supports express checkout through payment provider plugins like `@gorgo/medusa-payment-stripe`, which adds Apple Pay, Google Pay, and Link buttons . **Kirki eCommerce** includes PayPal, Stripe, and offline gateways free in its open-source WordPress plugin . The gap versus SaaS is **the wallet network itself**—Stripe Link's 300M+ consumers , Bolt's 100M+ shopper network , and Shop Pay's cross-merchant recognition are proprietary identity graphs that no open-source project replicates.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Link](https://stripe.com/payments/link)**  
  **Accelerated checkout network with 300M+ consumers**—automatically fills saved payment and shipping details when a customer enters their email . **Performance**: businesses with large repeat-customer bases saw an **average 14% conversion lift** on returning users; checkout is **up to 3x faster** than without Link . **OpenAI case study**: ChatGPT Plus users pay **40% faster** with Link . **Integration**: included in Stripe Checkout and Payment Links with no code; available in Payment Element, Express Checkout Element, and Card Element for custom UIs . **No additional fees**—Link is included in Stripe's payment products . **Best for**: Stripe merchants wanting accelerated checkout without a separate wallet integration.

- **[Shop Pay](https://shopify.com/shop-pay)**  
  Shopify's **native accelerated checkout**—securely stores buyer payment and shipping information for faster purchases . **UCP Payment Handler Specification** (2026): `dev.shopify.shop_pay` enables merchants to offer Shop Pay through UCP-compatible platforms . **Two token paths**: **One-time Payment Request** (single-use token per checkout) and **Identity-Linked Payment Tokens** (durable link to buyer's Shop identity, reusable across checkouts) . **Critical requirement**: Shop Pay on other platforms requires the business to be **eligible for Shopify Payments**, which processes the payments . **Best for**: Shopify merchants and platforms wanting cross-merchant wallet recognition with delegated payment tokens.

- **[Bolt](https://bolt.com/)**  
  **Payment-agnostic one-click checkout**—recognizes returning shoppers and completes purchase in one click, while payment runs on **whichever processor the merchant already uses** . **Shopper network**: **100M+ shoppers** (80M+ U.S. users); account holders convert **50% better** than guest shoppers . **How it works**: recognition by email plus one-time code; store keeps shopper's name, email, and other information as its own customer . **Processor support**: Bolt Payments or existing processor (Stripe supported; PayPal as alternative payment method) . **Platforms**: Shopify (hosted checkout), Salesforce Commerce Cloud, Adobe Commerce, BigCommerce, WooCommerce, custom stacks . **Best for**: merchants with negotiated processing rates who want one-click checkout without switching processors.

- **[Apple Pay](https://www.apple.com/apple-pay/)**  
  **Device-led one-click checkout**—customers select Apple Pay, choose an eligible card from Apple Wallet, and authenticate with **Face ID, Touch ID, or device passcode** . **Tokenization**: unique device-specific payment credential replaces actual card number; payment data cryptographically protected . **Cross-merchant**: eligible card provisioned in wallet works across supported merchants without saving card details separately on every website . **Pine Labs (India)**: extended Apple Pay to **domestic card transactions** on September 30, 2026—previously only international cards . **Best for**: merchants wanting biometric-authenticated checkout on Apple devices.

- **[Google Pay](https://developers.google.com/pay/api)**  
  **Minimal-click checkout**—set Google Pay as default payment method when `isReadytoPay` returns true; payment and shipping information automatically default to the customer's saved method . **Single-click**: set `CheckoutOption` to `COMPLETE_IMMEDIATE_PURCHASE` so users see a Pay button instead of Continue . **Recommended placements**: product page, checkout page, top of payment options list, above manual entry fields . **Shipping collection**: customers confirm shipping address within Google Pay screen—no manual entry . **Best for**: Android/Chrome shoppers wanting saved payment and address auto-fill.

- **[PayPal One Touch](https://www.paypal.com/)**  
  **Stay logged into PayPal for up to 6 months**—after logging in once, customers check out on return visits without re-entering password or payment details . **Express Checkout**: opens PayPal modal on desktop; full-page mode on tablets/smartphones . **Supported in Recurly**: Express Checkout and One Touch available for all customers using latest Recurly.js . **Best for**: PayPal-heavy customer bases wanting persistent login across merchants.

- **[Amazon Pay Checkout v2](https://pay.amazon.com/)**  
  **Consolidated address, payment, and consent confirmation screen**—address and payment information securely populated from Amazon account . **Decline recovery**: choose alternative payment instrument within wallet, update existing card, or add new card without leaving checkout . **Strong Customer Authentication**: bank verification and additional authentication when required . **Browser compatibility**: full compatibility with enhanced privacy-focused features . **Best for**: merchants with Amazon-heavy customer bases wanting wallet-based checkout.

- **[Klarna Express Checkout](https://docs.klarna.com/)**  
  **One-step or two-step flow** for WooCommerce . **One-step** (recommended): customer skips WooCommerce checkout entirely—uses Cart block and Mini Cart block; Klarna calls your store via webhook to confirm payment . **Two-step**: Klarna authorizes cart amount, returns shipping details, sends customer to WooCommerce checkout—requires classic shortcode checkout, not Checkout block . **Best for**: WooCommerce merchants wanting BNPL express checkout from product or cart pages.

- **[Checkout.com Flow Remember Me](https://www.checkout.com/)**  
  **One-click solution for global digital payments**—shoppers save card details once and have them immediately available across Checkout.com's global network of merchants . **Results**: **up to 70% reduction in checkout time**, **7% uplift in acceptance rates**, **22% fewer authentication challenges**, **30% less timeouts** . **Availability**: **194 countries** . **Flow integration**: customisable, ready-to-deploy payment components through single integration; 35+ payment methods enabled through configuration . **Best for**: merchants on Checkout.com wanting cross-merchant saved card recognition.

## Open-Source GitHub Projects

- **[Spree Commerce 5](https://github.com/spree/spree)**  
  **Fully open-source eCommerce platform** (MIT for storefront) with **native Quick Checkout**—**Apple Pay, Google Pay, and Link** out of the box through official Stripe Elements SDK integration . **One-page checkout**: guest and authenticated users, multi-shipment, coupon codes, gift cards, store credit . **Payments**: Stripe, PayPal, and Adyen via Payment Sessions—card data never touches your server . **Developer customization**: modular architecture—extend or override any checkout step without hacking core files or depending on third-party plugins . **Best for**: developers wanting an open-source eCommerce platform with native wallet express checkout and full checkout flow control.

- **[Medusa + @gorgo/medusa-payment-stripe](https://github.com/medusajs/medusa)**  
  **Open-source headless commerce platform** with **Express Checkout via Stripe plugin**—Apple Pay, Google Pay, and Link buttons for the storefront . **How it works**: buyer pays without filling checkout form; address comes from their wallet; shipping cost updates for it . **Features**: one-step & two-step payments (autocapture or authorization/hold), refunds/cancellations, webhook notifications with signature verification, detailed logging, full test coverage . **Requirements**: Medusa v2.17.2+, Node.js v22.23.4+ . **Best for**: headless commerce developers wanting wallet express checkout through a maintained Stripe plugin.

- **[Kirki eCommerce](https://wordpress.org/plugins/kirki-ecommerce/)**  
  **Free, open-source WordPress eCommerce plugin** with **no transaction fees**—all payment gateways included free . **Express checkout**: PayPal and offline methods ready out of the box; Stripe, Mollie, Square, Razorpay, Klarna, Paddle, and more install from built-in gateway catalog as free companion plugins . **Checkout**: guest checkout, custom fields, validation rules, totals/discounts/tax/shipping recalculated automatically . **Best for**: WordPress store owners wanting free eCommerce with express payment options and no per-transaction plugin fees.

### Additional Strong Open-Source Options

- **Vercel Next.js Commerce** — **Archived/deprecated** by Vercel; 14k+ stars, 5.4k+ forks. Reference implementation for App Router commerce patterns with Shopify, BigCommerce, Saleor, Medusa adapters . **Best for**: reading as a pattern reference—not for new builds; Vercel Shop (Shopify storefront on Next.js) is the successor .
- **Vercel Shop** — Shopify storefront on Next.js (MIT)—successor to Vercel Next.js Commerce . **Best for**: Shopify-backed Next.js storefronts wanting a maintained starting point.

**Frameworks for building custom systems**: For an **open-source eCommerce platform with native wallet express checkout**, **Spree Commerce 5** ships Apple Pay, Google Pay, and Link through official Stripe integration with full checkout flow control . For **headless commerce with wallet buttons via a maintained plugin**, **Medusa + @gorgo/medusa-payment-stripe** provides Express Checkout with Apple Pay, Google Pay, and Link . For **WordPress stores wanting free gateways**, **Kirki eCommerce** includes PayPal, Stripe, and offline methods without transaction fees . **No open-source project provides a cross-merchant wallet network**—Stripe Link's 300M+ consumers, Bolt's 100M+ shoppers, and Shop Pay's cross-site recognition are proprietary identity graphs. Open-source gives you the **integration layer** to accept these wallets, not the network itself.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Wallet networks vs. checkout platforms are distinct**: Stripe Link, Shop Pay, Bolt, and Checkout.com Flow Remember Me are **proprietary wallet networks**—they recognize shoppers across merchants and store credentials . Spree, Medusa, and Kirki are **open-source checkout platforms**—they integrate with these wallets but do not provide cross-merchant recognition . You cannot self-host a wallet network.
- **Processor lock-in varies significantly**: **Shop Pay** requires Shopify Payments eligibility—payment volume moves to Shopify's rails . **Stripe Link** processes through Stripe. **Bolt** is **payment-agnostic**—it recognizes shoppers and hands payment to your existing processor, preserving negotiated rates and routing . Evaluate processor flexibility against wallet network reach.
- **Express checkout is not always one-click**: Klarna's **two-step flow** returns shipping details and sends the customer to WooCommerce checkout—it is not a single-click purchase . **One-step** skips checkout entirely but requires webhook configuration and Cart/Mini Cart blocks .
- **Apple Pay and Google Pay require HTTPS for local testing**: Stripe verifies the payment method domain from the internet—testing Apple Pay/Google Pay locally needs a public HTTPS URL (Cloudflare Tunnel or similar) .
- **Vercel Next.js Commerce is archived**: Do not start new builds from it—Vercel Shop is the maintained successor . Read the archived repo for App Router commerce patterns, then start from a maintained template .

---

**Made for ecommerce developers, platform engineers, and merchants evaluating accelerated checkout and wallet integration infrastructure.**  
Let's be honest about the gap between open-source checkout platforms and proprietary wallet networks.
