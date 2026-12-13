# IPCrazy — Global Residential & Static ISP Proxy Network

[![Website](https://img.shields.io/badge/Website-ipcrazy.com-2563eb?style=flat-square)](https://ipcrazy.com)
[![Docs](https://img.shields.io/badge/Docs-docs.ipcrazy.com-0f172a?style=flat-square)](https://docs.ipcrazy.com)
[![IP Tools](https://img.shields.io/badge/Free_IP_Tools-12_Diagnostics-059669?style=flat-square)](https://ipcrazy.com/tools)
[![Proxy Doctor CLI](https://img.shields.io/badge/CLI-proxy--doctor-7c3aed?style=flat-square)](https://github.com/ipcrazy-com/proxy-doctor)
[![Examples](https://img.shields.io/badge/Code_Examples-ipcrazy--proxy--examples-d97706?style=flat-square)](https://github.com/ipcrazy-com/ipcrazy-proxy-examples)

**[IPCrazy](https://ipcrazy.com)** (`ipcrazy.com`) provides predictable, developer-first global proxy infrastructure over two unified white-label gateways with native **HTTP(S)** and **SOCKS5** support, real-time city stock visibility, and prepaid **USD pay-as-you-go** billing.

## Proxy Product Tiers

| Tier | Gateway | Billing & Scope | Best For |
| --- | --- | --- | --- |
| **[Dynamic Residential (By GB)](https://ipcrazy.com/products/residential-proxies)** | `gate.ipcrazy.com:2000` | From `$1.69/GB` · 229+ geos · Rotating & sticky | Public web scraping, SERP monitoring, localized QA |
| **[Unlimited Residential](https://ipcrazy.com/products/unlimited-residential-proxies)** | `gate.ipcrazy.com:2000` | Dedicated Mbps clusters · Unmetered GB | High-volume AI pipelines & media-heavy crawls |
| **[Standard Static ISP](https://ipcrazy.com/products/static-isp-proxies)** | `static.ipcrazy.com:6616` | From `$2.25/7d` · Dedicated fixed IP · Unmetered | Storefront dashboards, API allowlists, daily regional QA |
| **[Native Static ISP](https://ipcrazy.com/products/static-native-proxies)** | `static.ipcrazy.com:6616` | From `$4.00` · 79 native residential ASN regions | Cross-border commerce, strict geo checks & streaming QA |
| **[Carrier Native ISP](https://ipcrazy.com/products/carrier-native-proxies)** | `static.ipcrazy.com:6616` | US Tier-1 carrier ASN · Dedicated static IP | High-trust US social/ad workspaces & sensitive workflows |

## 30-Second Quickstart (cURL)

```bash
# Dynamic residential exit (SOCKS5h forces remote DNS resolution)
curl --proxy "socks5h://gate.ipcrazy.com:2000" \
  --proxy-user "YOUR_DYNAMIC_USER:YOUR_DYNAMIC_PASS" \
  "https://ipcrazy.com/api/v1/ip"

# Dedicated Static ISP exit (HTTP or SOCKS5 on the same port)
curl --proxy "http://static.ipcrazy.com:6616" \
  --proxy-user "YOUR_STATIC_USER:YOUR_STATIC_PASS" \
  "https://ipcrazy.com/api/v1/ip"
```

Looking for Python (`requests`, `httpx`, `Scrapy`), Node.js (`undici`), or Playwright templates? Check out **[ipcrazy-proxy-examples](https://github.com/ipcrazy-com/ipcrazy-proxy-examples)** — or benchmark any HTTP(S)/SOCKS5 proxy list from your terminal with **[proxy-doctor](https://github.com/ipcrazy-com/proxy-doctor)**.

## 12 Free Online IP Diagnostic Tools

Audit any IP or proxy exit directly on **[ipcrazy.com/tools](https://ipcrazy.com/tools)** with zero sign-up required:

- [What Is My IP](https://ipcrazy.com/tools/what-is-my-ip-address) · [IP Lookup & ASN](https://ipcrazy.com/tools/ip-lookup) · [IP Blacklist Check](https://ipcrazy.com/tools/ip-blacklist-check) · [Proxy Checker](https://ipcrazy.com/tools/proxy-checker)
- [WebRTC Leak Test](https://ipcrazy.com/tools/webrtc-leak-test) · [DNS Leak Test](https://ipcrazy.com/tools/dns-leak-test) · [IP Leak Test](https://ipcrazy.com/tools/ipleak) · [IPv6 Dual-Stack Test](https://ipcrazy.com/tools/ipv6)

## Official Links

- **Website**: [https://ipcrazy.com](https://ipcrazy.com)
- **Live Pricing**: [https://ipcrazy.com/pricing](https://ipcrazy.com/pricing)
- **About IPCrazy**: [https://ipcrazy.com/about](https://ipcrazy.com/about)
- **Documentation (8 Languages)**: [https://docs.ipcrazy.com](https://docs.ipcrazy.com)
- **Technical Blog**: [https://ipcrazy.com/blog](https://ipcrazy.com/blog)
- **Engineering Support**: `hi@ipcrazy.com`
