# Lokaleportalen.dk Scraper
> Lokaleportalen.dk Scraper provides structured access to commercial property listings, transforming complex listing pages into clean, usable data. It helps professionals analyze property availability, pricing, and landlord details efficiently. Designed for reliability and scale, it turns raw listings into actionable insights.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>lokaleportalen-dk-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed commercial property data from Lokaleportalen.dk and organizes it into structured formats for analysis.
It solves the problem of manually browsing, copying, and tracking property listings across locations.
It is built for analysts, real estate professionals, and developers who need consistent property data.

### Commercial Property Data Extraction
- Collects complete listing details including pricing, size, and location
- Aggregates landlord and contact information in a structured format
- Captures images, related listings, and FAQ content
- Supports scalable extraction across multiple listing pages

## Features
| Feature | Description |
|----------|-------------|
| Multi-URL Processing | Scrape one or many listing pages in a single run. |
| Structured Output | Normalizes property data into clean, consistent records. |
| Proxy Compatibility | Designed for stable data collection at scale. |
| Configurable Limits | Control how many listings are collected per run. |
| Rich Metadata | Extracts facts, statistics, images, and related listings. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| title | Public title of the property listing. |
| address | Full street address and city information. |
| size | Total size of the property in square meters. |
| pricePerMonth | Monthly rental price. |
| listing | Detailed listing metadata and URLs. |
| landlord | Landlord company and contact information. |
| facts | Key factual attributes of the property. |
| description | Full descriptive text of the listing. |
| seoText | SEO-optimized summary of the property. |
| statistics | Area and listing-level statistics. |
| images | Collection of property image URLs. |
| relatedListings | Nearby or similar property listings. |
| faq | Frequently asked questions and answers. |

---
## Example Output

    [
          {
            "title": "Kontor til leje, Odense C, Wichmandsgade 11",
            "address": "Wichmandsgade 11, 5000 Odense C",
            "size": "232 m2",
            "pricePerMonth": "14.500 kr. per måned",
            "listing": {
                  "title": "Centralt beliggende kontor i Odense C",
                  "href": "https://www.lokaleportalen.dk/leje/kontorlokaler/odense-c/243690-wichmandsgade",
                  "price": "14.500 kr. per måned",
                  "pricePerM2": "750 kr/m2/år",
                  "adId": "243690"
            },
            "landlord": {
                  "landlordCompany": "Olav de Linde Odense",
                  "landlordPerson": "Udlejningsafdelingen",
                  "landlordPhone": "6544",
                  "isProLandlord": false
            }
          }
        ]

---
## Directory Structure Tree

    Lokaleportalen.dk Scraper/
    ├── src/
    │   ├── main.py
    │   ├── extractors/
    │   │   ├── listing_parser.py
    │   │   ├── landlord_parser.py
    │   │   └── statistics_parser.py
    │   ├── utils/
    │   │   ├── http_client.py
    │   │   └── normalizers.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Real estate analysts** use it to monitor commercial property availability, so they can identify market trends faster.
- **Investors** use it to compare rental prices across locations, enabling better acquisition decisions.
- **Brokerages** use it to build internal property databases, reducing manual research time.
- **Developers** use it to power property search platforms with structured listing data.

---
## FAQs
**Does this scraper support multiple cities or regions?**
Yes, it can process listing pages from any supported location as long as valid URLs are provided.

**Can I limit how much data is collected per run?**
Yes, configurable limits allow you to control the number of listings extracted in a single execution.

**What formats can the extracted data be used in?**
The structured output is suitable for JSON-based workflows and can be adapted for CSV or database ingestion.

**Is landlord contact information always available?**
Availability depends on the listing, but the scraper captures all publicly visible landlord details.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes up to 100 listings per run with consistent field coverage.

**Reliability Metric:** Maintains a high success rate across repeated executions with stable extraction logic.

**Efficiency Metric:** Optimized parsing minimizes redundant requests and speeds up data collection.

**Quality Metric:** Delivers comprehensive records including pricing, metadata, and related listings with high completeness.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
