[Flippa Invest Scraper](https://apify.com/getdataforme/Flippa-invest-Scraper?fpr=data)

---

# 📈 Flippa Invest Scraper

Scrape listings from Flippa’s **Invest** marketplace with rich details like title, traffic, revenue, monetization, and more. This actor helps investors, analysts, or data enthusiasts gather up-to-date Flippa business investment listings programmatically.

---

## 🧩 Input Schema

This actor accepts a simple JSON input configuration:

```
{
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL"
    ]
  },
  "urls": [
    "https://flippa.com/invest"
  ]
}
```

### 🔹 Fields Description:

- **proxyConfiguration**: *(required)*
Ensures the scraper uses Apify’s proxy services for reliable access. The `RESIDENTIAL` group is recommended to avoid rate-limiting.
- **urls**: *(required)*
Currently supports: `https://flippa.com/invest`
You can provide one or more URLs targeting the Flippa Invest section.

---

## 📤 Output Example

This actor returns a JSON array of objects, each representing an active listing on Flippa Invest:

```
[
  {
    "ID": "11918709",
    "Listing URL": "https://flippa.com/11918709",
    "Title": "HighRewards - a gamified, AI-powered rewards marketplace...",
    "Summary": "HighRewards - a gamified, AI-powered rewards marketplace...",
    "Verified Traffic": true,
    "Verified Revenue": false,
    "Price": 0,
    "Bid Count": 0,
    "Sale Method": "classified",
    "Status": "open",
    "Category": "Internet",
    "Monetization": "Affiliate Sales",
    "Profit Average": "3,382",
    "End Date": "2025-06-16T01:55:39+00:00",
    "Country": "FL, United States",
    "TTM Revenue": 47723,
    "Uniques Per Month": 1042,
    "Site Age": "1 year",
    "Revenue Average": 3382,
    "Authority Score": 13
  },
  {
    "ID": "11821730",
    "Listing URL": "https://flippa.com/11821730",
    "Title": "The company provides cybersecurity training...",
    "Summary": "The company provides cybersecurity training...",
    "Verified Traffic": true,
    "Verified Revenue": false,
    "Price": 0,
    "Bid Count": 0,
    "Sale Method": "classified",
    "Status": "open",
    "Category": "Business",
    "Monetization": "Services & Subscriptions",
    "Profit Average": null,
    "End Date": "2025-08-27T04:06:33+00:00",
    "Country": "FL, United States",
    "TTM Revenue": 1720000,
    "Uniques Per Month": 8539,
    "Site Age": "6 years",
    "Revenue Average": 149619,
    "Authority Score": 30
  }
]
```

### 🧾 Each Result Includes:

- **ID** – Flippa listing ID
- **Listing URL** – Direct link to the listing
- **Title / Summary** – Description of the business opportunity
- **Verified Traffic / Revenue** – Boolean flags for validation
- **Price, Bid Count, Sale Method, Status**
- **Category / Monetization**
- **Profit Average / Revenue Average / TTM Revenue**
- **Site Age / End Date**
- **Uniques Per Month** – Estimated monthly visitors
- **Authority Score** – Relative domain authority

---

## 🔧 Use Cases

- 📊 Analyze investment opportunities on Flippa
- 📥 Aggregate listing data into databases
- 🤖 Monitor listings for alerts or analytics
- 🧠 Feed into machine learning models or dashboards

---

## 🆘 Support

Having trouble or need a custom version?

📧 Email: **[support@getdataforme.com](mailto:support@getdataforme.com)**
🌐 Contact Form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

**Important:**
When emailing, use a clear subject line like:
`[Flippa Invest Scraper] Support Request – Issue with Output Formatting`

---

## ✅ Tips

- Use **Apify Proxy Residential** group for reliable access.
- Combine this actor with Apify storage or integrations (e.g., Google Sheets, webhooks).
- Schedule to run periodically to monitor new listings.

---

Let me know if you want to generate this as a `README.md`, Apify store description, or UI display for your actor.