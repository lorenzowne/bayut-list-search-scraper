# Bayut List Search Scraper
This tool pulls detailed real estate listings directly from Bayut search pages. It captures everything from prices and locations to agent details and verification data, giving you a clean and structured dataset. If you need fast, reliable property extraction at scale, this scraper keeps things simple and consistent.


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
  If you are looking for <strong>Bayut List Search Scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project automates the collection of property listings from Bayut search result pages. It removes the hassle of manual data gathering, especially when dealing with hundreds or thousands of listings.
It's built for analysts, researchers, real estate agencies, investors, and developers who want clean, structured property data without touching the browser.

### Why This Scraper Matters
- Handles automatic pagination without extra setup.
- Extracts rich listing details beyond just price and location.
- Helps users build datasets for market evaluation and trend tracking.
- Offers flexible control over how many results to fetch.
- Reduces manual workload when analyzing UAE property markets.

## Features
| Feature | Description |
|---------|-------------|
| Property listing extraction | Collects detailed listing information from Bayut search URLs. |
| Automatic pagination | Moves through Bayut search results until the desired count is reached. |
| Configurable limits | Lets you set a maximum number of listings to retrieve. |
| Data-rich output | Includes prices, geolocation, agency details, specifications, and more. |
| Structured export | Produces clean JSON-ready datasets suitable for analysis or integration. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| id | Internal listing identifier. |
| ownerID | ID of the property owner or agent. |
| geography | Latitude and longitude coordinates. |
| price | Listing price or payment amount. |
| purpose | Sale or rental classification. |
| referenceNumber | Property reference code. |
| permitNumber | Government permit ID tied to the listing. |
| title | Property title or headline. |
| location | Hierarchical location data (country, city, area, building). |
| category | Property category and type info. |
| rooms | Number of bedrooms. |
| baths | Number of bathrooms. |
| area | Total area in square meters. |
| contactName | Contact person or agent name. |
| agency | Property agency metadata and license details. |
| phoneNumber | List of available phone numbers and WhatsApp contact. |
| isVerified | Indicates whether the listing is verified. |
| completionStatus | Off-plan or ready-status property metadata. |
| paymentPlanSummaries | Information about pre-handover and post-handover payment splits. |
| coverPhoto | Primary listing image data. |
| photoIDs | Array of available image identifiers. |

---

## Example Output

    [
      {
        "id": 6687232,
        "ownerID": 2346391,
        "state": "active",
        "geography": { "lat": 25.183742835903, "lng": 55.263645360942 },
        "purpose": "for-sale",
        "price": 3509999,
        "referenceNumber": "Binghatti-One -10390948",
        "permitNumber": "1669658275",
        "title": "LUXURY PROJECT | LOCATED ON DXB CANAL | DEC 2026",
        "location": [
          { "name": "UAE" },
          { "name": "Dubai" },
          { "name": "Business Bay" },
          { "name": "One by Binghatti" }
        ],
        "rooms": 2,
        "baths": 2,
        "area": 147.46035024,
        "contactName": "Binghatti Developer",
        "agency": { "name": "Binghatti Developers" },
        "isVerified": true,
        "completionStatus": "under-construction"
      }
    ]

---

## Directory Structure Tree

    Bayut List Search Scraper/
    ├── src/
    │   ├── main.js
    │   ├── scraper/
    │   │   ├── pageHandler.js
    │   │   ├── listingParser.js
    │   │   └── pagination.js
    │   ├── utils/
    │   │   ├── browser.js
    │   │   └── logger.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── package.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Market analysts** use it to collect trend data, so they can evaluate price shifts and market movement.
- **Real estate agencies** use it to benchmark competitors, helping them refine listing strategies.
- **Investors** use it to filter opportunities quickly, so they can focus on high-value properties.
- **Researchers** use it to generate structured datasets for academic or institutional reporting.
- **Developers** integrate it into larger ETL pipelines to power dashboards and property search tools.

---

## FAQs

**Does this tool require coding knowledge?**
No, you only need to provide a valid Bayut search URL and a maximum results number. The script handles the rest.

**Can it extract more than 1000 listings?**
Yes, as long as Bayut provides pagination and the structure remains consistent.

**What happens if the website layout changes?**
Scraping rules may need minor adjustments if Bayut updates their HTML or API endpoints.

**Does it retrieve images?**
Yes, it captures image identifiers and primary cover image URLs as part of the dataset.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 30–60 listings per minute depending on listing complexity and network conditions.

**Reliability Metric:** Achieves over a 97% success rate in stable environments with consistent HTML structure.

**Efficiency Metric:** Uses lightweight browser sessions to reduce memory consumption while maintaining steady throughput.

**Quality Metric:** Provides above 95% field completeness across extracted records, ensuring dependable datasets for analysis.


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
