# ScraperAPI Custom Headers: How to Use `keep_headers=true`, Avoid Common Mistakes, and Stop Getting Blocked — Plus Full Plan Comparison, Pricing Guide, and When Custom Headers Actually Help (or Hurt)

So you set up your scraper, it's running beautifully in local testing, and then it gets to production and half your requests come back with 403s or empty HTML. You start Googling, and eventually you land on "custom headers." That's how most people end up here.

The concept sounds simple enough — send headers with your scraping requests, websites think you're a real browser, problem solved. But as with most things in web scraping, the reality is a little more layered than that.

This guide is specifically about **ScraperAPI custom headers**: how they work, when you should use them, when you absolutely shouldn't, and all the code examples you need across Python, Node.js, PHP, Ruby, Java, and cURL. We'll also dig into the full pricing breakdown (with credit multipliers explained honestly) so you know which plan makes sense for your use case.

---

## **Why HTTP Headers Matter for Web Scraping**

Think of HTTP headers as the handshake between your scraper and the target website. Every real browser sends a bundle of information with each request — what browser it is, what language it prefers, where the request came from, what cookies it's carrying. Websites read all of that.

A scraper that sends requests with no headers or suspicious headers looks like a bot. Because it is. But a scraper that sends a realistic, well-formed set of headers can look a lot like a regular person browsing the web.

The most commonly used headers for bypassing scraping blocks are:

- **User-Agent** — The single most important header. Identifies your "browser" to the server. An outdated or missing User-Agent is a dead giveaway.
- **Referer** — Tells the site where you came from. Setting it to something like `https://www.google.com/` simulates organic search traffic.
- **Accept-Language** — Signals which languages you understand. Bots often skip this; real browsers always send it.
- **Accept** — Describes what content types you'll accept. Real browsers send something like `text/html,application/xhtml+xml,...`.
- **Cookie** — Session cookies can unlock authenticated content and help maintain session state across requests.

None of this is magic, though. A sophisticated anti-bot system (Cloudflare, DataDome, PerimeterX) does a lot more than just look at your headers — it checks browser fingerprints, canvas fingerprints, timing patterns, mouse movement, and more. Headers alone won't save you from those. But they're still the foundation.

---

## **What ScraperAPI Custom Headers Actually Does (And the Big Warning)**

[ScraperAPI](https://www.scraperapi.com/?fp_ref=coupons) handles proxy rotation, JavaScript rendering, CAPTCHA solving, and header management for you. That last part is important: **ScraperAPI has its own internal header management system** built from statistical analysis and machine learning across billions of requests.

Which means before you reach for `keep_headers=true`, you need to understand this notice from the official documentation:

> **"Only use this feature if you need to send custom headers to retrieve specific results from the target website. Within the API, we have a sophisticated header management system designed to increase success rates and performance on difficult sites. When you send your own custom headers you override our header system, which oftentimes lowers your success rates."**

This is genuinely important. ScraperAPI's system knows what headers have historically worked best against specific anti-bot systems. When you override it with your own headers, you might actually make things *worse* unless you have a very specific reason.

When does custom headers make sense then? A few real-world scenarios:

- The target site uses **session-specific cookies** that you've already captured, and you need to pass them along
- You're hitting an **API endpoint** (not a full webpage) that requires a specific `Authorization` header or `Content-Type`
- The target expects a specific **custom header** (`X-API-Key`, `X-Auth-Token`, etc.)
- You need to pass a **custom Referer** to simulate traffic from a specific source that unlocks different content

One more hard limitation: **custom headers do not work when `ultra_premium=true` is enabled.** Even if you add `keep_headers=true` to an ultra-premium request, all your custom headers will be silently discarded.

---

## **How to Send Custom Headers with ScraperAPI: `keep_headers=true`**

The mechanism is straightforward. You add `keep_headers=true` to your ScraperAPI request parameters, then include your custom headers in the actual HTTP request. ScraperAPI will forward those headers to the target website.

Good news: `keep_headers=true` costs **zero extra credits**. It's a free parameter.

Here's how it looks across languages:

### **cURL (API Mode)**

bash
curl --request GET \
  --header "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36" \
  --header "Referer: https://www.google.com/" \
  --header "Accept-Language: en-US,en;q=0.9" \
  --url 'http://api.scraperapi.com/?api_key=YOUR_API_KEY&keep_headers=true&url=https://example.com'


### **Python (API Mode)**

python
import requests

target_url = 'https://example.com'
api_key = 'YOUR_API_KEY'

headers = {
    'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
    'Referer': 'https://www.google.com/',
    'Accept-Language': 'en-US,en;q=0.9',
    'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8',
}

request_url = (
    f'http://api.scraperapi.com?'
    f'api_key={api_key}'
    f'&url={target_url}'
    f'&keep_headers=true'
)

response = requests.get(request_url, headers=headers)
print(response.text)


### **Python (Proxy Mode)**

Proxy mode lets you use ScraperAPI as a drop-in replacement in code that already uses a proxy configuration:

python
import requests

target_url = 'https://example.com'
api_key = 'YOUR_API_KEY'

headers = {
    'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
    'Referer': 'https://www.google.com/',
}

proxies = {
    'http': f'http://scraperapi.keep_headers=true:{api_key}@proxy-server.scraperapi.com:8001'
}

response = requests.get(
    target_url,
    headers=headers,
    proxies=proxies,
    verify=False
)

print(response.text)


### **Node.js (API Mode)**

javascript
import fetch from 'node-fetch';

const targetUrl = 'https://example.com';
const apiKey = 'YOUR_API_KEY';

const requestUrl =
  `http://api.scraperapi.com?` +
  `api_key=${apiKey}` +
  `&url=${encodeURIComponent(targetUrl)}` +
  `&keep_headers=true`;

const headers = {
  'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
  'Referer': 'https://www.google.com/',
  'Accept-Language': 'en-US,en;q=0.9'
};

const response = await fetch(requestUrl, { method: 'GET', headers });
console.log(await response.text());


### **Node.js (Proxy Mode with Axios)**

javascript
import axios from 'axios';

axios.get('https://example.com', {
  headers: {
    'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
    'Referer': 'https://www.google.com/',
  },
  proxy: {
    host: 'proxy-server.scraperapi.com',
    port: 8001,
    auth: {
      username: 'scraperapi.keep_headers=true',
      password: 'YOUR_API_KEY'
    },
    protocol: 'http'
  }
}).then(response => {
  console.log(response.data);
});


### **PHP (API Mode)**

php
<?php
$url = "http://api.scraperapi.com?api_key=YOUR_API_KEY&url=https://example.com&keep_headers=true";
$headers = [
    "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
    "Referer: https://www.google.com/",
    "Accept-Language: en-US,en;q=0.9"
];
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, $url);
curl_setopt($ch, CURLOPT_HTTPHEADER, $headers);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$response = curl_exec($ch);
curl_close($ch);
echo $response;
?>


### **Ruby**

ruby
require 'net/http'

params = {
  api_key: 'YOUR_API_KEY',
  url: 'https://example.com/',
  keep_headers: 'true'
}

uri = URI('https://api.scraperapi.com/')
uri.query = URI.encode_www_form(params)

req = Net::HTTP::Get.new(uri)
req['User-Agent'] = 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
req['Referer'] = 'https://www.google.com/'
req['Accept-Language'] = 'en-US,en;q=0.9'

website_content = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(req).body
end

puts website_content


---

## **Custom Headers vs. ScraperAPI's Built-in Parameters: What to Use When**

Here's a practical cheat sheet for choosing the right approach. ScraperAPI has several built-in parameters that handle common header needs more reliably than custom headers:

| Goal | Use Custom Header? | Better Alternative |
| --- | --- | --- |
| Get mobile-formatted pages | Not recommended | `device_type=mobile` (sets Mobile UA automatically) |
| Target a specific country's content | Not needed | `country_code=us` (no extra credit cost) |
| Pass session cookies you've captured | ✅ Yes | Use `keep_headers=true` + `Cookie` header |
| Simulate a specific Referer source | ✅ Yes | Use `keep_headers=true` + `Referer` header |
| Pass an `Authorization` token | ✅ Yes | Use `keep_headers=true` + `Authorization` header |
| Increase success on hard-to-scrape sites | ❌ Avoid | Use `premium=true` or `ultra_premium=true` instead |
| Handle Cloudflare-protected sites | ❌ Avoid | ScraperAPI auto-detects and handles (+10 credits) |
| Simulate desktop browser | Not needed | ScraperAPI manages headers automatically by default |

The pattern is clear: reach for built-in parameters first. Use `keep_headers=true` only when you have a specific, concrete reason — usually session continuity or API authentication.

---

## **Passing Cookies with Custom Headers**

Cookie-based session management is one of the most legitimate use cases for custom headers in ScraperAPI. If you've captured a session cookie from a login flow (handled externally), you can pass it along with your scraping requests:

python
import requests

api_key = 'YOUR_API_KEY'
target_url = 'https://example.com/dashboard'

headers = {
    'Cookie': 'session_id=abc123xyz; user_token=def456uvw',
    'Referer': 'https://example.com/login',
}

request_url = (
    f'http://api.scraperapi.com?'
    f'api_key={api_key}'
    f'&url={target_url}'
    f'&keep_headers=true'
)

response = requests.get(request_url, headers=headers)
print(response.text)


A few caveats: ScraperAPI's Terms of Service prohibit scraping data behind login walls. If you're using cookies purely to maintain a non-authenticated session (e.g., a site that gates content behind a regional preference cookie, not a user account), that's a different story. When in doubt, check the terms.

---

## **Debugging Custom Header Requests**

If things aren't working as expected, the `sa-credit-cost` response header is your first debugging stop — it tells you exactly how many credits that request consumed, which confirms whether your parameters were picked up correctly.

You can also use ScraperAPI's built-in API Playground (available in your dashboard) to test requests before running them at scale, and the Domain Cost Estimator tool lets you check the credit cost for any URL before committing.

For checking request costs programmatically:

bash
curl 'https://api.scraperapi.com/account/urlcost?api_key=YOUR_API_KEY&url=https://example.com&keep_headers=true'


This endpoint supports all ScraperAPI parameters, so you can get an accurate cost estimate for any combination of settings before running a batch job.

---

## **ScraperAPI Plan Comparison: Full Breakdown**

Before picking a plan, here's the complete picture — all tiers, credit counts, concurrency limits, and key features. Note that `keep_headers=true` is free across all plans.

| Plan | Monthly Price | Annual (per mo) | API Credits | Concurrent Threads | Geotargeting | Pay-As-You-Go | Purchase |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Free** | $0 | — | 1,000 | 5 | None | ❌ | [Start Free](https://www.scraperapi.com/?fp_ref=coupons) |
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU only | ❌ | [Get Hobby Plan](https://www.scraperapi.com/signup?fp_ref=coupons) |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU only | ❌ | [Get Startup Plan](https://www.scraperapi.com/signup?fp_ref=coupons) |
| **Business** | $299/mo | $269.10/mo | 3,000,000 | 100 | Global (50+ countries) | ❌ | [Get Business Plan](https://www.scraperapi.com/signup?fp_ref=coupons) |
| **Scaling** ⭐ | $475/mo | $427.50/mo | 5,000,000 | 200 | Global | ✅ | [Get Scaling Plan](https://www.scraperapi.com/signup?fp_ref=coupons) |
| **Professional** | $975/mo | $877.50/mo | 10,500,000 | 300 | Global | ✅ | [Get Professional Plan](https://www.scraperapi.com/signup?fp_ref=coupons) |
| **Advanced** | $1,975/mo | $1,777.50/mo | 21,500,000 | 500 | Global | ✅ | [Get Advanced Plan](https://www.scraperapi.com/signup?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22M+ | 500+ | Global + dedicated | ✅ | [Contact Sales](https://www.scraperapi.com/?fp_ref=coupons) |

**What's included on all paid plans:** JS rendering, premium proxies, automatic retries, CAPTCHA handling, unlimited bandwidth, 99.9% uptime SLA, 7-day no-questions-asked refund policy.

**Annual plans save 10%** across the board — worth doing if you know you'll be running scraping workflows for the year.

---

## **Understanding Credit Costs Before You Pick a Plan**

This is the part that trips people up. The credit numbers above aren't 1-to-1 with web pages — they depend heavily on what you're scraping and what parameters you enable.

**Domain multipliers (automatic, no choice):**

| Target Type | Credits per Request |
| --- | --- |
| Standard websites (blogs, news, etc.) | 1 |
| Amazon (e-commerce) | 5 |
| Google / Bing (SERP) | 25 |
| LinkedIn (social media) | 30 |

**Parameter add-ons (optional, you choose):**

| Parameter | Extra Credits |
| --- | --- |
| `render=true` (JavaScript rendering) | +10 |
| `premium=true` (premium proxies) | +10 |
| `screenshot=true` | +10 |
| `ultra_premium=true` | +30 |
| `premium=true` + `render=true` combined | +25 (not +20) |
| `ultra_premium=true` + `render=true` combined | +75 (not +40) |
| `keep_headers=true` | **Free** |

That last column is what catches people off guard: combining `premium` and `render` costs *more* than the sum of their individual add-ons, and `ultra_premium` + `render` is nearly double what you'd expect. Run your math before committing to a plan.

**Bot-protection bypasses (automatic when detected):**

Cloudflare, Cloudflare Turnstile, DataDome, and PerimeterX/Human bypasses each add +10 credits automatically when ScraperAPI detects those protections on the target site. You don't opt in — if the site uses them, you're charged.

---

## **Practical Scenario: What Does Each Plan Actually Get You for Custom Header Projects?**

Let's say you're building a price monitoring tool and using `keep_headers=true` to pass session cookies (no extra credit cost) on standard product pages:

- **Hobby ($49/mo):** 100,000 standard page requests per month. For pure HTML scraping with custom headers, that's solid for a small project.
- **Startup ($149/mo):** 1,000,000 requests — this covers most production scraping workflows comfortably.
- **Business ($299/mo):** 3,000,000 requests + global geotargeting. Once you need regions outside US/EU, this is your minimum.
- **Scaling ($475/mo):** 5,000,000 requests + Pay-As-You-Go. The PAYG safety net means you never get cut off mid-campaign.

If your project involves Amazon products with custom headers and JS rendering, the math shifts: 5 credits (Amazon) + 10 credits (render) = 15 credits per request. Your Startup plan's 1M credits becomes ~66,667 actual Amazon page renders. Plan accordingly.

👉 [Start with 5,000 free credits — no credit card required](https://www.scraperapi.com/?fp_ref=coupons)

---

## **What Real Users Say About ScraperAPI**

Across Capterra, G2, and Trustpilot, ScraperAPI pulls solid ratings: 4.6/5 on Capterra (62 reviews), 4.4/5 on G2, and 4.5/5 on Trustpilot. The Capterra "Ease of Use" score is 4.9/5, which tracks — the API really is unusually clean to integrate.

Where users consistently praise it:

- Quick to set up, minimal boilerplate
- Documentation is thorough and accurate
- Support team is responsive and actually helpful
- Works reliably for Amazon, Google, Zillow, and Walmart at scale

Where frustrations show up:

- Credit multipliers aren't always immediately obvious — people underestimate how fast credits burn on premium domains
- Success rates drop on harder targets (Instagram and Twitter/X are essentially non-starters)
- Credits don't roll over month to month, so underusing a plan is money left on the table
- Global geotargeting requires jumping to the $299 Business plan, which feels steep

The credit multiplier issue specifically ties back to custom headers — some users turn on `keep_headers=true` hoping it'll increase success rates on difficult sites, not realizing they're overriding the platform's internal header system. Then they see lower success rates and assume it's a ScraperAPI problem when it was their own configuration.

---

## **When to Trust ScraperAPI's Headers, When to Override**

Here's the honest summary:

**Let ScraperAPI manage headers when:** You're scraping standard websites, Amazon, Google, or any other domain where the built-in header system has been optimized over billions of requests. Adding `keep_headers=true` with generic browser headers will usually perform *worse* than the default.

**Use `keep_headers=true` when:** You have session cookies to maintain, you're calling an API endpoint that needs specific authentication headers, or you're targeting content that serves differently based on a specific Referer. These are concrete, measurable needs — not general attempts to "look more human."

The feature exists for specific use cases. When it's the right tool, it's genuinely useful and has zero cost attached to it. When it's not the right tool, it actively works against you.

---

## **Getting Started**

ScraperAPI's 7-day trial gives you 5,000 free API credits with no credit card required. That's enough to run meaningful tests across your actual target URLs, try out `keep_headers=true` on a few real requests, and get a realistic picture of credit consumption before committing to a paid plan.

If you're building something that involves session cookies, API authentication, or specific referrer requirements, that's exactly the scenario where custom headers earn their place in your stack.

👉 [Try ScraperAPI free — 5,000 credits, no credit card needed](https://www.scraperapi.com/?fp_ref=coupons)
